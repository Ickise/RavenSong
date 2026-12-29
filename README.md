# Raven Song

2D action game built around a gun that holds a single bullet: shoot it, then call it back.

<!-- Need to add gif or screen -->
<p align="center"><img src="Visuals/Gameplay.gif" width="640" alt="Raven Song gameplay"></p>

Made in Unity by a student team at E-Artsup, 2023-2024. [Play it on itch.io](https://minakorii.itch.io/raven-song)

## Team

- **Anthony Noel:** game, level and narrative design
- **Cyril Kordupel:** game and level design, UI/UX, lighting
- **Lea Noiville:** lead artist, character and weapon design, UI/UX
- **Cassandra Pinheiro:** character and environment design, animation
- **Marina Quinart:** character design, main animation, illustration, storyboard
- **Jules Nagorniewicz:** main environment design, props design
- **Hugo Duboquet:** UI/UX, sound design, props design, concept art
- **Aurelien Favereaux:** programming, including the enemy AI
- **Enzo Dufour:** creative director and lead programmer

## Bullet, camera and level objects (Enzo Dufour)

- **A single bullet:** it [flies](Assets/00_Scripts/Enzo/Weapon/Bullet/ForAllBullet/BulletVelocity.cs) towards the aim, falls after a set distance and [checks its path](Assets/00_Scripts/Enzo/Weapon/Bullet/ForAllBullet/BulletCollisionDetection.cs) at each physics step. Every object [chooses its reaction](Assets/00_Scripts/Enzo/Props/ActivableObject/OnBulletHit.cs): let the bullet through, stop it or make it fall.
- **Recall:** hold the button to [call the bullet back](Assets/00_Scripts/Enzo/Player/RecallBall/RecallBullet.cs). The farther it is, the longer it takes. Jumping, rolling or releasing the button cancels it.
- **Level objects:** [levers](Assets/00_Scripts/Enzo/Props/ActivableObject/Lever.cs) that open several [doors](Assets/00_Scripts/Enzo/Props/ActivableObject/Door.cs), [chandeliers](Assets/00_Scripts/Enzo/Props/Chandelier/Chandelier.cs) that fall when the bullet cuts their rope, [breakable walls](Assets/00_Scripts/Enzo/Props/BreakableObject/ExploseWall.cs) and [one-way platforms](Assets/00_Scripts/Enzo/Player/Platform/PlatformDetection.cs).
- **Camera:** a [target](Assets/00_Scripts/Enzo/Camera/CameraPointMovement.cs) that follows the player, shifts towards where they face when they stop and moves out when they aim.
- **Progress kept after death:** [bestiary pages](Assets/00_Scripts/Enzo/Props/ActivableObject/GetEntry.cs) and [level lighting](Assets/00_Scripts/Enzo/Light/TriggerToChangeLight.cs) are kept when the scene reloads at the last checkpoint.
- **Input and menus:** the [input reader](Assets/00_Scripts/Enzo/Input/InputReader.cs) for both keyboard and gamepad, a [pause menu](Assets/00_Scripts/Enzo/Pause/PauseController.cs) with three tabs, playable with a gamepad only.
- **Made for the designers:** reactions are wired with events in the Inspector, settings have tooltips and the recall range is drawn in the editor.

The [player controller](Assets/00_Scripts/Enzo/Player/Movement/PlayerController2D.cs), the [checkpoints](Assets/00_Scripts/Aurelien/Player/Checkpoint.cs) and the recall effects were programmed with Aurelien Favereaux.

## Open the project

Unity 2022.3.4f1, scene to play `Assets/01_Scenes/Menu`.

Third-party packages: Spine, DOTween, Total JSON, XInputDotNet and 2D Destruction.
