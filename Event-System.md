# About the Event System
This framework makes extensive use of an event handling system.  This is distinct from the tintin++ [#event](Event) command.  [Actions](Actions) can raise events and the event system will call all registered handlers.  Handlers can be defined at any time and can be individually deleted at any time.  For a list of events provided by Core, see: [Core Events](Core Events).

Advantages include:
* Keeping related code together and not requiring multiple-unrelated subunits to be in a single action.
* It provides a work around to the limits on only one action triggering per line.
* Not all responses to an action must be defined at the time the action is.
* Multiple actions can raise the same events, this reduces code duplication and allows the responses to be redefined without having to recreate multiple actions.
* The user can hook to actions and think in terms of semantics rather than worrying about the specifics of pattern matching.  This also means user's hooks to core events automatically benefit from any updates in Core to accommodate game changes to strings.  eg: If the string for a specific status effect changes the user's handler will still fire and they need not manually update any action matching.

# Using the Event System
`_event_register {eventName} {handlerName} {command}` Registers a handler named handerName to the named event to execute command.  


`_event_oneshot {eventName} {handlerName} {command}` Registers a handler named handlerName to named event to execute command once then unregistering itself.  


`_event_remove_event {eventName}` Removes all handler registrations to the named event.  

`_event_remove_handler {handlerName}` Removes all registered event handlers with the name handerName to any events.

`_event_remove_specific {eventName} {handlerName}` Removes the named hander from the named event.  

`_event_raise {eventName} [...]`  Raises the named event calling all registered handlers.  Any additional arguments are passed to every handler.  