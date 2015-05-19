Tintin++ has a powerful trigger/action system.  It can use both its own pattern matching as well as PCRE.  However, there is one notable limitation: only one action can ever be triggered by a single line from the MUD.  This means even if multiple actions match, only the first will execute.  To overcome this there is the [event system](Event System).  Most Core actions raise an event and that will call all handlers registered to that event.

Users should hook to these events if there is already an action in Core.  Should there not be an action the user is encouraged to have that trigger raise an event and document it so that others can register with it.  This prevents the case where two actions conflict and one is not called.

A few things to keep in mind when adding a new action:
* Many actions are provided in Core, check to see if hooking to an [existing event](Core Events) is possible before adding a new action.
* Action patterns should be a strict as possible, both to limit blocking other actions and to prevent mis-triggers.
* The default priority is 5, Core generally uses this so if there is a specific reason to override using a priority less than 5 will always match first.  Priorities higher than 5 will only be checked if no Core actions match.
* If an action's trigger line can only appear under certain circumstances, consider using the Class system to only keep an action loaded when required.  Core follows this convention and attempts to keep the fewest possible actions loaded.  While the matching code is very efficient, keeping unnecessary actions loaded does slow things down or might inadvertently interfere with other actions.

From tintin++'s in-client documentation:
```
Command: #action {search string} {commands} {priority}

         Have tintin search for a certain string of text from the mud, if the
         string is found it will execute the commands.  Variables %1 to %99
         are substituted from the input string, and can be used in the command.

         If the search string starts with ~, color codes must be matched, which
         you can see by enabling: #config {convert meta} on.

         The following Perl compatible regular expression options are available:

       ^ force match of start of line.
       $ force match of end of line.
  %1-%99 lazy match of any text, available at %1-%99.
      %0 should be avoided in triggers, and if left alone lists all matches.
     { } embed a raw regular expression, available at %1-%99 + 1.
         [ ] . + | ( ) ? * are treated as normal text unlessed used within
         braces. Keep in mind that { } is replaced with ( ) automatically.

         Of the following the (lazy) match is available at %1-%99 + 1

      %w match zero to any number of letters.
      %W match zero to any number of non letters.
      %d match zero to any number of digits.
      %D match zero to any number of non digits.
      %s match zero to any number of spaces.
      %S match zero to any number of non spaces.

      %? match zero or one character.
      %. match one character.
      %+ match one to any number of characters.
      %* match zero to any number of characters.

      %i matching becomes case insensitive.
      %I matching becomes case sensitive (default).

         Actions can be triggered by the showme command.
```

Other helpful notes:
* It should be noted using %0 in the actions commands will reference the entire matching line.
* The utility library provides the alias std_action_oneshot to make actions that fire once and remove themselves.
* Creating an action with __exactly__ the same pattern will replace the existing action entirely.  Be careful especially with one-shot actions to not clobber an existing action.