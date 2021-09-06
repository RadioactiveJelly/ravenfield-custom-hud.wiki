Nothing too special here, just rotates a GameObject around depending on where you are facing. Has an optional DataContainer for if you want the text signifying North to change color based on your current team.

Targets
------
| TargetName    | TargetType    | Required? |
| ------------- |:-------------:| -----:|
| Compass       | GameObject    |  Yes  |
| NorthText     | Text          |  Yes (**If using team colors**)   |

Data Container
-----
| Entry Name    | EntryType  | Default Value |
| ------------- |:-------------:| -----:|
| useTeamColor  | Boolean       | true |
| blueTeamColor | Vector3       | (0, 0, 255) |
| redTeamColor  | Vector3       | (255, 0, 0) |