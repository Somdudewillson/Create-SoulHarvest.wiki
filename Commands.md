Create: Soul Harvest's entity drop scanning system can be controlled by the following commands.

***

#### `/create_soul_harvest drop_cache_flush` - Deletes all existing scan data and regenerates it from scratch
If you've added new mods that modify mob drops or add mobs that were not automatically detected, this is the command to run.
It's irreversible (unless you took a backup of the drop cache file), but rescanning drops is a fairly quick process. Note that while items attuned to a soul will persist, they won't have recipes until the rescan finishes.

***

#### `/create_soul_harvest drop_cache_progress` - Prints the current drop cache scan progress to the log