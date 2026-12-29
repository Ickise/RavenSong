# Raven Song

2D action game built around a gun that holds a single bullet: shoot it, then call it back.

<p align="center"><img src="Assets/Graph/Video/Intro V2.mp4" width="392" alt="RavenSong: introduction animation"></p>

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

## Weapon, camera, input and props (Enzo Dufour)

- **Weapon:** the [shooting](Assets/00_Scripts/Enzo/Weapon/Fire/FireOneBullet.cs) and the [collisions](Assets/00_Scripts/Enzo/Weapon/Bullet/ForAllBullet/BulletCollisionDetection.cs) of the single bullet and the [recall](Assets/00_Scripts/Enzo/Player/RecallBall/RecallBullet.cs) that brings it back to the player.
- **Camera:** a [camera target](Assets/00_Scripts/Enzo/Camera/CameraPointMovement.cs) that adapts to walking, stopping and aiming.
- **Input and pause:** the [input reader](Assets/00_Scripts/Enzo/Input/InputReader.cs) and the [pause menu](Assets/00_Scripts/Enzo/Pause/PauseController.cs).
- **Interactive props:** [levers](Assets/00_Scripts/Enzo/Props/ActivableObject/Lever.cs) that open [doors](Assets/00_Scripts/Enzo/Props/ActivableObject/Door.cs), [breakable walls](Assets/00_Scripts/Enzo/Props/BreakableObject/ExploseWall.cs) and [chandeliers](Assets/00_Scripts/Enzo/Props/Chandelier/Chandelier.cs) that fall when the bullet cuts their rope.

The recall and the [player controller](Assets/00_Scripts/Enzo/Player/Movement/PlayerController2D.cs) were programmed with Aurelien Favereaux.

## Open the project

Unity 2022.3.4f1, scene to play `Assets/01_Scenes/Menu`.

Third-party packages: Spine, DOTween, Total JSON, XInputDotNet and 2D Destruction.
