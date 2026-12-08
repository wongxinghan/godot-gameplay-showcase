# Slap Your Boss

A five-floor, first-person stealth comedy prototype built by Wong Xing Han in Godot 4. The game uses different office layouts to test sightlines, patrol timing, and the use of cover.

![Godot prototype switching between first-person and over-the-shoulder views during the main interaction](media/gameplay.gif)

## Gameplay systems

- **Guard behavior.** Guards patrol and react to movement, sightlines, and nearby noise. Suspicion builds over time and changes how they respond.
- **Player camera and feedback.** The game plays in first person and switches to an over-the-shoulder camera while the player charges the main interaction. The HUD shows current floor, time, and remaining objectives.
- **Level generation.** A Python layout table generates five Godot scenes. Each floor defines its walls, rooms, props, and spawn points separately from the GDScript gameplay systems.
- **Verification.** Ran a clean Godot 4.6.2 import and a headless boot check. The clip uses the prototype's scripted demo input to reproduce the camera transition in-engine.

## Screenshots

![English title menu and settings](media/title-screen.png)

![In-engine gameplay on the cubicle floor](media/office-gameplay.png)

![Over-the-shoulder camera during a charge](media/camera-transition.png)

Personal prototype. Development used Godot, GDScript, Python, Blender, and locally generated visual assets.
