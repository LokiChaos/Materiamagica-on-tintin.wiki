This framework resides in just one directory, it is intended to be installed in a user's home directory (default is `/home/$USER/.tt`).  The `./bin` should be added to the user's `$PATH`.

```
├── bin
├── char
├── core
│   ├── ...
│
├── data
├── doc
├── etc
│   └── skel
│       ├── log
│       └── var
├── lib
│   └── precomp
├── maps
├── modules
│   ├── ...
│
└── tmp
```
`bin/` contains shell scripts that should be in `$PATH` so that the user can directly run them.  
`char/` contains subdirectories that contain the per-session/character config files, customb scripts, and log files.  
`core/` contains tintin++ scripts that provide the central framework, these should not need to be edited by the user.  Customization can be done within `char/$SESSION_NAME/`.  
`data/` contains tables and databases with static game-related data.  

TODO: finish
