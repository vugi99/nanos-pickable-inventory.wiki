## Structure of an inventory : 
```
{
            char = char,
            selected_slot = number, - Default : 1 (on spawn)
            slots_nb = number,
            drop_on_destroy = bool,
            keep_inventory_on_death = bool,
            weapons = {
            {slot = nb, weapon = pickable}, ...
            },
        }
```
## Global Variables
### CharactersInventories - table


## Functions

### GetCharacterInventoryID(char)
* Returns the ID to be used like that : CharactersInventories[id]

### GetCharacterInventory(char)
* Returns the Inventory in the CharactersInventories corresponding to the character

### EquipSlot(char, slot)

### DestroyCharacterWeapon(char, slot)

### AddCharacterWeapon(char, pickable, equip)
* pickable : the entity you want to give

### CreateCharacterInventory(char, slots_nb, keep_inventory_on_death, drop_on_destroy)
* slots_nb : Number of slots in the Inventory
* keep_inventory_on_death : if not kept, weapons are dropped on character body
* drop_on_destroy : weapons dropped when character destroyed ?, they are destroyed if it's set to false

## Events
### UpdateSelectedSlot (char, slot)
### RemoveWeaponFromSlot (char, slot)
### CreatedCharacterInventory (char)