For users that wish to change the defaults for the mod, the settings for the mod can be adjusted through registry settings.

### Registry location

The mod reads from the following registry location:

    HKEY_CURRENT_USER\SOFTWARE\Electronic Arts\Command & Conquer Remastered Collection\Mod\2266059383

For the beta release the location is:

    HKEY_CURRENT_USER\SOFTWARE\Electronic Arts\Command & Conquer Remastered Collection\Mod\2266059423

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
    <td valign="top"><code>EnableKeyboardHook</code</td>
    <td valign="top">Enables or disables the keyboard hook functionality</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top"><code>0</code> - disabled<br/><em><code>1</code> - enabled (default)<em></td>
  </tr>
  <tr>
    <td valign="top"><code>EnableNoDamage</code></td>
    <td valign="top">Enables or disables the no-damage mode</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top"><em><code>0</code> - disabled (default)</em><br/><code>1</code> - enabled</td>
  </tr>
  <tr>
    <td valign="top"><code>EnableUnlockBuildOptions</code></td>
    <td valign="top">Controls the default state of the unlock build option</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top"><em><code>0</code> - normal (default)</em><br/><code>1</code> - unlocked</td>
  </tr>
  <tr>
    <td valign="top"><code>EnableInstantBuild</code></td>
    <td valign="top">Enables or disables the instant build mode</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top"><em><code>0</code> - disabled (default)</em><br/><code>1</code> - enabled</td>
  </tr>
  <tr>
    <td valign="top"><code>EnableInstantSuperweapons</code></td>
    <td valign="top">Enables or disables the instant superweapon timer mode</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top"><em><code>0</code> - disabled (default)</em><br/><code>1</code> - enabled</td>
  </tr>
  <tr>
    <td valign="top"><code>EnableDismissShroud</code></td>
    <td valign="top">Enables or disables the dismiss shroud mode</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top"><em><code>0</code> - disabled (default)</em><br/><code>1</code> - enabled</td>
  </tr>
  <tr>
    <td valign="top"><code>EnableUnlimitedAmmo</code></td>
    <td valign="top">Enables or disables the unlimited ammo mode for aircrafts</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top"><em><code>0</code> - disabled (default)</em><br/><code>1</code> - enabled</td>
  </tr>
  <tr>
    <td valign="top"><code>HarvesterBoost</code></td>
    <td valign="top">Controls the harvester load boost percentage</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top">Range: <code>10</code> - <code>150</code> (100% - 1500%)<br/><em>Default: <code>100</code> (1000%)</em></td>
  </tr>
  <tr>
    <td valign="top"><code>MovementBoost</code></td>
    <td valign="top">Controls the unit movement rate modifier percentage</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top">Range: <code>5</code> - <code>50</code> (50% - 500%)<br/><em>Default: <code>10</code> (100%)</em></td>
  </tr>
  <tr>
    <td valign="top"><code>ResourceGrowthMultiplier</code></td>
    <td valign="top">Controls the resource growth rate factor</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top">Range: <code>1</code> - <code>50</code> (1x - 50x)<br/><em>Default: <code>1</code> (1x)</em></td>
  </tr>
  <tr>
    <td valign="top"><code>InitialCreditBoost</code></td>
    <td valign="top">Provides a one-time increase of credits at the beginning of each game</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top">Range: <code>0</code> - <code>500000</code><br/><em>Default: <code>0</code></em></td>
  </tr>
  <tr>
    <td valign="top"><code>InitialPowerBoost</code></td>
    <td valign="top">Provides a one-time increase of power at the beginning of each game</td>
    <td valign="top"><code>REG_DWORD</code></td>
    <td valign="top">Range: <code>0</code> - <code>50000</code><br/><em>Default: <code>0</code></em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyHelp</code></td>
    <td valign="top">Key binding for showing the help message</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyToggleNoDamage</code></td>
    <td valign="top">Key binding for toggling no-damage mode</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyToggleUnlockBuildOptions</code></td>
    <td valign="top">Key binding for unlocking build options</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyToggleInstantBuild</code></td>
    <td valign="top">Key binding for toggling instant build mode</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyToggleInstantSuperweapons</code></td>
    <td valign="top">Key binding for toggling instant superweapon timer mode</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyToggleDismissShroud</code></td>
    <td valign="top">Key binding for toggling dismiss shroud mode</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyToggleUnlimitedAmmo</code></td>
    <td valign="top">Key binding for toggling unlimited ammo mode for aircrafts</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyCreditBoost</code></td>
    <td valign="top">Key binding for boosting available credits</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyPowerBoost</code></td>
    <td valign="top">Key binding for boosting available power</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyIncreaseMovementBoost</code></td>
    <td valign="top">Key binding for increasing the movement rate of units</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyDecreaseMovementBoost</code></td>
    <td valign="top">Key binding for decreasing the movement rate of units</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyIncreaseResourceGrowth</code></td>
    <td valign="top">Key binding for increasing the growth factor of resources</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyDecreaseResourceGrowth</code></td>
    <td valign="top">Key binding for decreasing the growth factor of resources</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyIncreaseHarvesterBoost</code></td>
    <td valign="top">Key binding for increasing the total load of each harvester</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyDecreaseHarvesterBoost</code></td>
    <td valign="top">Key binding for decreasing the total load of each harvester</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeySpawnInfantry</code></td>
    <td valign="top">Key binding for spawning infantry</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeySpawnVehicle</code></td>
    <td valign="top">Key binding for spawning vehicles</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeySpawnAircraft</code></td>
    <td valign="top">Key binding for spawning aircrafts</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeySpawnVessel</code></td>
    <td valign="top">Key binding for spawning ships</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyCapture</code></td>
    <td valign="top">Key binding for capturing units and buildings</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeySaveSettings</code></td>
    <td valign="top">Key binding for saving the current settings to the registry</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
  <tr>
    <td valign="top"><code>KeyResetToDefault</code></td>
    <td valign="top">Key binding for resetting mod settings to default</td>
    <td valign="top"><code>REG_BINARY</code></td>
    <td valign="top"><em>See below</em></td>
  </tr>
</table>

### Key binding settings

Each key binding setting consists of a binary field of 20 bytes/values, which as follows:

|Field                   |Size   |
|------------------------|-------|
|`Primary key`           |4 bytes|
|`Is chorded`            |4 bytes|
|`Maximum number of keys`|4 bytes|
|`End key`               |4 bytes|
|`Reserved`              |4 bytes|

For all toggle, increase or decrease type keys, the maximum number of keys is always 1 and is chorded and end key will always be 0.

For spawn type keys, the maximum number of keys is 3, is chorded will be 1, and end key will be the same as the primary key.

For other key types, the values will be dependent on the functionality provided.

Do not modify any of the values other than primary key or end key, or it may cause the mod to break.

To modify the key binding, change the first 4 bytes of the field as follows:

> `<virtual key>` `00` `<modifier>` `00`

Appropriate values for virtual key field can be found in the [Microsoft input documentation](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes).

The modifier is as follows:
|Modifier        |Value|
|----------------|-----|
|`None`          |00   |
|`Shift`         |01   |
|`Ctrl`          |02   |
|`Ctrl+Shift`    |03   |
|`Alt`           |04   |
|`Alt+Shift`     |05   |
|`Ctrl+Alt`      |06   |
|`Ctrl+Alt+Shift`|07   |

For example, the `KeyToggleNoDamage` key binding setting has the following as the default:

> `4E 00 06 00` &nbsp;&nbsp; `00 00 00 00` &nbsp;&nbsp; `01 00 00 00` &nbsp;&nbsp; `00 00 00 00` &nbsp;&nbsp; `02 04 00 00`

Decoding the first 4 values, the key binding is for the `N` key, with a modifier of `Ctrl+Alt`.

To change the key binding to `Alt+Shift+D`, change the registry value to the following:

> `44 00 05 00` &nbsp;&nbsp; `00 00 00 00` &nbsp;&nbsp; `01 00 00 00` &nbsp;&nbsp; `00 00 00 00` &nbsp;&nbsp; `02 04 00 00`

For key bindings that have an end key, the end key is controlled by the the third group of 4 bytes.  The value should be set to the same as the primary key so that functionality is kept similar to the defaults.

The message generated by the help key will reflect the changes made in the key bindings.

To determine the virtual key for a non-US keyboard, use a tool that can show the virtual key code such as [KeyboardStateView](https://www.nirsoft.net/utils/keyboard_state_view.html).  Note that this is 3rd party tool, and no guarantee is provided or implied for its correctness or functionality.