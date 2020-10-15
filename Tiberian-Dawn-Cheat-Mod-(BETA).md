Available on Steam: https://steamcommunity.com/sharedfiles/filedetails/?id=2254499142

The beta version of the mod shares the same basic functionality as the [[release version|Tiberian Dawn Cheat Mod]] of the mod.

The following are the additional features and known issues for the beta version.

### Current beta features:

* New keyboard hook code which attaches just to the game process rather using a low-level keyboard hook that gathers global keyboard input.
* Registry entries for keyboard shortcuts
* Unit spawning for infantry, vehicles and aircraft.
    * `Alt+Shift+I`, `Alt+Shift+V` and `Alt+Shift+A`, respectively, along with a two digit code 01 - 99.
    * See the [[below section|Tiberian Dawn Cheat Mod (BETA)#Unit types]] for the available units and the associated code.
* Capturing of selected units and buildings.
    * `Alt+Shift+C` `<team>`, where `<team>` is a number from `1` - `6`, indicating which team captures the selected units or building.
    * If an invalid number is pressed, then it defaults to the player's team.
    * **Note**: Pressing `Alt+Shift+C` twice is a quick way do a capture for the player's team.

#### Unit types

|Code|Infantry         |Vehicles         |Aircraft            |
|----|-----------------|-----------------|--------------------|
|`01`|Minigunner       |Mammoth Tank     |Transport Helicopter|
|`02`|Grenadier        |Medium Tank      |Attack Helicopter   |
|`03`|Bazooka          |Light Tank       |Orca                |
|`04`|Flamethrower     |Stealth Tank     |                    |
|`05`|Chem-warrior     |Flame Tank       |                    |
|`06`|Engineer         |Visceroid        |                    |
|`07`|Commando         |APC              |                    |
|`08`|Civilian (Joe)   |Rocket Launcher  |                    |
|`09`|Civilian (Bill)  |Light Scout      |                    |
|`10`|Civilian (Shelly)|Nod Buggy        |                    |
|`11`|Civilian (Maria) |Harvester        |                    |
|`12`|Civilian (Eydie) |Artillery        |                    |
|`13`|Civilian (Dave)  |SSM Launcher     |                    |
|`14`|Civilian (Phil)  |Mobile HQ        |                    |
|`15`|Civilian (Dwight)|MCV              |                    |
|`16`|Civilian (Erik)  |Recon Bike       |                    |
|`17`|Nikoomba         |Triceratops      |                    |
|`18`|Dr. Moebius      |Tyrannosaurus Rex|                    |
|`19`|Agent Delphi     |Velociraptor     |                    |
|`20`|Dr. Chan         |Stegosaurus      |                    |

### Known issues:

* The new keyboard hook will not be able to "capture" keys that are already being captured by other add-on applications such as the Steam Overlay and the NVIDIA In-Game Overlay.
    * The NVIDIA In-Game Overlay, by default, maps CTRL+ALT+M to toggling the microphone.  As this is the current key binding for credit boost, credit boost will not work.  As a workaround, change the binding either for the NVIDIA In-Game Overlay, or modify the registry to [[change the key binding|Registry Settings for Tiberian Dawn Cheat Mod#Key binding settings]] for the mod.