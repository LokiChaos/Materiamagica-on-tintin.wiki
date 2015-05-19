#Events Provided by the Core system
This lists all events provided, when they are raised and what arguments a handler can expect to receive from them.  User's can freely hook to these to allow custom responses.

## Session Events
`session_start` Raised when the tintin++ session is created, but before a connection is established with the game server.  (Currently Not Implemented)  
`session_connect` Raised when a session is successfully started and connects to the game server.  This is called BEFORE the login process is handled.  
`session_login <login|reconnect>` Raised after a successful login.  First argument is either login or reconnect based on if this is a fresh login or if the server is reconnecting the session.  
`session_disconnect` Raised after the connection to the game server is terminated.  It _will_ be called after quitting, as well as after a reboot, crash, or Internet disruption causes a disconnect.  
`session_timeout` Raised if a connection to the game fails.  (Currently Not Implemented)  

## Equipment Inventory and Item Related Events
### equip event
`equip equip <item> <location>` Raised on wearing/equipping any items.  Location will match the "wear location" as given in by the in-game equipment command.  
`equip wield <item> <right/left hand>` Raised on equipping any weapon.  
`equip remove <item>` Raised whenever an item is removed.  
### item event
The item event handles various item related actions that are not related to equipment.  
`item found <item>` Raised when an item is found via search by the character.  

TODO: Add the other events!