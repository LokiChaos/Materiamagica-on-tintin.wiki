Aliases are expressions that are shorthand for longer/more complex commands.  They serve a dual-purpose in Tintin++.  The obvious use is creating easier to type commands for the user to invoke while playing, the other is to create subroutines to reduce redundant code or isolate sections for clarity.  To define an alias:
```
#alias {myAlias} {
	#echo {This is printed when myAlias is called};
}
```

This framework uses aliases extensively as part of the [event handler](Event System), standard library, and internally to isolate code into logical units.  Aliases used as internal subroutines or event handlers are, [by convention](Naming-Conventions#aliases), prepended with an underscore `(\_)`.  There is a wildcard alias defined to catch and print an error should any undefined alias be called starting with an underscore.  

Aliases can accept arguments, they are referenced by the Tintin++ standard `%[1-99]` and `%0` references all arguments as one unit.  Normally arguments are space delineated, but `{}` may be used to demarcate arguments.  For example:
```
myAlias foo {bar baz} panda
%1 = foo
%2 = bar baz
%3 = panda
%0 = foo {bar baz} panda
```
If an alias does not reference _any_ arguments in its code block, all trailing words are treated as separate commands.  So to combine both examples above, myAlias would be called, then foo would be sent to the game, likely resulting in an invalid command error.  Should at least one `%[0-99]` reference be made, even in a `#nop` command then all trailing input until an unescaped `;` will be treated as arguments.  This is relevant when creating one's own event handlers.