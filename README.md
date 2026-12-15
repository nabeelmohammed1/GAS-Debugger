# GAS Debugger

A read-only editor window for the Unreal Engine **Gameplay Ability System**. Start Play In Editor, pick any actor with an Ability System Component, and watch its abilities, gameplay tags, active effects and attribute values update live.

<img width="756" height="455" alt="Screenshot 2026-12-15 131043" src="https://github.com/user-attachments/assets/0a44c658-fb9f-4639-8dac-dee687d2a450" />


---

## Features

- **Finds every ASC automatically** — lists all Ability System Components in the current PIE world, refreshed every 0.5 s. Filter by actor name, class, avatar or component name.
- **Multiplayer aware** — choose which PIE world to inspect: Standalone, Listen Server, Dedicated Server, or Client 1/2/…, so you can compare server and client state side by side.
- **Live sampling** — the selected component is sampled 10 times a second.
- **Pause** — freeze the displayed sample while gameplay keeps running, then search and switch pages at your leisure.
- **Copy snapshot** — dump the full state of the selected component to the clipboard as plain text.
- **One search box for every page** — the query sticks when you switch pages or components.
- **Safe by design** — the UI only reads plain data copied out of the ASC, never live GAS objects, so it can't modify game state and stays GC-safe. If the inspected actor is destroyed, the last sample stays on screen with a "Target lost" notice.

### Pages

| Page | What it shows |
|---|---|
| **Abilities** | Every granted ability with level, state (Active / Idle / Pending remove), active count, input ID and spec handle. |
| **Tags** | Owned gameplay tags with their combined counts, plus tags currently blocking abilities. Toggle to show only `GameplayCue.*` tags. |
| **Effects** | Active gameplay effects with stacks, duration, time remaining and state (Active / Inhibited / Pending remove). Select one to see its instigator, causer, source object, granted tags, period, level and modifiers. |
| **Attributes** | Every attribute grouped by Attribute Set, showing Current, Base and Change. Expand a row to see which active effects are modifying it and how (Add, Multiply, Divide, Override). |

---

## Requirements

- **Unreal Engine 5.8** (the version listed in `GASExtended.uplugin`)
- The **Gameplay Abilities** plugin (enabled automatically as a dependency)
- Editor only — the module is never packaged into your game builds.

Prebuilt binaries are included for **Win64**. On other platforms, or other engine versions, the plugin will be compiled from source when you open your project.

## Installation

1. In your project folder, create a `Plugins` folder if it doesn't exist.
2. Clone or download this repository into the 'Plugins' folder.
3. Open your project. If Unreal asks to rebuild the `GASExtendedEditor` module, click **Yes** (C++ projects only).
4. Check that **GAS Debugger** is enabled under **Edit → Plugins**.

> Blueprint-only project on a different engine version? Add any C++ class to the project first (Tools → New C++ Class) so Unreal can compile the plugin.

## Usage

1. Open the window from the main menu: **GAS Extended → GAS Debugger**.
2. Press **Play** (PIE).
3. In multiplayer PIE, pick the world to inspect from the **World** dropdown.
4. Select a component from the list on the left.
5. Switch between **Abilities / Tags / Effects / Attributes**, use the search box, **Pause** to freeze, or **Copy snapshot** to grab the state as text.

## Known limitations

These come from what GAS itself exposes, not from the plugin:

- **Blocked ability tag counts** show as `n/a` — GAS doesn't expose reference counts for them.
- **Tag counts are combined** across all sources (effects, loose tags, replication); there's no per-source breakdown.
- **Attribute modifier rows** list the effects currently affecting an attribute. They are not a calculation history and may not add up exactly to Current, because tag requirements, aggregator channels, inhibition and executions also affect the result.
- **One-shot GameplayCue events** aren't captured; only cue tags currently owned are shown.
- Works inside the editor during **Play In Editor** only — not in packaged builds or Standalone Game sessions.

## Project structure

```
GASExtended.uplugin
Source/GASExtendedEditor/
├── Public/GASExtendedEditorModule.h     Module + menu/tab registration
└── Private/
    ├── GasDiscovery.*                   Finds PIE worlds and ASCs
    ├── GasSampler.*                     Copies ASC state into a snapshot; clipboard text
    ├── GasSnapshot.h                    Plain-data snapshot structs
    ├── SGasDebuggerTab.*                Main window: world picker, component list, timers
    └── Pages/                           Abilities, Tags, Effects, Attributes pages
```

## Contributing

Issues and pull requests are welcome. If you're reporting a bug, a pasted **Copy snapshot** output plus your engine version helps a lot.

<img width="756" height="455" alt="Screenshot 2026-12-15 131043" src="https://github.com/user-attachments/assets/2c8789d8-b0aa-4c41-96e2-7ffea0bb9b3e" />
