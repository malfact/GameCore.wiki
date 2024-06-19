# Constructors
- `LuaItemStack.new()`
- `LuaItemStack.new(str)`
- `LuaItemStack.new(str, int)`

# Functions
| Function                      | Arguments              | Info |
| ----------------------------- | ---------------------- | ---- |
| `LuaItemStack:setItemName`    | `str` itemName         | See [Adventure](https://docs.advntr.dev/minimessage/format.html) for formatting. |
| `LuaItemStack:setDisplayName` | `str` displayName      | See [Adventure](https://docs.advntr.dev/minimessage/format.html) for formatting. |
| `LuaItemStack:setLore`        | `str[]` lore           | See [Adventure](https://docs.advntr.dev/minimessage/format.html) for formatting. |
| `LuaItemStack:setMaxDamage`   | `int` maxDamage        |  |
| `LuaItemStack:setDamage`      | `int` damage           | |
| `LuaItemStack:setUnbreakable` | `bool` unbreakable     | |
| `LuaItemStack:setItemFlags`   | `str[]` flags          | *key* is an array of item flags.<br>See [Item Flags](https://github.com/malfact/GameCore/wiki/LuaItemStack#item-flags) |
| `LuaItemStack:addEnchantment` | `str` key,<br>`int` level | *key* is the namespaced key of the enchantment.<br> See [Minecraft Wiki](https://minecraft.wiki/w/Enchanting#Summary_of_enchantments). |
| `LuaItemStack:addAttributeModifier` | `str` key,<br>`str` name,<br>`num` amount,<br>`str` operation,<br>[ `str` slot ] | *key* is the namespaced key of the attribute.<br> See [Minecraft Wiki](https://minecraft.wiki/w/Attribute)<br>*name* is a unique name for the modifier.<br>*operation* is the operation to use.<br> - `"add_value"`<br> - `"add_multiplied_base"`<br>- `"add_multiplied_total"`<br>*slot* is the equipment slot.<br>*from list:* `hand`,`off_hand`,`feet`,`legs`,`chest`|

## Item Flags
- HIDE_ENCHANTS
- HIDE_ATTRIBUTES
- HIDE_UNBREAKABLE
- HIDE_DESTROYS
- HIDE_PLACED_ON
- HIDE_ADDITIONAL_TOOLTIP
- HIDE_DYE
- HIDE_ARMOR_TRIM
- HIDE_STORED_ENCHANTS

# Java Methods
- `LuaItemStack:getItemStack()` → `ItemStack`