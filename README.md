# Run Alien

A 2D side-scrolling platformer made in **Unity** with **C#** during the Saudi Digital Academy (SDA) Unity workshop (2024).

## Gameplay

- Move with the arrow keys or A/D and jump with **Space**.
- Avoid the moving enemies. Touching one sends you back to the start.
- Collect stars along the way, and find the **key** to unlock the end point and finish the level.

## What I built

- **Player controller:** movement within level bounds, physics-based jumping with `Rigidbody2D`, and idle and walk animations driven by an Animator.
- **Enemies:** patrol across the level and reset to their start position when they reach a trigger.
- **Pickups and goal:** trigger-based key and star collection, with the end point that only completes the level once the key is collected.
- **Camera:** a smooth follow camera that tracks the player horizontally.

## Tech

Unity 2021.3 · C# · 2D Physics · Animator

## Run it

Open the project folder in **Unity Hub** with Unity 2021.3, open `Assets/Scenes/RunningMan.unity`, and press **Play**.

## Credits

Made while following the SDA workshop lessons, with art from a 2D platformer asset pack.
