a list of crap that bugs me and needs to be done

### bigs

* make the act() zoo more readable
* there is a *HUGE* amount of redundant boilerplate code in the various cmd handlers and definitions that is begging to be unified
* unify the editing modes and their data persistence into a TEditor class at desc->editor, including renaming or moving desc->obj and desc->mob
* pass a pre-parsed argument list to the handlers rather than requiring each to do it ad-hoc
* queryqueue should run in a background thread (but delay shutdown till done) and also use varargs rather than forcing the caller to escape their own strings
* affect code is in desperate need of a refactor & abstractionization

### littles

* `IS_SET_DELETE(rc, DELETE_XXX)` is exactly the same as `(rc == DELETE_XXX)` only with some pointless template bullshit on top and lots of extra typing
* instead of having separate ansi and uncolored login screens, just strip the ansi seqs out for non-ansi terminals
* convert all descriptor char strings to sstring
* affectedData.be rename & maybe type change, since various code casts all kindsa random shit into that var - maybe a union?
* random inappropriate perror usage
* remove obsolete PLR_ and CON_ enums
* de-obfsucate PLR_XXX and CON_XXX enums
* nuke getnamenoc since nobody has colored short names that I know of
* rip various one-use postmaster funcs off TBeing
* convert ignorelist to hash table
* bridges should be in a "raised" not "closed" state
* land quail is a redundant mob name
* water pools should not appear in rooms with water floors
* ITEM_ATTACHED things should not get rusty when it rains

### codesniff

* use gcc's one-func-per-section object file mode, so that it tells us about all the funcs and methods that don't get linked and thus are globally unused.
* clang-scan
* coverity
* pvs studio