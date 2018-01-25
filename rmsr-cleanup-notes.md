a list of crap that bugged me a little

* convert all descriptor char strings to sstring
* rename desc->mob desc->obj holyshit
* affectedData.be rename & maybe type change, since various code casts all kindsa random shit into that var - maybe a union?
* random inappropriate perror usage
* remove obsolete PLR_ and CON_ enums
* de-obfsucate PLR_XXX and CON_XXX enums
* unify the editing modes and their data persistence into a TEditor class at desc->editor
* nuke getnamenoc sinc e nobody has colored names that I know of
* rip various one-use postmaster funcs off TBeing
* convert ignorelist to hash table
* make the act() zoo more readable
