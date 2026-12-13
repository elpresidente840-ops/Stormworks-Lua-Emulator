<img width="1920" height="1080" alt="unknown_2026 12 13-18 43_1" src="https://github.com/user-attachments/assets/b3ccc8f9-4e14-409a-9dab-278f1936967a" />
# Stormworks Lua Emulator

**Stormworks Lua Emulator** is a standalone environment for writing, editing, and testing Lua scripts for the game Stormworks: Build and Rescue.

The application allows you to run Lua code outside the game, work with microcontroller input and output channels, test screens and touch input, and validate PID controllers.

## Features

### Lua Editor
- Lua editor with syntax highlighting.
- Find and replace text.
- Error highlighting with navigation to the corresponding line of code.
- Code formatting (Beautifier).
- Execution console.
- Script size limit — 8192 characters.

### Inputs and Outputs
- Support for 32 digital (BOOL) and 32 numeric (NUM) channels.
- Channels displayed in groups of 8.
- Push and Toggle modes for boolean inputs.
- Adjustable ranges and step for numeric inputs.
- Reset all input values.

### Screen and Touch Input
- Emulation of various screen sizes:
  - 32×32
  - 64×64
  - 96×96
  - 160×96
  - 288×160
- Touch input support.

### PID Testing
- Built-in test bench for PID controllers.
- Multiple testing modes: Height (Drone), Speed (Motor), Angle (Pendulum), Thermal, Hydraulic, and Quadcopter.
- Graphs for Setpoint (SP), Process Variable (PV), and Output (OUT).
- Configurable simulation rate (20/60/120 Hz).
- Ability to create disturbances to test controller response.
- Setpoint adjustment directly through the graph.

### Additional Tools
- Loading Lua scripts and microcontroller XML files.
- Support for XML with multiple Lua blocks.
- Saving changes with automatic backup creation.
- Loading and baking game map data (baked from world seed **11033**).
- Saving application settings and state (Session / JSON project).
- Russian and English user interface.
- Dark and Light themes.

## Installation

1. Download the archive with the application.
2. Extract it to a convenient folder.
3. Run `StormworksLuaEmulator.exe`.
4. If necessary, specify the folder with the installed Stormworks game.

Installation into a specific directory is not required.

## System Requirements

- Windows 10 / 11.
- Installed Stormworks: Build and Rescue game — required to access game files (map tiles, microcontrollers) and use game data-related functions.

If the application cannot automatically detect the game location, you can specify it manually.

## Technologies

- C#
- .NET 10
- WPF
- NLua (Lua 5.3 Native)
- AvalonEdit
- ScottPlot.WPF

## Notes & Limitations

- **Map Seed:** The in-game map baking feature uses tile coordinates extracted from a world with seed **11033**. If you are playing on a world with a different seed, the map layout in the emulator may not match your in-game world.
- **Fan Project:** Stormworks Lua Emulator is an independent fan project. It is not an official product and is not associated with the developers or publisher of Stormworks: Build and Rescue.

The names Stormworks and related game materials belong to their respective copyright holders.
