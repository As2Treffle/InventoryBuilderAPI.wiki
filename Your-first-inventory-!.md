# Setup Basic Settings:

First, you need to set the type of inventory (ie. CHEST, FURNACE, HOPPER, DROPPER, ...).
Now, add the size (Only CHEST type can be modified: 9, 18, 27, 36, 45, 54).
Add a beautiful title and the inventory schematic.
The Inventory schematic is like a preview of the content, is used to place items into the inventory using any character like a-z, A-Z, 0-9 and special ones (@, #, $, ...).

First example: An 45-slot Chest Inventory, fill with air and 1 diamond.

```yaml

# In this example, all slots with a 'a' character will be replaced by air and the '$' one by 5*diamond. 

type: CHEST
size: 45
inventory:
- aaaaaaaaa
- aaaaaaaaa
- aaaa$aaaa
- aaaaaaaaa
- aaaaaaaaa
tittle: My First Inventory
a:
  type: air
  amount: 1
$:
  type: diamond
  amount: 5
```

Second example: A Team selector for mini-games. More details for ItemStack's section, next page in the wiki. 

```yaml
type: HOPPER
size: 5
inventory:
- rb$gy
tittle: Team Color Selector
r:
  type: red_wool
  amount: 1
  name: &cRed
b:
  type: blue_wool
  amount: 1
  name: &9Blue
g:
  type: green_wool
  amount: 1
  name: &aGreen
y:
  type: yellow_wool
  amount: 1
  name: &eYellow
$:
  type: paper
  amount: 1
  name: Choose a color
```
