# MTC

MTC is a Godot project that combines a visual-novel experience with rhythm-game sequences. The main project opens to its menu and includes dialogue, character art, music, and playable note charts.

## Requirements

- Godot Engine 3.x. The root project uses the Godot 3 project format; the exact minor version is not specified.

## Run the project

1. Clone or download this repository.
2. Open the repository's `project.godot` file in Godot 3.x, or import the repository folder through the Project Manager.
3. Run the project from the editor ( press **F6** to run the configured main scene, or **F5** to run the project).

The main scene is `src/Main Menu/nodMainMenu.tscn`. During rhythm-game sections, use the arrow keys or the equivalent **H/J/K/L** keys:

| Direction | Keys |
| --- | --- |
| Up | Up arrow / J |
| Left | Left arrow / H |
| Down | Down arrow / K |
| Right | Right arrow / L |

## Project layout

- `project.godot` — main Godot project settings and startup scene.
- `src/Main Menu/` — main menu scenes and scripts.
- `src/VisualNovel/` and `src/Dialog/` — visual-novel scenes, UI, and dialogue files.
- `src/Rhythm/` — rhythm gameplay, note charts, audio, and related assets.
- `src/Singleton/` — shared project state and utility scripts.
- `assets/` — shared fonts and images.
- `TitleScreenProject/` — a separate Godot project for the title-screen prototype.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
