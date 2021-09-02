This script handles hiding the default HUD. This script also handles hiding the weapon HUD if the player has no weapon and auto hiding all the UI elements when dead or when disabling the HUD via the "End" key. **This is the heart of a CustomHUD and is a necessary element!**

Targets
------
| TargetName    | TargetType    | Required? |
| ------------- |:-------------:| -----:|
| WeaponHUD     | GameObject    |  Yes  |
| HealthBar     | GameObject    |  No   |
| VehicleHUD    | GameObject    |  No   |
| PlayerName    | GameObject    |  No   |
| SquadHUD      | GameObject    |  No   |
| HealthNumber  | GameObject    |  No   |


Data Container
------
The game object holding this script also needs a Data Container with two strings using these IDs:
| Entry Name    | TargetType  | Default Value |
| ------------- |:-------------:| -----:|
| hudName       | String  | - |
| hudVersion    | String  | - |

It will be up to you how you handle versioning.
