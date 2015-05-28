# Storage window

Here you can store your composition made in VisualTtacker to an external file on hard drive and load it back later.

[[https://lh3.googleusercontent.com/_tDS-QHKpLKk/TX_OGCmvDqI/AAAAAAAAAJE/Hxs0RPH5vqk/storage.png]]

External storage file is plain text file and can have any name and extension. Usually are storage files placed in /storage folder.

In each storage file are stored these values:
 * global BPM
 * for each track (1-36):
  * name
  * output channel
  * color
 * for each module loaded in module window:
  * module filename
  * user value 1
  * user value 2
  * user value 3
  * ...
  * user value n
  * end of a list identifier including height of module canvas in pixels

Please note when loading composition all modules and track settings are deleted first and then created according the values stored in storage file.

**reload_composition** causes saving current composition to temporary file and loading it back immediately. This can be used for "extracting" user values to module arguments before duplication or just for automaticaly sorting module abstractions in module window.  

You can also delete/clear composition and track properties by bangs in storage window.

Automatic backup saves actual composition to **automatic_save.tmp** file in storage folder every 300 seconds. Backup time can be changed in `[pd data_storage]` subpatch of program.  

----

Code explanation

Storage system consists of modular storage abstractions placed in /abs folder. Storage.pd controls global values and mstorage.pd controls values inside modules. All the values are sent to `[coll]` object located in `[program]` sub-patch by clicking *save_composition* bang and stored by dialogue window.

After **load_composition** bang global values are loaded directly into appropriate places and stored module values are used as creation arguments of objects created by data_storage sub-patch in `[program]`.

Storage abstractions have one inlet where values desired to store are sent. They are temporarily stored in `[float]` resp. `[symbol]` and sent to `[coll]` on **save_composition** bang. Outlet sends stored values on **load_composition** bang.

[[http://lh3.ggpht.com/_tDS-QHKpLKk/TKH2aRREBLI/AAAAAAAAAHg/gvmLrQMrWMs/w7-storage.jpg]]

`[storage]` abstraction parameters are:

1. **identifier** - symbol which defines type of value. This identifier can be used in further routing of values upon loading. For global values identifier "global" has to be used.
2. **preset number** - it's simply a number of row in `[coll]` file and it defines uniqueness of each preset. Naturally can't be doubled.
3. **number/symbol switch** - defines if value sent to inlet of abstraction should be number or symbol. Need to be determined because pd handles symbols and numbers differently.

Whilst `[storage]` abstraction is universal and can be used in any pd patch `[mstorage]` is modified to handle values of dynamically created module abstractions.

[[https://lh4.googleusercontent.com/_tDS-QHKpLKk/TX_azpeSbWI/AAAAAAAAAJg/sKr3JI3aXBE/mstorage.png]]

`[mstorage]` abstraction parameters are:

1. **module ID** - assigns preset to particular module. Used for grouping values by their module classification in `[coll]` file.
2. **preset number** - defines uniqueness of each preset. Number of row in `[coll]` file is counted from this parameter and ID number. Naturally can't be doubled.
3. **module creation argument** - it's the actual value stored in `[coll]` file, but here value is extracted from module creation parameter. 
4. **number/symbol switch** - defines if value sent to inlet of abstraction should be number or symbol. Need to be determined because pd handles symbols and numbers differently.
5. **initial number** - active only if switch="number". If switch="symbol" this parameter must be 0
6. **initial symbol** active only if switch="symbol" 
  
Initial numbers or symbols are loaded as values right after creation of module. 