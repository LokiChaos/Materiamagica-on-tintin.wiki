# About the Event System
This framework makes extensive use of an event handling system.  This is distinct from the tintin++ [#event](Event) command.  [Actions](Actions) can raise events and the event system will call all registered handlers.  Handlers can be defined at any time and can be individually deleted at any time.  For a list of events provided by Core, see: [Core Events](Core Events).

Advantages include:
* Keeping related code together and not requiring multiple-unrelated subunits to be in a single action.
* It provides a work around to the limits on only one action triggering per line.
* Not all responses to an action must be defined at the time the action is.
* Multiple actions can raise the same events, this reduces code duplication and allows the responses to be redefined without having to recreate multiple actions.
* The user can hook to actions and think in terms of semantics rather than worrying about the specifics of pattern matching.  This also means user's hooks to core events automatically benefit from any updates in Core to accommodate game changes to strings.  eg: If the string for a specific status effect changes the user's handler will still fire and they need not manually update any action matching.

# Using the Event System
`_event_register {eventName} {handlerName} {command}`  
Registers a handler named handerName to the named event to execute command.  


`_event_oneshot {eventName} {handlerName} {command}`  
Registers a handler named handlerName to named event to execute command once then unregistering itself.  


`_event_remove_event {eventName}`  
Removes all handler registrations to the named event.  

`_event_remove_handler {handlerName}`  
Removes all registered event handlers with the name handerName to any events.

`_event_remove_specific {eventName} {handlerName}`  
Removes the named hander from the named event.  

`_event_raise {eventName} [...]`  
Raises the named event calling all registered handlers.  Any additional arguments are passed to every handler.  

# Examples
## Responding to an existing event
This is a classic auto-stand trigger example.  Note: this is totally not game legal.  
```
_register_event {state_slip} {autoS} {_AutoStand};

#alias {_AutoStand}
{
	#nop %1;
	stand;
}
```
This defines an alias `_AutoStand` and registers it as a handler for the `state_slip` event.  Anytime the player slips and falls or is blown down the event will be raised and this will cause the handler to send the stand command to the game.  The `#nop %1` is required to gobble up any arguments.  Every event handler should either make use of potential arguments or use a dummy `#nop` to absorb them.  The reasons have to do with how tintin++ aliases parse arguments.

## Creating your own event
The user can raise events with any name, if there are no handlers then simply nothing happens.  Care should be taken to name an event such that it doesn't collide with either an existing [Core Event](Core Events) or other customization's events.  Raising an event is as simple as:
```
#act {^You slip and fall.$} {
	_event_raise {state_slip};
}
```
This is an existing action and event, but it illustrates all that is needed to raise an event.

If you wish to pass arguments, if an event's handler(s) might required some specific information or if an event can be raised under different circumstances and a handler might need to differentiate them, then you put them after the event name.
```
#act {^You take %d of %* from %*.$} {
	_event_raise {item} {get} {container} {%2} {%1} {%3};
}
```
This will raise the 'item' event which has the arguments 'get container \<item\> \<count\> \<container name\>'  The 'get' and 'container' are subtypes of the 'item' event in this example, but the user is free to decide what semantics are associated with any of an events arguments when creating new events.