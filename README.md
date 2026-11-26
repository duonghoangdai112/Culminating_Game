# Gun Mayhem

Gun Mayhem is a single-player 2D arena survival shooter built with Java Swing and AWT. Pick a character and weapon, survive **100 seconds**, then defeat the **Slime King** to win.

## How to play

1. Select **Play** from the main menu. Choose **Archer** for faster movement or **Mech** for more health. Either character can equip any of the six weapons available (**Bow**, **Staff**, **Glock**, **Sniper**, **Shotgun**, and **Rifle**).
2. Use `W` / `S` to move between rows and `A` / `D` to change your character or weapon. Highlight **Start** and press `J` to begin.
3. Keep moving to avoid zombies and wolves. When you press `J`, your weapon aims at the nearest enemy. Defeat enemies to earn experience. Each time you level up, choose to increase your maximum health, weapon damage, or movement speed.
4. After 100 seconds of play, the Slime King appears in the center of the arena. Defeat the boss to win.

## Controls

| Screen | Keys | Action |
| --- | --- | --- |
| Main menu | `W` / `S`, `J` | Move between options and confirm |
| Loadout | `W` / `S`, `A` / `D`, `J` | Move between rows, change your character or weapon, and confirm **Start** or **Back** |
| In game | `W` `A` `S` `D` | Move |
| In game | `J` | Attack |
| In game | `L` | Pause and open the return-to-menu dialog. Press `Y` to return to the menu or `L` again to resume |
| Level up | `W` / `S`, `K` | Choose and confirm an upgrade |
| End of run | `A` / `D` or `W` / `S`, `K` | Choose whether to restart with your current loadout or return to the menu, then confirm |

## Build and run

Install **JDK 25** to match the project's Eclipse configuration. The game requires a graphical desktop and uses only libraries included with the JDK.

### Windows PowerShell

Open PowerShell at the repository root, where this README is located. The commands below build and run the game from the nested `Culminating_Game` directory.

```powershell
Set-Location Culminating_Game
New-Item -ItemType Directory -Path bin -Force | Out-Null
$sources = (Get-ChildItem -Path src -Recurse -File -Filter '*.java').FullName
javac -encoding UTF-8 -d bin $sources
java -cp 'bin;src/assests' main.MainClass
```

### macOS or Linux

Open a terminal at the repository root.

```bash
cd Culminating_Game
mkdir -p bin
javac -encoding UTF-8 -d bin src/main/*.java src/absFrame/*.java src/sprite/*.java
java -cp 'bin:src/assests' main.MainClass
```

### Eclipse

1. Choose **File → Import → General → Existing Projects into Workspace** and select the nested `Culminating_Game` directory.
2. With JDK 25 configured, open `src/main/MainClass.java` and choose **Run As → Java Application**.
3. In the launch configuration, set **Working directory** to the project directory that contains `src/` so the game can load the soundtrack.

The commands add `src/assests` to the classpath so the game can load its images. The game loads the soundtrack from `src/assests/pixel_dungeon_soundtrack.wav` relative to the working directory.

## Project structure

| Path | Contents |
| --- | --- |
| [`Culminating_Game/src/main/`](Culminating_Game/src/main/) | Entry point, game loop, input handling, screens, map, camera, and enemy spawning. |
| [`Culminating_Game/src/absFrame/`](Culminating_Game/src/absFrame/) | Core classes for characters, monsters, weapons, and projectiles. |
| [`Culminating_Game/src/sprite/`](Culminating_Game/src/sprite/) | Archer, Mech, Zombie, Wolf, and Slime King implementations. |
| [`Culminating_Game/src/assests/`](Culminating_Game/src/assests/) | Character and weapon sprites, map artwork, and the soundtrack. |
