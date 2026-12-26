# Pacman

A Pac-Man clone built in Unity (C#) for a game development course.

## About

- Unity 2022.3.13f1, 2D
- Ghosts with different behaviours (chase, scatter, frightened, eaten/eyes, returning
  to the house), gates, pellets/animation and a game manager
- Scripts live in `Pacman/Assets/Scripts/` (`GameManager`, `Ghost*`, `Movement`,
  `Gate`, `Node`, `Animation`, ...)

## Running

Open the `Pacman/` folder as a project in Unity 2022.3 LTS and press Play. A
pre-built Windows player is also committed at the repository root (`Pacman.exe`,
`Pacman_Data/`).

## Repository notes

This repo commits Unity-generated folders (`Library/`, `Logs/`, `UserSettings/`,
`MonoBleedingEdge/`, `Pacman_BurstDebugInformation_DoNotShip/`) and the built
Windows player. In a Unity project these are normally ignored via `.gitignore`;
they are kept here so the build can be run without opening the editor.

## License

MIT
