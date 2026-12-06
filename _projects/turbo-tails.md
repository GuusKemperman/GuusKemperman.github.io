---
layout: project
name: "Turbo Tails"
---

This award-winning game was created by a talented team of fifteen individuals over eight weeks. It received the Best Y1 Game 2023 award from industry professionals and the best tech award from BUAS staff. During the project, I honed my skills in using the scrum methodology, collaborating in a multidisciplinary team, and developing with Unreal Engine. My key responsibilities were AI, the weapons, and UI development.

My communication with the team in general went well, especially for the first time working in a gamedev team. Peer reviews gave me a lot of positive feedback regarding my reliability and helpfulness.

# My contributions

- *[AI](#ai)*: Computer controlled opponents
- *[Weapons](#weapons)*: Created a tool for weapon creation, included custom physics.
- *[UI](#weapons)*: Created navigation system for multiple players, along with various menus and HUD elements.

# AI

Early on, I realised it would be difficult to debug and test features for a local multiplayer game; you would constantly have to task a team-member to help you test weapon interactions. That is why I pushed for adding simple AI, even just something that could only follow a track.

![](/img/projects/y1/blockd/ai-debug.gif)

*The AI used for debugging in the early weeks of development*

The AI has been a vital part of the testing process and significantly improved the development and planning stage; particularly the camera movement and weapons testing for early prototyping. In the second sprint I upgraded the AI to be more than just a debugging tool, but an actual part of the player experience.

The AI work using steering behaviours. Depending on the state of the AI, they combine their desire to stay on the track, their desire to not bump into others, their desire to **jump off of ramps** and their desire to wander randomly. They steer towards this combined desired velocity.

The weapons are each quite different. To make the system as modular as possible, I decided to use the **smart objects** approach; the weapons themselves evaluate how useful it would be to fire in a given scenario, the character chooses to fire the weapon based on the weapons score.

{% include looping-video.html src="/img/projects/y1/blockd/ai-showcase.mp4" %}

*The pink car is the only human character. The AI are able to use weapons, stay on track and take shortcuts*

The AI were frequently re-balanced as gameplay evolved, so I made sure the behaviour could be easily adjusted through a couple of simple variables. This opened up the doors later for an interesting feature that quickly goes unnoticed: each mouse has a **distinct personality**! Some mice have a more aggressive playstyle, they'll use weapons quicker and will take the ramp shortcut whenever they can. Others just got their driver's license, and still strugle with driving in a straight line. 

## Weapons

I created a weapons system, the basis for others to start creating weapons that can be picked up and used by the players. Working closely with the designers, I listened to their needs and adjusted the weapons system accordingly, further improving the quality of my contribution. To help them further, I also wrote the necessary documentation.

![](/img/projects/y1/blockd/weapons-and-force.gif)

*Custom explosions for more consistency between flipping and pushing objects*

Unreal Physics are great; but they didn't match the arcade-like feel that we were going for. My solution was a system for flipping and pushing the car, making the response to bumping into eachother and explosions much more consistent and easy to adjust by designers. 

# UI

Local multiplayer needed its own kind of UI navigation. In some menus, every player was able to control the same navigation, such as the main menu. In other menus, each player controlled their own navigation, for example the player-select menu. I made a simple tool that allowed us to easily switch between these two behaviours and integrated it with the existing Unreal UI system. 

The main menu, the pause menu and the splash screen were also mine. Each menu included animations, navigatable buttons. They supported a varying number of players, and scaled properly at different resolutions.

{% include looping-video.html src="/img/projects/y1/blockd/TurboUI.mp4" %}

For the HUD, I created the UI for aiming the airstrikes, and added colourblind support through hovering numbers that follow each car.

![](/img/projects/y1/blockd/color-blind.png)


