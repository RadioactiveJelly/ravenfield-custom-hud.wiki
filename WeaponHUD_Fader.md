This script is for fading the weapon HUD's CanvasGroup.

Fading will begin if the script doesn't detect any changes to these values:
- Current Weapon
- Current Weapon Ammo
- Current Weapon Spare Ammo
- Sight Mode
- Fire Mode

There's also a keybind that lets players manually show the CanvasGroup again.

Targets
-----
| TargetName    | TargetType    | Required? |
| ------------- |:-------------:| -----:|
| canvasGroup   | CanvasGroup   |  Yes  |

Data Container
-----
| Entry Name    | EntryType  | Default Value |
| ------------- |:-------------:| -----:|
| timeBeforeFade| Float | true |