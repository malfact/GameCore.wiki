> [!NOTE]
> `print(Enchantment.<NAME>)` will print the minimal NamespacedKey of the Enchantment. <br>
> *(i.e. `print(Enchantment.unbreaking)` would print `unbreaking`)*

> [!TIP]
> Materials support the equals operation with other materials, as well as string. <br>
> - `Enchantment.protection` == `Enchantment.protection` → `true`
> - `Enchantment.feather_falling` == `Enchantment.blast_protection` → `false`
> - `Enchantment.iron_helmet` == `nil` → `false`
> - `Enchantment.respiration` == `"respiration"` → `true`
> - `Enchantment.thorns` == `"minecraft:thorns"` → `true`

## Constructor
You cannot directly create a new Enchantment, but you can reference it in two ways:
- Enchantment.\<NAME\>
or
- "\<NAME\>"

Using `Enchantment.<NAME>`, you can access the fields of the enchantment. <br>
Using `"<NAME>"` is a viable option to pass into functions that require a enchantment.

## Fields
| Name | Type | *Notes* |
| ---- | ---- | ---- |
| maxLevel | `int` | *will be `1` greater than in Java* |
| startLevel | `int` | *will be `1` greater than in Java* |
| isCursed | `bool` | |
| isTradeable | `bool` | |
| isDiscoverable | `bool` | |
| anvilCost | `int` | |

## Functions
> [!TIP]
> These functions can also be accessed from `Enchantment.<FUNCTION>`. <br>
> In this case you would pass a userdata<`Enchantment`> as the first argument in the form of `"<NAME>"` or `Enchantment.<NAME>` followed by the defined Parameters below.

| Name | Returns | Parameters | *Notes* |
| ---- | ---- | ---- | ---- |
| conflictsWith | `bool` | userdata<`Enchantment`> | |
| canEnchantItem | `bool` | userdata<`ItemStack`> | |
| displayName | `string` | `int` | *The passed `int` should be one higher than in Java* |