The various things I am or would like to work on, as time permits, ordered by what I feel is most urgent/important.

## Shut down the test server and configure a new backup solution

The test server is currently unused outside of being an extra location for our daily backups yet it costs us the same amount monthly as the production server. It should be shut down/removed from the DigitalOcean account to save money, and we should configure another backup solution. Something that functions like Dropbox but allows free communal/team access for open source projects would be ideal, if it exists.

We'd have to modify the backup service (`/etc/systemd/system/sneezybackup.service` on the production server) script (`/usr/local/bin/sneezymudbackup.sh` on the production server) to upload the daily backups to that host as well.

## Find a new server host other than DigitalOcean

DigitalOcean doesn't accept OpenCollective's virtual credit cards, which would allow us to set up automatic recurring payments from the OpenCollective account. We should find a new VPS host - preferably where we can get better performance for less money - that does accept the OpenCollective virtual cards.

## Merge the sneezymud-docker repo into the main sneezymud repo

Having a separate repo for our Docker builds/deployment causes extra work (for instance, having to simultaneously push/merge new branches in both repos for certain types of changes) and can be confusing to those without significant time spent learning how it all works. It'd be nice to have the build tools merged into the main code repo.

## Refactor the SConstruct file to modernize and improve the Docker build files/process

The SConstruct file in its current state contains a lot of unnecessary, not very useful, mildly buggy, or just poorly organized code. It needs a refactor to improve almost all aspects of it.

Additionally, the Docker build files could use some improvements and streamlining.

I currently have a branch in progress and close to completion for this item.

## Figure out a better system for capturing db changes from in-game commands in the repo's SQL dumps

Currently any updates made in-game by builders using the classic oedit/redit/medit commands are saved directly to the database specific to their instance of the game. If we want to capture those changes in the repo, we're required to manually run a script on the live server that dumps the relevant tables from the db, then commit the resulting .sql files and merge them into the _Setup_data directory via PR.

Obviously this is an annoying process to go through frequently and leads to the database backups in the repo being very out of date compared to the live db. This can also lead to issues when making code changes, like adding a reference to a vnum that exists in the live db but not in the backups, if one wants to test out some prospective changes before merging them.

We should figure out a better system that makes it easy for builders to make changes while also making it easy to regularly capture those changes in the repo.

## Overhaul the data storage/persistence strategies we use and move instance-specific code to data

With Sneezy being open source, it should be possible for many different instances of the game - each with a different playerbase and potentially containing entirely different zones, rooms, mobs, etc based on the designs of the builders in that instance - to be run simultaneously with all of them utilizing identical game mechanics from the shared codebase.

### Instance-specific references in the code

The codebase itself shouldn't reference any data that could be unique to a given game instance - for instance, specific vnums that might not exist or reference the same object in every instance.

We need to parse the code for any places where this is being done and refactor it to move those references to the database so that they're persisted alongside the instance of the game in which they're used.

### Game world data

Spinning of a new instance of the game would be pointless if there wasn't some baseline game world data to load - zones, rooms, mobs, objects, etc. We should define some baseline world data (perhaps the state of the game when it was first open-sourced) that can be stored in a separate directory in the repo and left unmodified for any future game instances to use. Then backing up any customizations to the game world data would be the responsibility of the maintainers of each specific game instance.