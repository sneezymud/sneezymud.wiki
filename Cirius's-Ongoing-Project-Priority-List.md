The various things I am or would like to work on, as time permits, ordered by what I feel is most urgent/important/interesting. Written down here primarily to keep myself organized/focused but also for visibility.

## Modernize and improve the build process and enable C++20 features  - **COMPLETE** ✅

>The SConstruct file in its current state contains a lot of unnecessary, not very useful, mildly buggy, or just poorly organized code. It needs a refactor to improve almost all aspects of it. I currently have a branch in progress and close to completion for this item.
>
>Additionally, there are a lot of really useful features in C++20 that I'd like to be able to use, so updating the build to use that would be awesome (and should be easy).
>
>Update: Alternatively, I'm considering converting the project to use CMake instead of SCons, as CMake seems to be the modern standard for C++ build systems.

This is done and merged - build system converted to CMake with C++20 support and many useful new features.

## Convert flat files (especially pfiles) in `lib/mutable` directory to database storage or text file format (JSON, YAML, etc)

A lot of really important game world and player data - pfiles, room data files, etc - are stored as raw binary data files in a directory on the server. The most serious implication of this is that we can't make *any* changes to the structure of the data that gets saved to pfiles without invalidating all the existing pfiles unless we write migrations to accompany each change - which could be doable, but is complex and error prone. This severely restricts the type of changes we can make to gameplay in the code.

We badly need to get this mutable data converted to a new storage medium, but it'll require some serious thought and design to make sure it's done correctly and logically.

## Clean up includes project-wide

This one just annoys me. The codebase uses tons of implicit includes at the moment instead of following the best practice of including the header for everything being referenced in a given file. This leads to tons of unnecessary recompilation when making simple changes and is just ugly.

## Clean up class definitions project-wide

Most of the classes in the game use a lot of old/outdated/deprecated syntax and conventions that go against modern best pracice - for instance, unnecessarily declaring and defining copy and move constructors/operator overloads instead of relying on the defaults provided by the compiler.

This is a large project but can be tackled on a file-by-file or class-by-class basis and will cut down on the amount of redundant code in the project dramatically.

## Figure out a better system for reflecting changes to game world data in the database in the repo's SQL dumps

Currently any updates made in-game by builders using the classic oedit/redit/medit commands are saved directly to the database specific to their instance of the game. If we want to capture those changes in the repo, we're required to manually run a script on the live server that dumps the relevant tables from the db, then commit the resulting .sql files and merge them into the _Setup_data directory via PR.

Obviously this is an annoying process to go through frequently and leads to the database backups in the repo being very out of date compared to the live db. This can also lead to issues when making code changes, like adding a reference to a vnum that exists in the live db but not in the backups, if one wants to test out some prospective changes before merging them.

We should figure out a better system that makes it easy for builders to make changes while also making it easy to regularly capture those changes in the repo.

**Update**: I've done a fair amount of work towards this in my overhaul of the sneezymud-docker repo mentioned above. The plan is to add creating incremental database dumps to the nightly backup script, then add a GitHub Action to the main repo that periodically downloads and commits those database dumps. I'm pretty confident this approach will work, just a matter of putting the time into writing/testing the script.

## Overhaul the data storage/persistence strategies we use and move instance-specific code to data

With Sneezy being open source, it should be possible for many different instances of the game - each with a different playerbase and potentially containing entirely different zones, rooms, mobs, etc based on the designs of the builders in that instance - to be run simultaneously with all of them utilizing identical game mechanics from the shared codebase.

### Instance-specific references in the code

The codebase itself shouldn't reference any data that could be unique to a given game instance - for instance, specific vnums that might not exist or reference the same object in every instance. Unfortunately, right now the code is tightly coupled to much of the game data stored in the database (making the database dumps critical to maintain, which is difficult).

We need to parse the code for any places where this is being done and refactor it to move those references to the database so that they're persisted alongside the instance of the game in which they're used.

### Game world data

Spinning of a new instance of the game would be pointless if there wasn't some baseline game world data to load - zones, rooms, mobs, objects, etc. We should define some baseline world data (perhaps the state of the game when it was first open-sourced) that can be stored in a separate directory in the repo and left unmodified for any future game instances to use. Then, backing up any customizations to the game world data beyond that would be the responsibility of the maintainers of each specific game instance. This would also allow builders to contribute their work to only specific instances of the game, if they so desired.

## Shut down the test server and configure a new backup solution - **COMPLETE** ✅

> The test server is currently unused outside of being an extra location for our daily backups yet it costs us the same amount monthly as the production server. It should be shut down/removed from the DigitalOcean account to save money, and we should configure another backup solution. Something that functions like Dropbox but allows free communal/team access for open source projects would be ideal, if it exists.
>
> We'd have to modify the backup service (`/etc/systemd/system/sneezybackup.service` on the production server) script (`/usr/local/bin/sneezymudbackup.sh` on the production server) to upload the daily backups to that host as well.

The test server is no more and we're now storing nightly backups in a private GitHub repo under the SneezyMUD org.

## Find a new server host other than DigitalOcean - **COMPLETE** ✅

> DigitalOcean doesn't accept OpenCollective's virtual credit cards, which would allow us to set up automatic recurring payments from the OpenCollective account. We should find a new VPS host - preferably where we can get better performance for less money - that does accept the OpenCollective virtual cards.

We've successfully migrated to a new server hosted by OVHCloud, gaining a noticeable increase in performance and an overall drop in monthly costs.

We still haven't solved the automatic payment issue, unfortunately, due to OpenCollection struggling to find a way to provide virtual credit cards. This may be something we simply can't solve, but at least now with OpenCollective people can submit invoices for reimbursement easily and transparently.

## ~~Merge~~ Overhaul the sneezymud-docker repo ~~into the main sneezymud repo~~ - **COMPLETE** ✅

> Having a separate repo for our Docker builds/deployment causes extra work (for instance, having to simultaneously push/merge new branches in both repos for certain types of changes) and can be confusing to those without significant time spent learning how it all works. It'd be nice to have the build tools merged into the main code repo.

---

>I ended up doing a complete overhaul of the sneezymud-docker repo (currently only in [its own branch](https://github.com/sneezymud/sneezymud-docker/tree/overhaul-repo), not yet merged to master) that solves most of this headache by having Docker Compose use the Dockerfile in the main sneezymud repo to build the images for the `sneezy` container.
>
>I'm using this new branch to manage the containers on the live server and it's working very well so far. I might still consider merging the two repos eventually, but it's low priority now.

Update: The overhaul has been officially merged to the main branch of the sneezymud-docker repo and is "in production", with some useful new functionality added.