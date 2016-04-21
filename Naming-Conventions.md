Because tintin++ lacks any concept of scope or namaspaces care must be taken to avoid inadvertently clobbering [variables](Variables), [aliases](Aliases), and [functions](Functions).  
# Variables
This framework assumes (and to the extent it can, enforces) the following:
* Variables of the form `${__%*}` are temporary local variables and can be freely set or #unvar'd  They should be used internally within a single alias or action and then cleaned up as soon as they are no longer needed.
* Variables of the form `${_:%*}` are temporary local variables for library functions and aliases.  
* Variables of the form `${_%*}` are considered internal, and session-persistent.  User's code may use and even set these values (though with extreme care) and shouldn't #unvar them.
* Variables without underscores are not generally used within the framework, this keeps them free for the User.
* Variables of the form `${:%*}` are used for persistent variables system.  Excepting internally when saving and loading values no variable should ever start with a colon.

# Aliases
Tintin++ scripts generally use [aliases](Aliases) as subroutines that don't have return values (tintin++ provides [functions](Functions)) for that.  This framework uses aliases that start with an underscore `(_)` internally.  Similarly to variables, a double-underscore prefix `(__)` denotes a temporary alias.

Aliases that provide commands to be directly invoked in-game shouldn't start with an underscore.

#Functions
Functions may only contain `[a-zA-Z0-9_]` characters, this framework provides a standard library of functions named `libname_functionName`.  Internally, helper functions will be `libname__helperFunction`.  User-created functions should use camelCase and avoid underscores, unless creating a new library where it should follow the standard for other libraries.

# Classes
Classes use a hierarchal namespace delineated with `/` CamelCase is preferred to make multi-word sections more readable.  The following are reserved and/or have special meaning:
`core/*`  
Contains all classes that are part of the core system.  
`rc/*`  
Is reserved for the automatically assigned classes for the 'run command' system.  This makes it easy to re-load as the user develops their own customizations.
`config/*`
Contains configuration variables.
`usr/*`
Contains all per-session classes.

# Actions
Actions don't have a specific naming convention, as they don't have names.  However they merit mention here as defining a new action with an identical pattern to another one will clobber the old action.  Care should be taken to avoid unnecessary action definitions and that patterns are as specific as possible.  

# Events
Unlike actions, events have names.  TODO: add the naming convention for events