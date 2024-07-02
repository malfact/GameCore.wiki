## Constructor

ItemStack.new(`Material`)

> See [Material](../Material) for accessing materials.

## Fields
| Name | Type | *Notes* |
| ---- | ---- | ---- |
| type | userdata<`Material`> | |
| amount | `int` | |
| isEmpty | `bool` | |
| meta | userdata<`ItemMeta`> | |

## Functions
| Name | Returns | Parameters | *Notes* |
| ---- | ---- | ---- | ---- |
| clone |
| getEnchant | `int` \| `nil` | `Enchant` | |
| addEnchant | `nil` | `Enchant`, `int` | *The passed `int` should be one higher than in Java* |
| removeEnchant | `nil` | `Enchant` | |