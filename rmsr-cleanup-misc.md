a list of crap that bugs me and needs to be done

### bigs

* why are the objextra and roomextra tables not columns in their respective parent tables?
* make the act() zoo more readable
* there is a *HUGE* amount of redundant boilerplate code in the various cmd handlers and definitions that is begging to be unified, in particular each cmd is defined twice
* unify the editing modes and their data persistence into a TEditor class at desc->editor, including renaming or moving desc->obj and desc->mob
* pass a pre-parsed argument list to the handlers rather than requiring each to do it ad-hoc
* queryqueue should run in a background thread (but delay shutdown till done) and also use varargs rather than forcing the caller to escape their own strings
* refactor spell "affect"s into a container effect/status class that can carry multiple affects, rather than the current implicit "add some more and hope they merged" method
* explicitly make door exits portals and thus a first-class TThing
* unify lockables code (container, door exit, portal) into a mixin
* eating raw meat should occasionally give you disease unless you cook it

### littles

* remove obsolete ::pracsFixed and accompanying toggle
* ensure that mob resistance against plus-weapons properly ordered - a mob should have a higher resistance against +0 than +1 which is higher than +2 etc
* the IS_SET etc macros are badly and randomly named, in particular IS_SET_ONLY and IS_SET_DELETE are used equivalently, the former has NO uses in a non-DELETE context. Add a suite of IS_SET_DELETE_xxx for the various DELETE flags so the eye travels less far. IS_SET_ALL ? IS_SET_EXACT ?
* instead of having separate ansi and uncolored login screens, just strip the ansi seqs out for non-ansi terminals
* convert all descriptor char strings to sstring
* affectedData.be rename & maybe type change, since various code casts random unrelated shit into that var - maybe a union?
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
* abort cmd is a badly-implemented stop equivalent, junk CMD_ABORT

### codesniff

* use gcc's one-func-per-section object file mode, so that it tells us about all the funcs and methods that don't get linked and thus are globally unused.
* clang-scan
* coverity
* pvs studio