`_G.Material.<NAME>`

> [!NOTE]
> `print(Material.<NAME>)` will print the minimal NamespacedKey of the Material. <br>
> *(i.e. `print(Material.stone)` would print `stone`)*

> [!TIP]
> Materials support the equals operation with other materials, as well as string. <br>
> - `Material.cobblestone` == `Material.cobblestone` → `true`
> - `Material.iron_sword` == `Material.air` → `false`
> - `Material.iron_helmet` == `nil` → `false`
> - `Material.stick` == `"stick"` → `true`
> - `Material.stick` == `"minecraft:stick"` → `true`

## Fields
### `Material`.maxStackSize → `int`
### `Material`.maxDurability → `int`
### `Material`.isBlock → `bool`
### `Material`.isRecord → `bool`
### `Material`.isSolid → `bool`
### `Material`.isAir → `bool`
### `Material`.isFlammable → `bool`
### `Material`.isBurnable → `bool`
### `Material`.isFuel → `bool`
### `Material`.isOccluding → `bool`
### `Material`.hasGravity → `bool`
### `Material`.isItem → `bool`
### `Material`.hardness → `bool`
### `Material`.slipperiness → `bool`
### `Material`.isCompostable → `bool`
### `Material`.compostChance → `bool`|`nil`