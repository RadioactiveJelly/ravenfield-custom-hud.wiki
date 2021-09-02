CustomHUD_Main
=====
This script handles hiding the default HUD. This script also handles hiding the weapon HUD if the player has no weapon and auto hiding all the UI elements when dead or when disabling the HUD via the "End" key. **This is the heart of a CustomHUD and is a necessary element!**

Targets
------
  - **canvas(Canvas)**
  - WeaponHUD(GameObject)
  - HealthBar(GameObject)
  - VehicleHUD(GameObject)
  - PlayerName(GameObject)
  - SquadHUD(GameObject)
  - HealthNumber(GameObject)

Data Container
------
The game object holding this script also needs a Data Container with two strings using these IDs:
  - hudName
  - hudVersion