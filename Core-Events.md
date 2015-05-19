#Events Provided by the Core system
##Equipment Inventory and Item Related Events
### equip event
`equip equip <item> <location>` Raised on wearing/equipping any items.  Location will match the "wear location" as given in by the in-game equipment command.  
`equip wield <item> <right/left hand>` Raised on equipping any weapon.  
`equip remove <item>` Raised whenever an item is removed.  
### item event
The item event handles various item related actions that are not related to equipment.  
`item found <item>` Raised when an item is found via search by the character.  

TODO: Add the other events!