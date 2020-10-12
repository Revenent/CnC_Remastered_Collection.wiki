For users that wish to change the defaults for the mod, the settings for the mod can be adjusted through registry settings.

### Registry location

The mod reads from the following registry location:

    HKEY_CURRENT_USER\SOFTWARE\Electronic Arts\Command & Conquer Remastered Collection\Mod\2236325862

For the beta release the location is:

    HKEY_CURRENT_USER\SOFTWARE\Electronic Arts\Command & Conquer Remastered Collection\Mod\2254499142

If the key does not exist, the mod will create the key along with the default values for each settings.

### Available settings

<table>
  <thead>
    <tr>
      <th>Setting</th>
      <th>Description</th>
      <th>Type</th>
      <th>Allowed values</th>
    </tr>
  </thead>
  <tr>
    <td valign="top">EnableKeyboardHook</td>
    <td valign="top">Enables or disables the keyboard hook functionality</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top">0 - disabled<br/><em>1 - enabled (default)<em></td>
  </tr>
  <tr>
    <td valign="top">EnableNoDamage</td>
    <td valign="top">Enables or disables the no-damage mode</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top"><em>0 - disabled (default)</em><br/>1 - enabled</td>
  </tr>
  <tr>
    <td valign="top">EnableUnlockBuildOptions</td>
    <td valign="top">Controls the default state of the unlock build option</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top"><em>0 - normal (default)</em><br/>1 - unlocked</td>
  </tr>
  <tr>
    <td valign="top">EnableInstantBuild</td>
    <td valign="top">Enables or disables the instant build mode</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top"><em>0 - disabled (default)</em><br/>1 - enabled</td>
  </tr>
  <tr>
    <td valign="top">EnableInstantSuperweapons</td>
    <td valign="top">Enables or disables the instant superweapon timer mode</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top"><em>0 - disabled (default)</em><br/>1 - enabled</td>
  </tr>
  <tr>
    <td valign="top">EnableDismissShroud</td>
    <td valign="top">Enables or disables the dismiss shroud mode</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top"><em>0 - disabled (default)</em><br/>1 - enabled</td>
  </tr>
  <tr>
    <td valign="top">EnableUnlimitedAmmo</td>
    <td valign="top">Enables or disables the unlimited ammo mode for aircrafts</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top"><em>0 - disabled (default)</em><br/>1 - enabled</td>
  </tr>
  <tr>
    <td valign="top">HarvesterBoost</td>
    <td valign="top">Controls the harvester load boost percentage</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top">Range: 10 - 150 (100% - 1500%)<br/><em>Default: 100 (1000%)</em></td>
  </tr>
  <tr>
    <td valign="top">MovementBoost</td>
    <td valign="top">Controls the unit movement rate modifier percentage</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top">Range: 5 - 50 (50% - 500%)<br/><em>Default: 10 (100%)</em></td>
  </tr>
  <tr>
    <td valign="top">TiberiumGrowthMultiplier</td>
    <td valign="top">Controls the Tiberium growth rate factor</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top">Range: 1 - 50 (1x - 50x)<br/><em>Default: 1 (1x)</em></td>
  </tr>
  <tr>
    <td valign="top">InitialCreditBoost</td>
    <td valign="top">Provides a one-time increase of credits at the beginning of each game</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top">Range: 0 - 500000<br/><em>Default: 0</em></td>
  </tr>
  <tr>
    <td valign="top">InitialPowerBoost</td>
    <td valign="top">Provides a one-time increase of power at the beginning of each game</td>
    <td valign="top">REG_DWORD</td>
    <td valign="top">Range: 0 - 50000<br/><em>Default: 0</em></td>
  </tr>
</table>

### Beta-specific settings

<table>
  <thead>
    <tr>
      <th>Setting</th>
      <th>Description</th>
      <th>Type</th>
      <th>Allowed values</th>
    </tr>
  </thead>
  <tr>
    <td valign="top">KeyHelp</td>
    <td valign="top">Key binding for showing the help message</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyToggleNoDamage</td>
    <td valign="top">Key binding for toggling no-damage mode</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyToggleUnlockBuildOptions</td>
    <td valign="top">Key binding for unlocking build options</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyToggleInstantBuild</td>
    <td valign="top">Key binding for toggling instant build mode</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyToggleInstantSuperweapons</td>
    <td valign="top">Key binding for toggling instant superweapon timer mode</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyToggleDismissShroud</td>
    <td valign="top">Key binding for toggling dismiss shroud mode</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyToggleUnlimitedAmmo</td>
    <td valign="top">Key binding for toggling unlimited ammo mode for aircrafts</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyCreditBoost</td>
    <td valign="top">Key binding for boosting available credits</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyPowerBoost</td>
    <td valign="top">Key binding for boosting available power</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyIncreaseMovementBoost</td>
    <td valign="top">Key binding for increasing the movement rate of units</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyDecreaseMovementBoost</td>
    <td valign="top">Key binding for decreasing the movement rate of units</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyIncreaseTiberiumGrowth</td>
    <td valign="top">Key binding for increasing the growth factor of Tiberium</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyDecreaseTiberiumGrowth</td>
    <td valign="top">Key binding for decreasing the growth factor of Tiberium</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyIncreaseHarvesterBoost</td>
    <td valign="top">Key binding for increasing the total load of each harvester</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeyDecreaseHarvesterBoost</td>
    <td valign="top">Key binding for decreasing the total load of each harvester</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top">KeySaveSettings</td>
    <td valign="top">Key binding for saving the current settings to the registry</td>
    <td valign="top">REG_BINARY</td>
    <td valign="top"><em>See below</em></td>
  </tr>
</table>

### Key binding settings

Each key binding setting consists of a binary field of 20 bytes/values, which as follows:

|Field                 |Size   |
|----------------------|-------|
|Primary key           |4 bytes|
|Is chorded            |4 bytes|
|Maximum number of keys|4 bytes|
|End key               |4 bytes|
|Reserved              |4 bytes|

For all current key bindings, the maximum number of keys is always 1 and is chorded and end key will always be 0.

To modify the key binding, change the first 4 bytes of the field as follows

> \<virtual key\> 00 \<modifier\> 00

Appropriate values for virtual key field can be found in the [Microsoft input documentation](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes).

The modifier is as follows:
|Modifier      |Value|
|--------------|-----|
|None          |00   |
|Shift         |01   |
|Ctrl          |02   |
|Ctrl+Shift    |03   |
|Alt           |04   |
|Alt+Shift     |05   |
|Ctrl+Alt      |06   |
|Ctrl+Alt+Shift|07   |

For example, the `KeyToggleNoDamage` key binding setting has the following as the default:

> `4E 00 06 00` &nbsp;&nbsp; `00 00 00 00` &nbsp;&nbsp; `01 00 00 00` &nbsp;&nbsp; `00 00 00 00` &nbsp;&nbsp; `02 04 00 00`

Decoding the first 4 values, the key binding is for the `N` key, with a modifier of `Ctrl+Alt`.

To change the key binding to `Alt+Shift+D`, change the registry value to the following:

> `44 00 05 00` &nbsp;&nbsp; `00 00 00 00` &nbsp;&nbsp; `01 00 00 00` &nbsp;&nbsp; `00 00 00 00` &nbsp;&nbsp; `02 04 00 00`

The message generated by the help key will reflect the changes made in the key bindings.

To determine the virtual key for a non-US keyboard, use a tool that can show the virtual key code such as [KeyboardStateView](https://www.nirsoft.net/utils/keyboard_state_view.html).  Note that this is 3rd party tool, and no guarantee is provided or implied for its correctness or functionality.