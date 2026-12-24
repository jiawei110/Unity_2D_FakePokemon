# Fake Pokémon (Unity 2D)

A 2D role-playing game made in Unity, inspired by *Pokémon Emerald*. Walk around town, challenge characters to turn-based battles, buy weapons and items at the market, and recover at the "human" center. I built it alone, as a hobby project.

## Play

A Windows build is in [`pokemon_app`](pokemon_app). Clone or download the repository, then run `2d game.exe` in that folder. Keep the other files next to it. The intended resolution is 1100 × 600.

## Open in Unity

1. Use Unity 2021.3.21f1. Newer versions have not been tested.
2. This repository has the `Assets` folder only, without `Packages` or `ProjectSettings`. Create a 2D project, copy `Assets` into it, and get the packages from the [shared drive](https://drive.google.com/drive/folders/1nx1EaKyEUD1XWANcdiADYC8ohV4B8QZC?usp=drive_link).
3. Open `Assets/Player/Scenes/Main.unity`.

The `school`, `arena` and `gamecenter` scenes are not used in the game.

## Where to look in the code

My scripts are in [`Assets/script`](Assets/script).

| Script | What it does |
|---|---|
| `BattleSystem.cs` | Turn-based battle, written as a small state machine |
| `EnemyAI.cs` | Enemies walk straight towards the player within a set radius |
| `Main_system.cs` | Which enemies appear on the main map |
| `SaveSystem.cs`, `PlayerData.cs`, `EnemyData.cs` | Saving and loading progress between scenes |
| `DialogueSystem.cs`, `AudioManager.cs`, `LevelLoader.cs` | Dialogue, sound and scene changes |

## Third-party content

The project includes the [A* Pathfinding Project](https://arongranberg.com/astar/) by Aron Granberg and Unity's TextMesh Pro, which keep their own licences. The main map has an A* grid set up, but its enemies do not use it yet. Pokémon is a trademark of Nintendo, Creatures and GAME FREAK. This is an unofficial fan project.
