# The things I'm working on, as time permits, ordered by what I feel is most urgent/important

## Shut down the test server and configure a new backup solution

The test server is currently unused outside of being an extra location for our daily backups yet it costs us the same amount monthly as the production server. It should be shut down/removed from the DigitalOcean account to save money, and we should configure another backup solution. Something that functions like Dropbox but allows free communal/team access for open source projects would be ideal, if it exists.

We'd have to modify the backup service (`/etc/systemd/system/sneezybackup.service` on the production server) script (`/usr/local/bin/sneezymudbackup.sh` on the production server) to upload the daily backups to that host as well.

## Find a new server host other than DigitalOcean

DigitalOcean doesn't accept OpenCollective's virtual credit cards, which would allow us to set up automatic recurring payments from the OpenCollective account. We should find a new VPS host - preferably where we can get better performance for less money - that does accept the OpenCollective virtual cards.

## Refactor the SConstruct file to modernize and improve the build process

The SConstruct file in its current state contains a lot of unnecessary, not very useful, mildly buggy, or just poorly organized code. It needs a refactor to improve almost all aspects of it. I currently have a branch in progress and close to completion for this item.

## 