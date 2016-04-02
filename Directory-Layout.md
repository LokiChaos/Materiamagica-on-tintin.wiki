This framework resides in just one directory, it is intended to be installed in a user's home directory (default is `/home/$USER/.tt`).  The `./bin` should be added to the user's `$PATH`.

```
├── bin/
├── char/
├── core/
│   ├── ...
│
├── data/
├── doc/
├── etc/
│   └── skel/
│       ├── log/
│       └── var/
├── init/
├── lib/
├── libexec/
│   └── precomp/
├── local/
├── maps/
├── modules/
│   ├── ...
│
├── rc/
└── tmp/
```
`bin/` contains shell scripts that should be in `$PATH` so that the user can directly run them.  
`char/` contains subdirectories that contain the per-session/character config files, customb scripts, and log files.  
`core/` contains tintin++ scripts that provide the central framework, these should not need to be edited by the user.  Customization can be done within `char/$SESSION_NAME/`.  
`data/` contains tables and databases with static game-related data.  
`etc/` contains global configuration settings.  
`init/` contains tintin++ scripts for initializing the client and the login system.  
`lib/` contains tintin++ scripts that consist of utility/library routines that are game agnostic.  
`libexec/` contains binaries and non-tintin scripts that are called internally by the client.  
`local/` contains tintin++ scripts that override files in the `core/` directory.  
`rc/` contains supplementary tintin++ scripts to be loaded after the core system is loaded.  
...

Each session has it's own structure in char/
```
char/$SESSION/
├── caps.sh
├── coreConfig.tt
├── local/
├── log/
├── modules/
├── modulesConfig.tt
├── rc/
│   ├── actions.tt
│   ├── alias.tt
│   ├── events.tt
│   ├── macros.tt
│   └── subs.tt
└── var/
    ├── cmdhistory.hist
    ├── lastSessionBackup.tt
    └── persistent.tt
```
`local`  
Holds scripts that override those found in core.  Should the user need to alter the behaviour of the core system they can copy the file here (preserving path) and edit them to make any changes.  This makes it easy to customize, but still update the core system and the changes can be disabled via a simple file rename (say *.tt to *.tt.disabled).  
`log`  
Holds the log files for that session.  This included the master log and each channel log.  
`modules`  
This includes directories of per-session modules.  The same structure and standards apply as with the global modules.  Each module will have it's own directory and so forth.  This allows the user to have modules that are session specific.  
`rc`  
rc, 'run commands' are scripts that are parsed after the Core system is loaded.  This is where the user will want to add the majority of their customizations.  The directory structure within is open.  Files will be automatically read in as classes based on the file name.  Specifically `rc/<path>` So `char/$SESSION/rc/alias/wizard.tt` would be loaded as class `rc/alias/wizard`

TODO: finish
