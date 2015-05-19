Tintin itself has specific events the user can hook to with the #event command, much like [#action](Actions).  However instead of a pattern matched against game output, the event is triggered by certain client activities.  Similar to actions only one response can be assigned to a single event at a time.  Subsequent #event commands will override existing bindings.  The core system hooks to the client events and [raises corresponding events](Core Events) for the user to bind to.

The events tintin++ supports are:
```
  [DATE                ] [ ] Triggers on the given date.
  [DAY                 ] [ ] Triggers each day or given day.
  [HOUR                ] [ ] Triggers each hour or given hour.
  [END OF PATH         ] [X] Triggers when walking the last room.
  [IAC                 ] [X] Triggers on telopt negotiation.
  [MAP ENTER MAP       ] [ ] Triggers when entering the map.
  [MAP ENTER ROOM      ] [ ] Triggers when entering a map room.
  [MAP EXIT MAP        ] [ ] Triggers when exiting the map.
  [MAP EXIT ROOM       ] [ ] Triggers when exiting a map room.
  [MINUTE              ] [ ] Triggers each minute or given minute.
  [MONTH               ] [ ] Triggers each month or given month.
  [PROGRAM START       ] [X] Triggers when main session starts.
  [PROGRAM TERMINATION ] [ ] Triggers when main session exists.
  [RECEIVED INPUT      ] [X] Triggers when new input is received.
  [RECEIVED LINE       ] [ ] Triggers when a new line is received.
  [RECEIVED OUTPUT     ] [ ] Triggers when new output is received.
  [RECEIVED PROMPT     ] [X] Triggers when a prompt is received.
  [SCREEN RESIZE       ] [X] Triggers when the screen is resized.
  [SECOND              ] [ ] Trigers each second or given second.
  [SEND OUTPUT         ] [X] Triggers when sending output.
  [SESSION ACTIVATED   ] [ ] Triggers when a session is activated.
  [SESSION CONNECTED   ] [X] Triggers when a new session connects.
  [SESSION DEACTIVATED ] [ ] Triggers when a session is deactivated.
  [SESSION DISCONNECTED] [X] Triggers when a session disconnects.
  [SESSION TIMED OUT   ] [X] Triggers when a session doesn't connect.
  [TIME                ] [ ] Triggers on the given time.
  [VT100 CPR           ] [ ] Triggers on an ESC [ 6 n call.
  [VT100 DA            ] [ ] Triggers on an ESC [ c call.
  [VT100 DECID         ] [ ] Triggers on an ESC Z call.
  [VT100 DSR           ] [ ] Triggers on an ESC [ 5 n call.
  [WEEK                ] [ ] Triggers each week or given week.
  [YEAR                ] [ ] Triggers each year or given year.
```
Those marked with an X have responses bound to them by the core system.