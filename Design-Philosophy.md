This script set is more of a client-framework than a client bundle like Ruthgul's MUSHclient.  The intent is to provide some basic functionality that almost everyone will find useful and implement event hooks, set standards and a common library of functions to allow the user to create exactly what they want easily and ease sharing these customizations with others and integrate them together.  

The tintin++ scripting language is powerful, but lacks some features making some of these goals a bit trickier.  To compensate some standards are provided that should allow scripts written independently to be used together without, say, clobbering each other variables (since tt++ lacks any sort of variable [scope](https://en.wikipedia.org/wiki/Scope_(computer_science))).

Standards and tools provided by the framework for users to build upon:
* [Actions](Actions) should raise [events](Event System) and whatever responses should hook to those.
* [Naming conventions](Naming Conventions) for classes, aliases, functions, and variables.
* Scripting conventions to keep stale variables and aliases from hanging around.
* [Module system](Modules Standard) to provide a standard way to load/unload shared scripts both at client startup and during play.
* Common library that provides useful programming tools to limit code duplication within the framework and limit how often users will need to reinvent the wheel.