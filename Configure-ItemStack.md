# Summary
You just saw, how to setup the basic settings. Now, how to configure ItemStack ie.

* Set a custom name with colour
* Set lores (ie. description)
* Add [Enchants](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)
* Add [ItemFlags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) 
* Add attributes

## Custom name

```yaml
name: &e&lMy custom name for this item
```

## Lores (ie. description)

```yaml
lores:
- &aBlabla
- &cHello, World!
-                 # an empty line
- What you want
```

## Enchants

```yaml
enchants:
- mending, 1
- fortune, 3
```

## ItemFlags

```yaml
itemFlags:
- hide_enchants # Hide enchants
- hide_dye # Hide dyes from coloured leather armour
```

## Attributes

```yaml
attributes:
  leather-color: "ORANGE"
  leather-color: "45, 78, 0" # RGB values
  allow-pickup: true # Allow the player to pickup an item from the inventory (Default if not defined: "false")
  allow-deposit: true # Allow the player to deposit an item in the inventory (Default if not defined: "false")
```

## PlaceholderAPI

You can use the placeholders from the PlaceholderAPI where you want.

## Example with all settings:

```yaml
a:
  type: leather_chestplate
  amount: 1
  name: &cBedwars Mini-game
  enchants:
  - mending, 1
  itemFlags:
  - hide-enchants
  lores:
  - &6Click to join
  - &aVersion : %server_version%
  attributes:
    leather-color: "BLUE"
```
