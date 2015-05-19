Because tintin++ lacks any concept of scope or namaspaces care must be taken to avoid inadvertently clobbering variables, aliases, and functions.  
# Variables
This framework assumes (and to the extent it can, enforces) the following:
* Variables of the form `${__%*}` are temporary local variables and can be freely set or #unvar'd  They should be used internally within a single alias or action and then cleaned up as soon as they are no longer needed.
* Variables of the form `${_%*}` are considered internal, and session-persistent.  User's code may use and even set these values (though with extreme care) and shouldn't #unvar them.
* Variables without underscores are not generally used within the framework, this keeps them free for the User.
* Variables of the form `${:%*}` are used for persistent variables system.  Excepting internally when saving and loading values no variable should ever start with a colon.

# Aliases
Tintin++ scripts generally use aliases as subroutines that don't have return values.  This framework uses aliases that start with an underscore `(\_)` internally.  Similarly to variables, a double-underscore prefix `(\_\_)` denotes a temporary alias.

Aliases that provide commands to be directly invoked in-game shouldn't start with an underscore.