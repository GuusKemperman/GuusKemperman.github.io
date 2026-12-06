---
layout: post
title: "Animation"
date: 2024-11-05
tags: Coral
---

Coral Engine supports skeletal animation. While the animation system was created by Leo Hellmig, I made various contributions over the course of development, mostly focused on performance. Our game featured thousands of animated enemies on screen at once, and animation had become one of our biggest bottlenecks.

## Baking animations

**Before**

Every frame, each enemy walked the full node hierarchy of its animation, interpolating the position, rotation and scale of every bone and multiplying the matrices together. When blending between two animations, all of this was done twice. I had already removed the string lookups from this hot path, but the hierarchy walk itself was still too expensive.

**After**

Most of our enemies share the same handful of animations. Rather than evaluating the hierarchy for every enemy, I evaluate it once per animation and mesh combination, and store the result. The animation is sampled every 0.2 seconds, and each sample stores the model-space transform of every bone.

```cpp
struct BakedFrame
{
	std::array<AnimTransform, MAX_BONES> mBones{};
	uint32 mNumOfBonesInUse{};
};
std::vector<BakedFrame> mFrames{};
std::array<glm::mat4, MAX_BONES> mBoneOffsets{};
static constexpr float sDesiredBakedFrameDuration = .2f;
```

At runtime, I only need to find the two baked frames surrounding the current timestamp and interpolate between them. There is no hierarchy left to walk, just a flat loop over the bones.

```cpp
for (uint32 i = 0; i < frame1.mNumOfBonesInUse; i++)
{
	const AnimTransform& from = frame1.mBones[i];
	const AnimTransform& to = frame2.mBones[i];

	AnimTransform transform{};
	transform.mTranslation = glm::mix(from.mTranslation, to.mTranslation, t);
	transform.mScale = glm::mix(from.mScale, to.mScale, t);
	transform.mRotation = glm::slerp(from.mRotation, to.mRotation, t);

	output.mBones[i] = transform;
}
```

Blending between two different animations uses this exact same function, so it became just as cheap.

What gets interpolated matters. A bone's skinning matrix is its model-space transform multiplied by the inverse of its bind pose. Interpolating that final matrix directly means linearly interpolating a translation that depends on the rotation, causing joints to drift apart and limbs to visibly shrink during fast motions. Instead, I interpolate the bone's own model-space transform, where the translation is simply the position of the joint, and only apply the inverse bind pose afterwards.

```cpp
for (uint32 i = 0; i < blended.mNumOfBonesInUse; i++)
{
	const AnimTransform& transform = blended.mBones[i];
	skinnedMesh.mFinalBoneMatrices[i] =
		TransformComponent::ToMatrix(transform.mTranslation, transform.mScale, transform.mRotation)
		* bakedAnimation.mBoneOffsets[i];
}
```

**Why is this faster?**

Before baking, every enemy did the following for every bone, every frame:

1. Search the keyframes for the current position, rotation and scale.
2. Interpolate between those keyframes.
3. Build and combine a translation, rotation and scale matrix.
4. Multiply by the parent bone's matrix, which requires walking the hierarchy.

After baking, every enemy only does the following for every bone, every frame:

1. Look up the two surrounding baked frames directly, without searching.
2. Interpolate between them.
3. Build a single matrix.

The expensive work now happens once per animation, rather than once per enemy. Thousands of enemies playing the same walk cycle all share the same baked data.

**Final result: around 50% faster**

## Corpses

Even after these optimisations, the battlefield would fill up with dead enemies that were still being animated and rendered as skinned meshes. When an enemy dies, I now replace it with a static mesh, which is much cheaper to render. Once there are too many corpses, the oldest ones sink into the ground and are removed.

Finally, I reduced the maximum number of bones per mesh to the number our models actually used, shrinking every baked frame and every skinned mesh component.
