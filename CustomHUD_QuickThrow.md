This script is responsible for overriding Quick Throw's default HUD. **Make sure you're using version 1.5.0 of Quick Throw for testing!**

To give a quick explanation for what each target is:
- SlotXGO is the GameObject containing the other elements.
- SlotXCount is the text element showing how much ammo is left.
- SlotXSprite is the weapon sprite of the object.
- SlotXBind is the text element showing the keybind of this item.
- ThrowModeText is the text element that displays if you're in long throw mode or not.

_**Important:**_ This script is still experimental and will definitely see some changes later on. But for now, this works.

Targets
-----
| TargetName    | TargetType    | Required? |
| ------------- |:-------------:| -----:|
| Slot1GO       | GameObject    |  Yes  |
| Slot2GO       | GameObject    |  Yes  |
| Slot3GO       | GameObject    |  Yes  |
| Slot1Count    | Text          |  Yes  |
| Slot2Count    | Text          |  Yes  |
| Slot3Count    | Text          |  Yes  |
| Slot1Sprite   | Sprite        |  Yes  |
| Slot2Sprite   | Sprite        |  Yes  |
| Slot3Sprite   | Sprite        |  Yes  |
| Slot1KeyBind  | Text          |  Yes  |
| Slot2KeyBind  | Text          |  Yes  |
| Slot3KeyBind  | Text          |  Yes  |
| ThrowModeText | Text          |  Yes  |



