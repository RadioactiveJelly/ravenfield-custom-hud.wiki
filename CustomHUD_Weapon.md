This script handles updating the HUD elements for the current weapon's ammo, spare ammo, name, fire mode and heat levels (if applicable). It's set to hide the spare ammo element depending on the "maxSpareAmmo" variable of weapons. If it's -1 the script will just hide the element, if -2 it will use the infinity symbol.

Targets
-----
  - **ammoText(Text)**
  - **spareAmmoText(Text)**
  - **heatText(Text)**
  - **weaponName(Text)**
  - **fireMode(Text)**
  - **SightMode(Text)**

| TargetName    | TargetType    | Required? |
| ------------- |:-------------:| -----:|
| ammoText      | Text          |  Yes  |
| spareAmmoText | Text          |  Yes  |
| heatText      | Text          |  Yes  |
| weaponName    | Text          |  Yes  |
| fireMode      | Text          |  Yes  |
| SightMode     | Text          |  Yes  |
