# Nexus Keybinds

A Guild Wars 2 [Nexus](https://raidcore.gg/Nexus) addon for automatically switching exported XML keybind profiles when your profession, elite specialization, or game mode changes. Uses an in-game ImGui settings window; arcdps is not required.

![Nexus Keybinds settings showing profile overrides, Save changes, and Reload](assets/nexus-keybinds.png)

## Features

- One default profile for every game mode, or tick **Separate PvP / WvW profiles** to configure PvP and WvW on their own. Separate PvP / WvW profiles never fall back to your PvE profiles.
- Add overrides for an entire profession or a specific elite specialization.
- Choose exported XML files using an in-game file picker.
- A missing or invalid override falls back to the mode default; if that also fails, existing bindings remain unchanged.

Profiles are complete GW2 imports, not merged sets of overrides. Click **Save changes** to apply your profiles. The enabled addon then switches between saved profiles automatically. Use **Reload** after external XML edits to re-import the current saved profile.

## Installation

Download [NexusKeybinds.dll](https://github.com/Kadenar/NexusKeybindReleases/releases/latest/download/NexusKeybinds.dll). Close GW2 and copy it into your game's `addons` folder, then enable it in Nexus. Settings are under **Nexus > Options > Nexus Keybinds**. Export your current controls through GW2 before testing other profiles.

## Game updates

The addon finds GW2's keybind importer each time it loads, so most game updates do not require a new addon release. If an update changes the importer, the addon stays enabled, logs the reason to Nexus, and shows **Import unavailable** in its settings, with the reason under **Details**. Your bindings are left unchanged until an addon update is released.

Third-party notices are included in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
