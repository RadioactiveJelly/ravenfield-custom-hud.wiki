This script changes a specified text element to the player's in-game name. Can be overriden via mutator settings.

Targets
-----
| TargetName    | TargetType    | Required? |
| ------------- |:-------------:| -----:|
| playerName    | Text          |  Yes  |

Data Container
-----
This script can also have an optional Data Container to change the text's color to a specified color depending on team. The entries needed are listed below. The x,y,z values of the Vector3 are converted into r,g,b values internally by dividing the value by 255.

| Entry Name    | EntryType  | Default Value |
| ------------- |:-------------:| -----:|
| useTeamColor  | Boolean       | true |
| blueTeamColor | Vector3       | (0, 0, 255) |
| redTeamColor  | Vector3       | (255, 0, 0) |
