HotKeys are currently stored in the settings.json file in the following format:

``
HotKeys: {
<HostAction>:[<Keycode>,<modifier>], <HostAction>:[<Keycode>,<modifier>], etc..
}
``

Hot-key HostActions are currently defined as:

* ToggleBuild = 100
* ToggleText = 101
* ToggleConfig = 150
* ToggleDrawer = 102
* Up = 103
* Down = 104
* Left = 105
* Right = 106

The Modifier is a bitmask (add the numbers together for a combination of key modifiers:
* None = 0
* Alt = 1
* Control = 2
* Shift = 4
* Windows = 8

For example, 1 is Alt, 5 is Alt+Shift (etc)

Please note that if the app cannot bind the hotkey (it is already bound to another app or duplicated within GW2Clipboard) it will fail to run.