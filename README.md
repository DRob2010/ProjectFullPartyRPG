# Full Party RPG

A small, mouse-driven dungeon crawler built as a Windows desktop game in C++.
Create a three-character party, explore a procedurally arranged dungeon, and
fight your way through skeletons, traps, and treasure rooms to find the exit.

## The project

Full Party RPG started with a simple idea: bring the decisions of a tabletop
party adventure into a compact game that could be played with a mouse. The
project was vibe coded through an iterative loop of describing a feature,
generating and adapting code, running the game, and refining the result. That
made it practical to move from a basic RPG concept to a working desktop game
with several connected systems.

The result combines a native Win32 interface with C++ game logic. Players name
their party, choose character classes, travel room by room through a generated
dungeon, and manage turns in combat. Character abilities and resources give
each class a different role; treasure can improve a party member, traps create
unexpected encounters, and save slots let a run be continued later.

### What I explored

- Building a playable game loop around party creation, exploration, encounters,
  and combat.
- Modeling characters and enemies with separate C++ classes and tuning combat
  values in one configuration header.
- Connecting game state to a mouse-driven Win32 interface, including menus,
  buttons, status displays, and a room map.
- Adding randomized dungeon layouts and encounters, plus file-based save slots.
- Iterating on a multi-file C++ project while using AI-assisted, prompt-driven
  development to move quickly from feature idea to playable implementation.

## Download and play

This is a Windows desktop application; it does not run in a browser.

1. Download the project as a ZIP from the repository’s **Code → Download ZIP**
   menu, or clone the repository.
2. Extract the ZIP if you downloaded it.
3. Run `FullPartyRPG.exe` from the project folder. A prebuilt copy is included
   at the repository root and in `FullPartyRPG/x64/Release/`.
4. If Windows blocks the app because it came from the internet, use the file’s
   **Properties** dialog to review the Windows security prompt before opening.

To build from source, open `FullPartyRPG/FullPartyRPG.slnx` in Visual Studio
with the **Desktop development with C++** workload installed. Select **Release**
and **x64**, then choose **Build → Build Solution**. Launch the resulting
`FullPartyRPG/x64/Release/FullPartyRPG.exe`.

## How to play

- Create a party of three by choosing a class and entering a name for each
  character, then start the game.
- Click an adjacent room on the dungeon map to explore. Rooms can contain
  treasure, traps, enemies, or the dungeon exit.
- In combat, choose an action and follow the prompts to select a target or
  ability. Watch the party status display for health and class resources.
- Use the **File** menu to save, load, or erase one of the available save slots.

## Code map

- `FullPartyRPG/FullPartyRPG/FullPartyRPG.cpp` — Win32 window, interface, and
  main game flow.
- `FullPartyRPG/FullPartyRPG/character.*` and the class-specific source files —
  shared character behavior and Knight, Ranger, Wizard, Bard, and Skeleton
  implementations.
- `FullPartyRPG/FullPartyRPG/game_config.h` — combat and character balance
  constants.
- `FullPartyRPG/FullPartyRPG/FullPartyRPG.slnx` — Visual Studio solution.

## Next ideas

Possible next steps include adding more dungeon floors, a high-score system,
level progression, and difficulty scaling.
