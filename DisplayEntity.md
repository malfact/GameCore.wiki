# Display
## Fields
| Name | Type | *Notes* |
| ---- | ---- | ---- |
| interpolationDuration | `int`      | |
| teleportDuration      | `int`      | |
| viewRange             | `float`    | |
| shadowRadius          | `float`    | |
| displayWidth          | `float`    | |
| displayHeight         | `float`    | |
| interpolationDelay    | `int`      | |
| billboard             | `string`   | |
| glowColorOverride     | `string`   | |
| location              | `Location` | |
## Functions
| Name | Returns | Parameters | *Notes* |
| ---- | ---- | ---- | ---- |
| getTransformation | `Vector3`, `float`, `Vector3`, `Float` | | |
| setTransformation | `nil`                                  | `Vector3`, `float`, `Vector3`, `Float` | |
| getBrightness     | `int`, `int`                           | | |
| setBrightness     | `nil`                                  | `int`, `int` |
| remove            | `nil`                                  | | |
| spawn             | `nil`                                  | [`Location`] | |

# TextDisplay
## Fields
| Name | Type | *Notes* |
| ---- | ---- | ---- |
| text              | `string` | |
| lineWidth         | `int`    | |
| backgroundColor   | `string` | *Only allows for `DyeColor` currently* |
| textOpacity       | `byte`   | |
| shadowed          | `bool`   | |
| seeThrough        | `bool`   | |
| defaultBackground | `bool`   | |
| alignment         | `bool`   | |

# BlockDisplay `NYI`
`NYI`
## Fields
| Name | Type | *Notes* |
| ---- | ---- | ---- |
# ItemDisplay `NYI`
## Fields
| Name | Type | *Notes* |
| ---- | ---- | ---- |