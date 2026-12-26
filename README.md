# Spinny-AutoSplitter
 
A LiveSplit auto splitter for **Spinny Game Remastered** (Godot 4.4), written in [SplitScript](https://github.com/LiveSplit/SplitScript).
 
## Features
 
| Action | Condition |
| --- | --- |
| Start | The active scene becomes `level_manager` |
| Split | The current level is cleared (`already_won` goes from `false` to `true`) |
| Reset | The active scene becomes `main_menu` |
| Game Time | Sum of the in-game level times |
 
## Installation
 
You need LiveSplit with an Auto Splitting Runtime that supports **WebAssembly GC**. Older versions cannot load the module.
 
1. Download `spinnygame.wasm`.
2. In LiveSplit, right-click and choose **Edit Layout**.
3. Click **+** and add **Control → Auto Splitting Runtime**.
4. Open the component settings and select `spinnygame.wasm`.
5. To see the in-game time, right-click LiveSplit and choose **Compare Against → Game Time**.
 
The auto splitter attaches to `spinnygame.exe`.
 
## Settings
 
| Setting | Default | Description |
| --- | --- | --- |
| Count uncleared attempts | Off | When on, Game Time also includes time from deaths, restarts and abandoned levels. When off, only cleared levels are added up, plus the attempt in progress. |
 
With the setting off, Game Time drops back to the banked total when you restart or leave a level.
 
The quickload time penalty (`penalty_time`) is not included in Game Time.
 
## Building from source
 
With a checkout of SplitScript and a Rust toolchain, run this from the SplitScript folder:
 
```console
cargo run --bin splitc -- path/to/spinnygame.split -o path/to/spinnygame.wasm --profile release
```
 
## How it works
 
The script reads the game's memory:
 
- The static `SceneTree` pointer is found by signature scanning when the game is attached. If every signature fails, it falls back to `spinnygame.exe+0x5CB5540`.
- The active screen is the last child added under the current scene (`SceneTree + 0x400`, then `+0x168`).
- Level data comes from the GDScript members `level_manager.level.already_won` and `level_manager.timer.elapsed`.
- Member positions are looked up by name at runtime.
 
## Game updates
 
The offsets are tied to the current game build. If the auto splitter stops working after an update, check the log to see whether a signature still matches, then check the signatures and offsets in `spinnygame.split`.
 