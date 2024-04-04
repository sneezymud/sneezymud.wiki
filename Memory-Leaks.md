Leaks detected by LeakSanitizer after 12 days of uptime.

```
=================================================================
==22==ERROR: LeakSanitizer: detected memory leaks

Direct leak of 1543960 byte(s) in 17545 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e276b7d5 in bootWorld code/sys/db.cc:757
    #2 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #3 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #4 0x5567e2503191 in main code/main.cc:103
    #5 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 1200479 byte(s) in 6647 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e27ef543 in generate_obj_index() code/sys/indexdata.cc:239
    #3 0x5567e27724a9 in bootDb() code/sys/db.cc:445
    #4 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #5 0x5567e2503191 in main code/main.cc:103
    #6 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 594760 byte(s) in 16490 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a7287 in raw_read_rentObject code/misc/rent.cc:277
    #3 0x5567e34a7287 in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34bc39f in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1059
    #6 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #7 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #8 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #9 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 461926 byte(s) in 6560 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a7287 in raw_read_rentObject code/misc/rent.cc:277
    #3 0x5567e34a7287 in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #6 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #7 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #8 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #9 0x5567e2503191 in main code/main.cc:103
    #10 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 394585 byte(s) in 16490 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a726f in raw_read_rentObject code/misc/rent.cc:274
    #3 0x5567e34a726f in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34bc39f in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1059
    #6 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #7 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #8 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #9 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 366575 byte(s) in 16490 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a7257 in raw_read_rentObject code/misc/rent.cc:271
    #3 0x5567e34a7257 in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34bc39f in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1059
    #6 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #7 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #8 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #9 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 259125 byte(s) in 6560 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a7257 in raw_read_rentObject code/misc/rent.cc:271
    #3 0x5567e34a7257 in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #6 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #7 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #8 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #9 0x5567e2503191 in main code/main.cc:103
    #10 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 246414 byte(s) in 6560 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a726f in raw_read_rentObject code/misc/rent.cc:274
    #3 0x5567e34a726f in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #6 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #7 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #8 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #9 0x5567e2503191 in main code/main.cc:103
    #10 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 185141 byte(s) in 4503 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a7287 in raw_read_rentObject code/misc/rent.cc:277
    #3 0x5567e34a7287 in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #6 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #7 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #8 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 184452 byte(s) in 15371 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2728f8b in TMobileCache::preload() code/sys/db.cc:1954
    #2 0x5567e27735cb in bootDb() code/sys/db.cc:457
    #3 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #4 0x5567e2503191 in main code/main.cc:103
    #5 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 119230 byte(s) in 6647 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e27eeff9 in generate_obj_index() code/sys/indexdata.cc:238
    #3 0x5567e27724a9 in bootDb() code/sys/db.cc:445
    #4 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #5 0x5567e2503191 in main code/main.cc:103
    #6 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 112707 byte(s) in 4503 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a726f in raw_read_rentObject code/misc/rent.cc:274
    #3 0x5567e34a726f in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #6 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #7 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #8 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 90803 byte(s) in 4503 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a7257 in raw_read_rentObject code/misc/rent.cc:271
    #3 0x5567e34a7257 in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #6 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #7 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #8 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 39258 byte(s) in 910 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a729f in raw_read_rentObject code/misc/rent.cc:280
    #3 0x5567e34a729f in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #6 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #7 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #8 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 32816 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4075808 in __interceptor_malloc ../../../../src/libsanitizer/asan/asan_malloc_linux.cc:144
    #1 0x7f5dc3810f18 in opendir (/lib/x86_64-linux-gnu/libc.so.6+0xddf18)

Direct leak of 29640 byte(s) in 39 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #8 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #9 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #10 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 21280 byte(s) in 28 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34a50bf in ItemLoad::raw_read_item() code/misc/rent.cc:552
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #6 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #7 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #8 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 20520 byte(s) in 27 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34a50bf in ItemLoad::raw_read_item() code/misc/rent.cc:552
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #6 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #7 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #8 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 12570 byte(s) in 300 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a729f in raw_read_rentObject code/misc/rent.cc:280
    #3 0x5567e34a729f in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34bc39f in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1059
    #6 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #7 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #8 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #9 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 11461 byte(s) in 276 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a7287 in raw_read_rentObject code/misc/rent.cc:277
    #3 0x5567e34a7287 in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34bc39f in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1059
    #6 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #7 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #8 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #9 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #10 0x5567e2503191 in main code/main.cc:103
    #11 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 8360 byte(s) in 11 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #8 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #9 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #10 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 7280 byte(s) in 10 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708bc9 in makeNewObj(itemTypeT) code/sys/db.cc:3854
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #4 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #5 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #6 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #7 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #8 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #9 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #10 0x5567e3fc4014 in spontaneousCombust(TBeing*, TBeing*, int, short, int) code/disc/disc_wrath.cc:1028
    #11 0x5567e3fc62e8 in spontaneousCombust(TBeing*, TBeing*) code/disc/disc_wrath.cc:1094
    #12 0x5567e368ae59 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2206
    #13 0x5567e368e77b in TBeing::doPray(char const*) code/misc/spell_parser.cc:721
    #14 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #15 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #16 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #17 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #18 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 6250 byte(s) in 276 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a726f in raw_read_rentObject code/misc/rent.cc:274
    #3 0x5567e34a726f in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34bc39f in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1059
    #6 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #7 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #8 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #9 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #10 0x5567e2503191 in main code/main.cc:103
    #11 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 5985 byte(s) in 276 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a7257 in raw_read_rentObject code/misc/rent.cc:271
    #3 0x5567e34a7257 in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34bc39f in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1059
    #6 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #7 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #8 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #9 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #10 0x5567e2503191 in main code/main.cc:103
    #11 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 5320 byte(s) in 7 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2bab17f in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:2076
    #8 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 4560 byte(s) in 6 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2bac5e4 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1909
    #8 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 3456 byte(s) in 48 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27284eb in TMobileCache::preload() code/sys/db.cc:1943
    #2 0x5567e27735cb in bootDb() code/sys/db.cc:457
    #3 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #4 0x5567e2503191 in main code/main.cc:103
    #5 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 3040 byte(s) in 4 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #4 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e38daf81 in charge code/cmd/cmd_charge.cc:266
    #9 0x5567e38daf81 in TBeing::doCharge(char const*, TBeing*) code/cmd/cmd_charge.cc:310
    #10 0x5567e336cbba in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1617
    #11 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #12 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #13 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #14 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 3040 byte(s) in 4 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #8 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 3040 byte(s) in 4 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #4 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #8 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #9 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #10 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 2513 byte(s) in 211 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e3357f57 in mud_str_dup(char const*) code/misc/parse.cc:3517
    #3 0x5567e39811c4 in buildHelpIndex() code/cmd/cmd_help.cc:1204
    #4 0x5567e2773e71 in bootDb() code/sys/db.cc:466
    #5 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #6 0x5567e2503191 in main code/main.cc:103
    #7 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 2280 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708df9 in makeNewObj(itemTypeT) code/sys/db.cc:3848
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e311a22c in TBeing::postmasterReceiveMail(TMonster*) code/misc/mail.cc:537
    #4 0x5567e311f62a in postmaster(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/mail.cc:307
    #5 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #6 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #7 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 2280 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2ba7434 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1941
    #8 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 2184 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708bc9 in makeNewObj(itemTypeT) code/sys/db.cc:3854
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #4 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #5 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #6 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #7 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #8 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #9 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 2055 byte(s) in 43 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a729f in raw_read_rentObject code/misc/rent.cc:280
    #3 0x5567e34a729f in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #6 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #7 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #8 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #9 0x5567e2503191 in main code/main.cc:103
    #10 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 1979 byte(s) in 185 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e3357f57 in mud_str_dup(char const*) code/misc/parse.cc:3517
    #3 0x5567e3980cf4 in buildHelpIndex() code/cmd/cmd_help.cc:1186
    #4 0x5567e2773e71 in bootDb() code/sys/db.cc:466
    #5 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #6 0x5567e2503191 in main code/main.cc:103
    #7 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 1536 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094f9 in makeNewObj(itemTypeT) code/sys/db.cc:3828
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #4 0x5567e276012c in runResetCmdE(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:2891
    #5 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #6 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #7 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #8 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #9 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #10 0x5567e479eea5 in flameWeapon(TBeing*, cmdTypeT, char const*, TObj*, TObj*) code/spec/spec_objs_weapons.cc:1881
    #11 0x5567e4695a89 in TObj::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_objs.cc:103
    #12 0x5567e29fc858 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4332
    #13 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #14 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #15 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 1520 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #8 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 1520 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2baa0e0 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1826
    #8 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 1520 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e474c19e in doHarm(TBeing*, TBeing*, TObj*) code/spec/spec_objs_deikhan_sword.cc:116
    #9 0x5567e474c3db in deikhanSword(TBeing*, cmdTypeT, char const*, TObj*, TObj*) code/spec/spec_objs_deikhan_sword.cc:154
    #10 0x5567e4695a89 in TObj::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_objs.cc:103
    #11 0x5567e29fc858 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4332
    #12 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #13 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #14 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 1520 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #4 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #8 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 1472 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2709289 in makeNewObj(itemTypeT) code/sys/db.cc:3836
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34f3db2 in ItemLoadDB::raw_read_item(int, int&) code/misc/rent.cc:747
    #4 0x5567e34fc04b in TMonster::loadItem(int, int) code/misc/rent.cc:1310
    #5 0x5567e357f651 in shopping_buy(char const*, TBeing*, TMonster*, int) code/misc/shop.cc:535
    #6 0x5567e359e62e in shop_keeper(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/shop.cc:2356
    #7 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #8 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #9 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #10 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #11 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #12 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #13 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 1472 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708a49 in makeNewObj(itemTypeT) code/sys/db.cc:3908
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34a50bf in ItemLoad::raw_read_item() code/misc/rent.cc:552
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #6 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #7 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #8 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 1456 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708bc9 in makeNewObj(itemTypeT) code/sys/db.cc:3854
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #4 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #5 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #6 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #7 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #8 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #9 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e323ef85 in TBeing::doHit(sstring const&, TBeing*) code/misc/offense.cc:94
    #12 0x5567e324979a in TBeing::doKill(char const*, TBeing*) code/misc/offense.cc:496
    #13 0x5567e3372218 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1165
    #14 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #15 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #16 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #17 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #18 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #19 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #20 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #21 0x5567e2503191 in main code/main.cc:103
    #22 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 1056 byte(s) in 33 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #3 0x5567e29fbaee in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4016
    #4 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #5 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #6 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #7 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #8 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #9 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #10 0x5567e2503191 in main code/main.cc:103
    #11 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 864 byte(s) in 20 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a729f in raw_read_rentObject code/misc/rent.cc:280
    #3 0x5567e34a729f in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34bc39f in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1059
    #6 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #7 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #8 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #9 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #10 0x5567e2503191 in main code/main.cc:103
    #11 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e38c84e2 in TBeing::bodyslamHit(TBeing*) code/cmd/cmd_bodyslam.cc:208
    #9 0x5567e38cbfad in TBeing::bodyslam(TBeing*) code/cmd/cmd_bodyslam.cc:248
    #10 0x5567e38cc823 in TBeing::doBodyslam(char const*, TBeing*) code/cmd/cmd_bodyslam.cc:296
    #11 0x5567e3370b15 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1252
    #12 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #13 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #14 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #15 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #4 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2ba7434 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1941
    #8 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #4 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e3e70922 in kwaveDamage(TBeing*, TBeing*) code/disc/disc_psionics.cc:789
    #9 0x5567e3e890bc in TBeing::doKwave(char const*) code/disc/disc_psionics.cc:824
    #10 0x5567e336b0fe in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1800
    #11 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #12 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #13 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #14 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #8 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #9 0x5567e323fec1 in TBeing::doHit(sstring const&, TBeing*) code/misc/offense.cc:167
    #10 0x5567e324979a in TBeing::doKill(char const*, TBeing*) code/misc/offense.cc:496
    #11 0x5567e3372218 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1165
    #12 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #13 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #14 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #15 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #4 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e474c19e in doHarm(TBeing*, TBeing*, TObj*) code/spec/spec_objs_deikhan_sword.cc:116
    #9 0x5567e474c3db in deikhanSword(TBeing*, cmdTypeT, char const*, TObj*, TObj*) code/spec/spec_objs_deikhan_sword.cc:154
    #10 0x5567e4695a89 in TObj::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_objs.cc:103
    #11 0x5567e29fc858 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4332
    #12 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #13 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #14 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e39ac473 in TBeing::kneestrikeHit(TBeing*) code/cmd/cmd_kneestrike.cc:259
    #9 0x5567e39b1012 in TBeing::kneestrike(TBeing*) code/cmd/cmd_kneestrike.cc:420
    #10 0x5567e39b13d8 in TBeing::doKneestrike(char const*, TBeing*) code/cmd/cmd_kneestrike.cc:448
    #11 0x5567e336cf52 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1268
    #12 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #13 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #14 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #15 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e38daf81 in charge code/cmd/cmd_charge.cc:266
    #9 0x5567e38daf81 in TBeing::doCharge(char const*, TBeing*) code/cmd/cmd_charge.cc:310
    #10 0x5567e336cbba in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1617
    #11 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #12 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #13 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #14 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #4 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e39ac473 in TBeing::kneestrikeHit(TBeing*) code/cmd/cmd_kneestrike.cc:259
    #9 0x5567e39b1012 in TBeing::kneestrike(TBeing*) code/cmd/cmd_kneestrike.cc:420
    #10 0x5567e39b13d8 in TBeing::doKneestrike(char const*, TBeing*) code/cmd/cmd_kneestrike.cc:448
    #11 0x5567e336cf52 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1268
    #12 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #13 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #14 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #15 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314419f in TMonster::shamanComponentLoader() code/misc/mob_loader.cc:709
    #4 0x5567e31471aa in TMonster::createWealth() code/misc/mob_loader.cc:329
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e2c8b903 in disease_infection(TBeing*, int, affectedData*) code/misc/disease.cc:566
    #9 0x5567e33c65eb in TBeing::updateAffects() code/misc/periodic.cc:750
    #10 0x5567e28294cf in procCharAffects::run(TPulse const&, TBeing*) const code/sys/socket.cc:1180
    #11 0x5567e28214c4 in operator() code/sys/process.cc:197
    #12 0x5567e2822f1b in TScheduler::runChar(int) code/sys/process.cc:212
    #13 0x5567e282389c in TScheduler::run(int) code/sys/process.cc:237
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #4 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #8 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #9 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #10 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e3c22769 in TBeing::stompHit(TBeing*) code/cmd/cmd_stomp.cc:170
    #9 0x5567e3c23d82 in TBeing::stomp(TBeing*) code/cmd/cmd_stomp.cc:196
    #10 0x5567e3c23f5e in TBeing::doStomp(char const*, TBeing*) code/cmd/cmd_stomp.cc:222
    #11 0x5567e336c332 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1258
    #12 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #13 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #14 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #15 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2baa0e0 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1826
    #8 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34f3db2 in ItemLoadDB::raw_read_item(int, int&) code/misc/rent.cc:747
    #4 0x5567e34fc04b in TMonster::loadItem(int, int) code/misc/rent.cc:1310
    #5 0x5567e357f651 in shopping_buy(char const*, TBeing*, TMonster*, int) code/misc/shop.cc:535
    #6 0x5567e359e62e in shop_keeper(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/shop.cc:2356
    #7 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #8 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #9 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #10 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #11 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #12 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #13 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e390c5bb in TBeing::deathstrokeSuccess(TBeing*) code/cmd/cmd_deathstroke.cc:180
    #9 0x5567e3d7ce7b in TBeing::doAdvancedBerserk(TBeing*) code/disc/disc_brawling.cc:237
    #10 0x5567e2a01f14 in perform_violence(int) code/misc/combat.cc:5367
    #11 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34a50bf in ItemLoad::raw_read_item() code/misc/rent.cc:552
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #6 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #7 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #8 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #9 0x5567e2503191 in main code/main.cc:103
    #10 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #4 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #8 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #4 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2bac5e4 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1909
    #8 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #4 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #8 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #9 0x5567e323fec1 in TBeing::doHit(sstring const&, TBeing*) code/misc/offense.cc:167
    #10 0x5567e324979a in TBeing::doKill(char const*, TBeing*) code/misc/offense.cc:496
    #11 0x5567e3372218 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1165
    #12 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #13 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #14 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #15 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #8 0x5567e3e46b2c in TBeing::backstabHit(TBeing*, TThing*, int) code/disc/disc_murder.cc:179
    #9 0x5567e3e4a2ab in backstab(TBeing*, TBeing*) code/disc/disc_murder.cc:351
    #10 0x5567e3e5b975 in TBeing::doBackstab(char const*, TBeing*) code/disc/disc_murder.cc:250
    #11 0x5567e336f3aa in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1577
    #12 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #13 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #14 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #15 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27094a9 in makeNewObj(itemTypeT) code/sys/db.cc:3876
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34a50bf in ItemLoad::raw_read_item() code/misc/rent.cc:552
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #6 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #7 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #8 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #9 0x5567e2503191 in main code/main.cc:103
    #10 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 752 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2be0aa8 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1318
    #2 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #3 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #4 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #5 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #6 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #7 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #8 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #9 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #10 0x5567e2503191 in main code/main.cc:103
    #11 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 752 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708fc9 in makeNewObj(itemTypeT) code/sys/db.cc:3838
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e2757407 in runResetCmdP(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3312
    #4 0x5567e270abfc in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #5 0x5567e270abfc in zoneData::resetZone(bool, bool) code/sys/db.cc:3625
    #6 0x5567e2778feb in bootDb() code/sys/db.cc:580
    #7 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #8 0x5567e2503191 in main code/main.cc:103
    #9 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 752 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708d09 in makeNewObj(itemTypeT) code/sys/db.cc:3880
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34f3db2 in ItemLoadDB::raw_read_item(int, int&) code/misc/rent.cc:747
    #4 0x5567e34fc04b in TMonster::loadItem(int, int) code/misc/rent.cc:1310
    #5 0x5567e35802f0 in shopping_buy(char const*, TBeing*, TMonster*, int) code/misc/shop.cc:553
    #6 0x5567e359e62e in shop_keeper(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/shop.cc:2356
    #7 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #8 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #9 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #10 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #11 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #12 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #13 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 744 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708a99 in makeNewObj(itemTypeT) code/sys/db.cc:3904
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34f3db2 in ItemLoadDB::raw_read_item(int, int&) code/misc/rent.cc:747
    #4 0x5567e34fc04b in TMonster::loadItem(int, int) code/misc/rent.cc:1310
    #5 0x5567e357f651 in shopping_buy(char const*, TBeing*, TMonster*, int) code/misc/shop.cc:535
    #6 0x5567e359e62e in shop_keeper(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/shop.cc:2356
    #7 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #8 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #9 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #10 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #11 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #12 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #13 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 744 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2709489 in makeNewObj(itemTypeT) code/sys/db.cc:3820
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34f3db2 in ItemLoadDB::raw_read_item(int, int&) code/misc/rent.cc:747
    #4 0x5567e34fc04b in TMonster::loadItem(int, int) code/misc/rent.cc:1310
    #5 0x5567e357f651 in shopping_buy(char const*, TBeing*, TMonster*, int) code/misc/shop.cc:535
    #6 0x5567e359e62e in shop_keeper(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/shop.cc:2356
    #7 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #8 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #9 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #10 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #11 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #12 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #13 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 744 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708a99 in makeNewObj(itemTypeT) code/sys/db.cc:3904
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34a50bf in ItemLoad::raw_read_item() code/misc/rent.cc:552
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #6 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #7 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #8 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 736 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2709239 in makeNewObj(itemTypeT) code/sys/db.cc:3840
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e34a50bf in ItemLoad::raw_read_item() code/misc/rent.cc:552
    #4 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #5 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #6 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #7 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #8 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 728 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708bc9 in makeNewObj(itemTypeT) code/sys/db.cc:3854
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #4 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #5 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #6 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #7 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #8 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #9 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #10 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 728 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708bc9 in makeNewObj(itemTypeT) code/sys/db.cc:3854
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #4 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #5 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #6 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #7 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #8 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #9 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #10 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #11 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #12 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #13 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #14 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 728 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e27091c9 in makeNewObj(itemTypeT) code/sys/db.cc:3882
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #4 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #5 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #6 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #7 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #8 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #9 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 728 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708bc9 in makeNewObj(itemTypeT) code/sys/db.cc:3854
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #4 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #5 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #6 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #7 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #8 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #9 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #10 0x5567e3fc4014 in spontaneousCombust(TBeing*, TBeing*, int, short, int) code/disc/disc_wrath.cc:1028
    #11 0x5567e3fc62e8 in spontaneousCombust(TBeing*, TBeing*) code/disc/disc_wrath.cc:1094
    #12 0x5567e368ae59 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2206
    #13 0x5567e368eb2b in TBeing::doPray(char const*) code/misc/spell_parser.cc:726
    #14 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #15 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #16 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #17 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #18 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 728 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708bc9 in makeNewObj(itemTypeT) code/sys/db.cc:3854
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #4 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #5 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #6 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #7 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #8 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #9 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #10 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #11 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #12 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #13 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #14 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 720 byte(s) in 10 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2731448 in TMonster::readMobFromDB(int, bool, TBeing*) code/sys/db.cc:2227
    #2 0x5567e273c104 in read_mobile(int, readFileTypeT) code/sys/db.cc:1698
    #3 0x5567e2740660 in runResetCmdM(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3021
    #4 0x5567e270abfc in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #5 0x5567e270abfc in zoneData::resetZone(bool, bool) code/sys/db.cc:3625
    #6 0x5567e2778feb in bootDb() code/sys/db.cc:580
    #7 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #8 0x5567e2503191 in main code/main.cc:103
    #9 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 635 byte(s) in 82 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e3357f57 in mud_str_dup(char const*) code/misc/parse.cc:3517
    #3 0x5567e3980454 in buildHelpIndex() code/cmd/cmd_help.cc:1129
    #4 0x5567e2773e71 in bootDb() code/sys/db.cc:466
    #5 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #6 0x5567e2503191 in main code/main.cc:103
    #7 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 504 byte(s) in 7 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2731448 in TMonster::readMobFromDB(int, bool, TBeing*) code/sys/db.cc:2227
    #2 0x5567e273c104 in read_mobile(int, readFileTypeT) code/sys/db.cc:1698
    #3 0x5567e2740660 in runResetCmdM(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3021
    #4 0x5567e270abfc in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #5 0x5567e270abfc in zoneData::resetZone(bool, bool) code/sys/db.cc:3625
    #6 0x5567e270e5cd in procZoneUpdate::run(TPulse const&) const code/sys/db.cc:2635
    #7 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #8 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #9 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #10 0x5567e2503191 in main code/main.cc:103
    #11 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 356 byte(s) in 41 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e3357f57 in mud_str_dup(char const*) code/misc/parse.cc:3517
    #3 0x5567e39805f4 in buildHelpIndex() code/cmd/cmd_help.cc:1147
    #4 0x5567e2773e71 in bootDb() code/sys/db.cc:466
    #5 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #6 0x5567e2503191 in main code/main.cc:103
    #7 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 320 byte(s) in 10 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #3 0x5567e29fbaee in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4016
    #4 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #5 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #6 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #7 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #8 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #9 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #10 0x5567e2503191 in main code/main.cc:103
    #11 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 290 byte(s) in 6 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a7287 in raw_read_rentObject code/misc/rent.cc:277
    #3 0x5567e34a7287 in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e350b4ea in loadRepairItem(TBeing*, int, long&, int&, unsigned char&) code/misc/repair.cc:399
    #5 0x5567e351504d in getRepairItem code/misc/repair.cc:419
    #6 0x5567e351504d in TNote::giveToRepairNote(TMonster*, TBeing*, int*) code/misc/repair.cc:892
    #7 0x5567e3504d48 in TNote::giveToRepair(TMonster*, TBeing*, int*) code/misc/repair.cc:870
    #8 0x5567e35229d1 in repairman_give(char const*, TMonster*, TBeing*) code/misc/repair.cc:772
    #9 0x5567e3523e8f in repairman(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/repair.cc:1008
    #10 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #11 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #12 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #13 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #14 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #15 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #16 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 256 byte(s) in 8 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3e4a30e in backstab(TBeing*, TBeing*) code/disc/disc_murder.cc:364
    #3 0x5567e3e5b975 in TBeing::doBackstab(char const*, TBeing*) code/disc/disc_murder.cc:250
    #4 0x5567e336f3aa in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1577
    #5 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #6 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #7 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #8 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #9 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #10 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #11 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #12 0x5567e2503191 in main code/main.cc:103
    #13 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 256 byte(s) in 6 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a729f in raw_read_rentObject code/misc/rent.cc:280
    #3 0x5567e34a729f in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e350b4ea in loadRepairItem(TBeing*, int, long&, int&, unsigned char&) code/misc/repair.cc:399
    #5 0x5567e351504d in getRepairItem code/misc/repair.cc:419
    #6 0x5567e351504d in TNote::giveToRepairNote(TMonster*, TBeing*, int*) code/misc/repair.cc:892
    #7 0x5567e3504d48 in TNote::giveToRepair(TMonster*, TBeing*, int*) code/misc/repair.cc:870
    #8 0x5567e35229d1 in repairman_give(char const*, TMonster*, TBeing*) code/misc/repair.cc:772
    #9 0x5567e3523e8f in repairman(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/repair.cc:1008
    #10 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #11 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #12 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #13 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #14 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #15 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #16 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 184 byte(s) in 6 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a726f in raw_read_rentObject code/misc/rent.cc:274
    #3 0x5567e34a726f in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e350b4ea in loadRepairItem(TBeing*, int, long&, int&, unsigned char&) code/misc/repair.cc:399
    #5 0x5567e351504d in getRepairItem code/misc/repair.cc:419
    #6 0x5567e351504d in TNote::giveToRepairNote(TMonster*, TBeing*, int*) code/misc/repair.cc:892
    #7 0x5567e3504d48 in TNote::giveToRepair(TMonster*, TBeing*, int*) code/misc/repair.cc:870
    #8 0x5567e35229d1 in repairman_give(char const*, TMonster*, TBeing*) code/misc/repair.cc:772
    #9 0x5567e3523e8f in repairman(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/repair.cc:1008
    #10 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #11 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #12 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #13 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #14 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #15 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #16 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 164 byte(s) in 6 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3499a24 in raw_read_sstring code/misc/rent.cc:257
    #2 0x5567e34a7257 in raw_read_rentObject code/misc/rent.cc:271
    #3 0x5567e34a7257 in ItemLoad::raw_read_item() code/misc/rent.cc:529
    #4 0x5567e350b4ea in loadRepairItem(TBeing*, int, long&, int&, unsigned char&) code/misc/repair.cc:399
    #5 0x5567e351504d in getRepairItem code/misc/repair.cc:419
    #6 0x5567e351504d in TNote::giveToRepairNote(TMonster*, TBeing*, int*) code/misc/repair.cc:892
    #7 0x5567e3504d48 in TNote::giveToRepair(TMonster*, TBeing*, int*) code/misc/repair.cc:870
    #8 0x5567e35229d1 in repairman_give(char const*, TMonster*, TBeing*) code/misc/repair.cc:772
    #9 0x5567e3523e8f in repairman(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/repair.cc:1008
    #10 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #11 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #12 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #13 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #14 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #15 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #16 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 160 byte(s) in 5 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3cf02e2 in blindness(TBeing*, TBeing*) code/disc/disc_afflictions.cc:649
    #3 0x5567e368ad6b in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2261
    #4 0x5567e368e77b in TBeing::doPray(char const*) code/misc/spell_parser.cc:721
    #5 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #6 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #7 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #8 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #9 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #10 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #11 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #12 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #13 0x5567e2503191 in main code/main.cc:103
    #14 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 96 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #3 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #4 0x5567e474c19e in doHarm(TBeing*, TBeing*, TObj*) code/spec/spec_objs_deikhan_sword.cc:116
    #5 0x5567e474c3db in deikhanSword(TBeing*, cmdTypeT, char const*, TObj*, TObj*) code/spec/spec_objs_deikhan_sword.cc:154
    #6 0x5567e4695a89 in TObj::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_objs.cc:103
    #7 0x5567e29fc858 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4332
    #8 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #9 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #10 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 96 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3cf02e2 in blindness(TBeing*, TBeing*) code/disc/disc_afflictions.cc:649
    #3 0x5567e368ad6b in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2261
    #4 0x5567e368eb2b in TBeing::doPray(char const*) code/misc/spell_parser.cc:726
    #5 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #6 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #7 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #8 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #9 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #10 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #11 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #12 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #13 0x5567e2503191 in main code/main.cc:103
    #14 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 96 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #3 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #4 0x5567e29fcdfe in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4434
    #5 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #6 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #7 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #8 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #9 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #10 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #11 0x5567e2503191 in main code/main.cc:103
    #12 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 72 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7ab9  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23ab9)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e2b13c94 in oremove(TBeing*, int) code/misc/create_objs.cc:498
    #6 0x5567e2b19fb4 in TPerson::doOEdit(char const*) code/misc/create_objs.cc:557
    #7 0x5567e3371399 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1445
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 64 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #3 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #4 0x5567e29fcdfe in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4434
    #5 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #6 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #7 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #8 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #9 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #10 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #11 0x5567e2503191 in main code/main.cc:103
    #12 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 64 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3d098bf in witherLimb(TBeing*, TBeing*) code/disc/disc_afflictions.cc:1863
    #3 0x5567e368ae00 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2242
    #4 0x5567e368e77b in TBeing::doPray(char const*) code/misc/spell_parser.cc:721
    #5 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #6 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #7 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #8 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #9 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #10 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #11 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #12 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #13 0x5567e2503191 in main code/main.cc:103
    #14 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 42 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb79e4  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x239e4)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e2b13c94 in oremove(TBeing*, int) code/misc/create_objs.cc:498
    #6 0x5567e2b19fb4 in TPerson::doOEdit(char const*) code/misc/create_objs.cc:557
    #7 0x5567e3371399 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1445
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 36 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7ab9  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23ab9)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e2b89d01 in RoomSave code/misc/create_rooms.cc:2942
    #6 0x5567e2b89d01 in TPerson::doRsave(char const*) code/misc/create_rooms.cc:3812
    #7 0x5567e337208d in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1362
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 36 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7ab9  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23ab9)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e28005ef in runMigrations() code/sys/migrations.cc:23
    #6 0x5567e2551d23 in run_the_game() code/sys/comm.cc:68
    #7 0x5567e2503191 in main code/main.cc:103
    #8 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 32 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3e56030 in TTool::garotteMe(TBeing*, TBeing*) code/disc/disc_murder.cc:1091
    #3 0x5567e3e576fe in garrotte(TBeing*, TBeing*) code/disc/disc_murder.cc:1125
    #4 0x5567e3e61c20 in TBeing::doGarrotte(char const*, TBeing*) code/disc/disc_murder.cc:1004
    #5 0x5567e336cd5a in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1608
    #6 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #7 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #8 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #9 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #10 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #11 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #12 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #13 0x5567e2503191 in main code/main.cc:103
    #14 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 32 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #3 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #4 0x5567e368a443 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2537
    #5 0x5567e368e77b in TBeing::doPray(char const*) code/misc/spell_parser.cc:721
    #6 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #7 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #8 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 32 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #3 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #4 0x5567e4189748 in TGenWeapon::smiteWithMe(TBeing*, TBeing*) code/obj/obj_base_weapon.cc:997
    #5 0x5567e3da4ba4 in smite(TBeing*, TBeing*) code/disc/disc_deikhan.cc:306
    #6 0x5567e3da57f0 in TBeing::doSmite(char const*, TBeing*) code/disc/disc_deikhan.cc:271
    #7 0x5567e336cc1c in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1630
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 32 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #3 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #4 0x5567e3c22769 in TBeing::stompHit(TBeing*) code/cmd/cmd_stomp.cc:170
    #5 0x5567e3d7cd11 in TBeing::doAdvancedBerserk(TBeing*) code/disc/disc_brawling.cc:235
    #6 0x5567e2a01f14 in perform_violence(int) code/misc/combat.cc:5367
    #7 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #8 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #9 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #10 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #11 0x5567e2503191 in main code/main.cc:103
    #12 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 32 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e329ae99 in TMonster::addFeared(TBeing*) code/misc/opinion.cc:387
    #2 0x5567e3254d28 in TBeing::doFlee(char const*) code/misc/offense.cc:1078
    #3 0x5567e45be4a1 in DragonBreath(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/spec/spec_mobs_dragon.cc:250
    #4 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #5 0x5567e3193c63 in TMonster::mobileActivity(int) code/misc/mobact.cc:3664
    #6 0x5567e282ac2a in procCharMobileActivity::run(TPulse const&, TBeing*) const code/sys/socket.cc:1094
    #7 0x5567e282ac2a in procCharMobileActivity::run(TPulse const&, TBeing*) const code/sys/socket.cc:1090
    #8 0x5567e28214c4 in operator() code/sys/process.cc:197
    #9 0x5567e2822f1b in TScheduler::runChar(int) code/sys/process.cc:212
    #10 0x5567e282389c in TScheduler::run(int) code/sys/process.cc:237
    #11 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #12 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #13 0x5567e2503191 in main code/main.cc:103
    #14 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 32 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3fbb784 in curse(TBeing*, TBeing*) code/disc/disc_wrath.cc:680
    #3 0x5567e368c456 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2192
    #4 0x5567e368e77b in TBeing::doPray(char const*) code/misc/spell_parser.cc:721
    #5 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #6 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #7 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #8 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #9 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #10 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #11 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #12 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #13 0x5567e2503191 in main code/main.cc:103
    #14 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 32 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e347956b in pissOff(TMonster*, TBeing*) code/misc/range.cc:347
    #3 0x5567e4184e21 in TBaseWeapon::catchSmack(TBeing*, TBeing**, TRoom*, int, int) code/obj/obj_base_weapon.cc:1546
    #4 0x5567e3488a5f in catch_or_smack(TRoom*, TBeing**, TThing*, TBeing*, int, int) code/misc/range.cc:411
    #5 0x5567e3488a5f in throwThing(TThing*, dirTypeT, int, TBeing**, int, int, TBeing*) code/misc/range.cc:734
    #6 0x5567e41eb388 in TBow::shootMeBow(TBeing*, TBeing*, unsigned int, dirTypeT, int) code/obj/obj_bow.cc:352
    #7 0x5567e347f27c in TBeing::doShoot(char const*) code/misc/range.cc:1300
    #8 0x5567e3371184 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1406
    #9 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #10 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #11 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #12 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 21 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb79e4  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x239e4)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e28005ef in runMigrations() code/sys/migrations.cc:23
    #6 0x5567e2551d23 in run_the_game() code/sys/comm.cc:68
    #7 0x5567e2503191 in main code/main.cc:103
    #8 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 21 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb79e4  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x239e4)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e2b89d01 in RoomSave code/misc/create_rooms.cc:2942
    #6 0x5567e2b89d01 in TPerson::doRsave(char const*) code/misc/create_rooms.cc:3812
    #7 0x5567e337208d in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1362
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 20 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7a0f  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23a0f)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e2b13c94 in oremove(TBeing*, int) code/misc/create_objs.cc:498
    #6 0x5567e2b19fb4 in TPerson::doOEdit(char const*) code/misc/create_objs.cc:557
    #7 0x5567e3371399 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1445
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 18 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4075808 in __interceptor_malloc ../../../../src/libsanitizer/asan/asan_malloc_linux.cc:144
    #1 0x7f5dc3cba20b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2620b)
    #2 0x7f5dc3cade86  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x19e86)
    #3 0x7f5dc3cb7bbe  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23bbe)
    #4 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #5 0x5567e26d73cf in getDB code/sys/database.cc:102
    #6 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #7 0x5567e2b13c94 in oremove(TBeing*, int) code/misc/create_objs.cc:498
    #8 0x5567e2b19fb4 in TPerson::doOEdit(char const*) code/misc/create_objs.cc:557
    #9 0x5567e3371399 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1445
    #10 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #11 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #12 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #13 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 18 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7a49  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23a49)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e2b13c94 in oremove(TBeing*, int) code/misc/create_objs.cc:498
    #6 0x5567e2b19fb4 in TPerson::doOEdit(char const*) code/misc/create_objs.cc:557
    #7 0x5567e3371399 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1445
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 14 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7a2c  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23a2c)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e2b13c94 in oremove(TBeing*, int) code/misc/create_objs.cc:498
    #6 0x5567e2b19fb4 in TPerson::doOEdit(char const*) code/misc/create_objs.cc:557
    #7 0x5567e3371399 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1445
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 10 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7a0f  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23a0f)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e2b89d01 in RoomSave code/misc/create_rooms.cc:2942
    #6 0x5567e2b89d01 in TPerson::doRsave(char const*) code/misc/create_rooms.cc:3812
    #7 0x5567e337208d in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1362
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 10 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7a0f  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23a0f)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e28005ef in runMigrations() code/sys/migrations.cc:23
    #6 0x5567e2551d23 in run_the_game() code/sys/comm.cc:68
    #7 0x5567e2503191 in main code/main.cc:103
    #8 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 9 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4075808 in __interceptor_malloc ../../../../src/libsanitizer/asan/asan_malloc_linux.cc:144
    #1 0x7f5dc3cba20b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2620b)
    #2 0x7f5dc3cade86  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x19e86)
    #3 0x7f5dc3cb7bbe  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23bbe)
    #4 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #5 0x5567e26d73cf in getDB code/sys/database.cc:102
    #6 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #7 0x5567e28005ef in runMigrations() code/sys/migrations.cc:23
    #8 0x5567e2551d23 in run_the_game() code/sys/comm.cc:68
    #9 0x5567e2503191 in main code/main.cc:103
    #10 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 9 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7a49  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23a49)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e28005ef in runMigrations() code/sys/migrations.cc:23
    #6 0x5567e2551d23 in run_the_game() code/sys/comm.cc:68
    #7 0x5567e2503191 in main code/main.cc:103
    #8 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 9 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7a49  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23a49)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e2b89d01 in RoomSave code/misc/create_rooms.cc:2942
    #6 0x5567e2b89d01 in TPerson::doRsave(char const*) code/misc/create_rooms.cc:3812
    #7 0x5567e337208d in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1362
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 9 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4075808 in __interceptor_malloc ../../../../src/libsanitizer/asan/asan_malloc_linux.cc:144
    #1 0x7f5dc3cba20b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2620b)
    #2 0x7f5dc3cade86  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x19e86)
    #3 0x7f5dc3cb7bbe  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23bbe)
    #4 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #5 0x5567e26d73cf in getDB code/sys/database.cc:102
    #6 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #7 0x5567e2b89d01 in RoomSave code/misc/create_rooms.cc:2942
    #8 0x5567e2b89d01 in TPerson::doRsave(char const*) code/misc/create_rooms.cc:3812
    #9 0x5567e337208d in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1362
    #10 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #11 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #12 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #13 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 7 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7a2c  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23a2c)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e2b89d01 in RoomSave code/misc/create_rooms.cc:2942
    #6 0x5567e2b89d01 in TPerson::doRsave(char const*) code/misc/create_rooms.cc:3812
    #7 0x5567e337208d in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1362
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Direct leak of 7 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc3ffe3ed in __interceptor_strdup ../../../../src/libsanitizer/asan/asan_interceptors.cc:445
    #1 0x7f5dc3cb7a2c  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x23a2c)
    #2 0x7f5dc3cb491b  (/lib/x86_64-linux-gnu/libmariadb.so.3+0x2091b)
    #3 0x5567e26d73cf in getDB code/sys/database.cc:102
    #4 0x5567e26d905f in TDatabase::TDatabase(dbTypeT, bool) code/sys/database.cc:115
    #5 0x5567e28005ef in runMigrations() code/sys/migrations.cc:23
    #6 0x5567e2551d23 in run_the_game() code/sys/comm.cc:68
    #7 0x5567e2503191 in main code/main.cc:103
    #8 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 24845 byte(s) in 396 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x7f5dc3bd22ce in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_assign(std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&) (/lib/x86_64-linux-gnu/libstdc++.so.6+0x1432ce)

Indirect leak of 1453 byte(s) in 58 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e34a50bf in ItemLoad::raw_read_item() code/misc/rent.cc:552
    #8 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #9 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #10 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #11 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #12 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #13 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #14 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 1003 byte(s) in 118 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e36f60a7 in TObj::checkOwnersList(TPerson const*, bool) code/misc/structs.cc:613
    #3 0x5567e3712840 in TPerson::operator+=(TThing&) code/misc/structs.cc:633
    #4 0x5567e415a179 in TBaseCorpse::getObjFromMeText(TBeing*, TThing*, getTypeT, bool) code/obj/obj_base_corpse.cc:408
    #5 0x5567e395f88b in get(TBeing*, TThing*, TThing*, getTypeT, bool) code/cmd/cmd_get.cc:168
    #6 0x5567e485e672 in task_get(TBeing*, cmdTypeT, char const*, int, TRoom*, TObj*) code/task/task_get.cc:433
    #7 0x5567e414b19c in TBaseContainer::getAllFrom(TBeing*, char const*) code/obj/obj_base_container.cc:190
    #8 0x5567e3966b4d in TBeing::doGet(char const*) code/cmd/cmd_get.cc:517
    #9 0x5567e336d630 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:787
    #10 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #11 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #12 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #13 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 975 byte(s) in 39 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #12 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #13 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #14 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 836 byte(s) in 47 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e34a50bf in ItemLoad::raw_read_item() code/misc/rent.cc:552
    #8 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #9 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #10 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #11 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #12 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #13 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #14 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 760 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708f59 in makeNewObj(itemTypeT) code/sys/db.cc:3872
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #4 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #5 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #6 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #7 0x5567e2bc6a2f in TBeing::critPierce(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:2709
    #8 0x5567e2be6d77 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:734
    #9 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #10 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #11 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #12 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 744 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2708a99 in makeNewObj(itemTypeT) code/sys/db.cc:3904
    #2 0x5567e27480ba in read_object(int, readFileTypeT) code/sys/db.cc:2444
    #3 0x5567e3146b9a in treasureCreate code/misc/mob_loader.cc:39
    #4 0x5567e3146b9a in commodLoader(TMonster*, TObj*) code/misc/mob_loader.cc:106
    #5 0x5567e3147283 in TMonster::createWealth() code/misc/mob_loader.cc:351
    #6 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #7 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #8 0x5567e2bc6a2f in TBeing::critPierce(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:2709
    #9 0x5567e2be6d77 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:734
    #10 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #11 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #12 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #13 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 663 byte(s) in 39 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #12 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #13 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #14 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 509 byte(s) in 56 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e36f60a7 in TObj::checkOwnersList(TPerson const*, bool) code/misc/structs.cc:613
    #3 0x5567e3712840 in TPerson::operator+=(TThing&) code/misc/structs.cc:633
    #4 0x5567e34a0aae in ItemLoad::objToTarg(unsigned char, TBeing*, TObj*, TRoom*) code/misc/rent.cc:975
    #5 0x5567e34bc6d1 in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1048
    #6 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #7 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #8 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #9 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 360 byte(s) in 5 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2731448 in TMonster::readMobFromDB(int, bool, TBeing*) code/sys/db.cc:2227
    #2 0x5567e273c104 in read_mobile(int, readFileTypeT) code/sys/db.cc:1698
    #3 0x5567e2740660 in runResetCmdM(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3021
    #4 0x5567e270abfc in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #5 0x5567e270abfc in zoneData::resetZone(bool, bool) code/sys/db.cc:3625
    #6 0x5567e2778feb in bootDb() code/sys/db.cc:580
    #7 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #8 0x5567e2503191 in main code/main.cc:103
    #9 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 275 byte(s) in 11 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #12 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #13 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #14 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 268 byte(s) in 33 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #4 0x5567e29fbaee in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4016
    #5 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #6 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #7 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #8 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #9 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #10 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #11 0x5567e2503191 in main code/main.cc:103
    #12 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 224 byte(s) in 9 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #14 0x5567e3fc4014 in spontaneousCombust(TBeing*, TBeing*, int, short, int) code/disc/disc_wrath.cc:1028
    #15 0x5567e3fc62e8 in spontaneousCombust(TBeing*, TBeing*) code/disc/disc_wrath.cc:1094
    #16 0x5567e368ae59 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2206
    #17 0x5567e368e77b in TBeing::doPray(char const*) code/misc/spell_parser.cc:721
    #18 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #19 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #20 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #21 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #22 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #23 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #24 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #25 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #26 0x5567e2503191 in main code/main.cc:103
    #27 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 187 byte(s) in 11 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #12 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #13 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #14 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 175 byte(s) in 7 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bab17f in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:2076
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 172 byte(s) in 8 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #14 0x5567e3fc4014 in spontaneousCombust(TBeing*, TBeing*, int, short, int) code/disc/disc_wrath.cc:1028
    #15 0x5567e3fc62e8 in spontaneousCombust(TBeing*, TBeing*) code/disc/disc_wrath.cc:1094
    #16 0x5567e368ae59 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2206
    #17 0x5567e368e77b in TBeing::doPray(char const*) code/misc/spell_parser.cc:721
    #18 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #19 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #20 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #21 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #22 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #23 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #24 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #25 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #26 0x5567e2503191 in main code/main.cc:103
    #27 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 154 byte(s) in 4 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 150 byte(s) in 6 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bac5e4 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1909
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 119 byte(s) in 7 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bab17f in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:2076
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 117 byte(s) in 4 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e3499d24 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e34f85d9 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e34f85d9 in ItemLoadDB::raw_read_item(int, int&) code/misc/rent.cc:841
    #7 0x5567e34fc04b in TMonster::loadItem(int, int) code/misc/rent.cc:1310
    #8 0x5567e357f651 in shopping_buy(char const*, TBeing*, TMonster*, int) code/misc/shop.cc:535
    #9 0x5567e359e62e in shop_keeper(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/shop.cc:2356
    #10 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #11 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #12 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #13 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #14 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #15 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #16 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 102 byte(s) in 6 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bac5e4 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1909
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 100 byte(s) in 4 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #12 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 92 byte(s) in 4 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #8 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #12 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #13 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #14 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 92 byte(s) in 4 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #8 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e38daf81 in charge code/cmd/cmd_charge.cc:266
    #13 0x5567e38daf81 in TBeing::doCharge(char const*, TBeing*) code/cmd/cmd_charge.cc:310
    #14 0x5567e336cbba in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1617
    #15 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #16 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #17 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #18 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 88 byte(s) in 11 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #4 0x5567e29fbaee in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4016
    #5 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #6 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #7 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #8 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #9 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #10 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #11 0x5567e2503191 in main code/main.cc:103
    #12 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 81 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e311a22c in TBeing::postmasterReceiveMail(TMonster*) code/misc/mail.cc:537
    #8 0x5567e311f62a in postmaster(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/mail.cc:307
    #9 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #10 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #11 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #12 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #13 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #14 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #15 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 75 byte(s) in 9 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3e4a30e in backstab(TBeing*, TBeing*) code/disc/disc_murder.cc:364
    #4 0x5567e3e5b975 in TBeing::doBackstab(char const*, TBeing*) code/disc/disc_murder.cc:250
    #5 0x5567e336f3aa in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1577
    #6 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #7 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #8 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #9 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #10 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #11 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #12 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #13 0x5567e2503191 in main code/main.cc:103
    #14 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 75 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2ba7434 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1941
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 73 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e3499d24 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e34f8360 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e34f8360 in ItemLoadDB::raw_read_item(int, int&) code/misc/rent.cc:840
    #7 0x5567e34fc04b in TMonster::loadItem(int, int) code/misc/rent.cc:1310
    #8 0x5567e357f651 in shopping_buy(char const*, TBeing*, TMonster*, int) code/misc/shop.cc:535
    #9 0x5567e359e62e in shop_keeper(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/shop.cc:2356
    #10 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #11 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #12 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #13 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #14 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #15 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #16 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 68 byte(s) in 4 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #12 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 61 byte(s) in 7 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e36f60a7 in TObj::checkOwnersList(TPerson const*, bool) code/misc/structs.cc:613
    #3 0x5567e3712840 in TPerson::operator+=(TThing&) code/misc/structs.cc:633
    #4 0x5567e395f1f7 in get(TBeing*, TThing*, TThing*, getTypeT, bool) code/cmd/cmd_get.cc:195
    #5 0x5567e3963def in TBeing::doGet(char const*) code/cmd/cmd_get.cc:415
    #6 0x5567e336d630 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:787
    #7 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #8 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 57 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e311a22c in TBeing::postmasterReceiveMail(TMonster*) code/misc/mail.cc:537
    #8 0x5567e311f62a in postmaster(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/mail.cc:307
    #9 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #10 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #11 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #12 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #13 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #14 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #15 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 56 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e276012c in runResetCmdE(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:2891
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #14 0x5567e479eea5 in flameWeapon(TBeing*, cmdTypeT, char const*, TObj*, TObj*) code/spec/spec_objs_weapons.cc:1881
    #15 0x5567e4695a89 in TObj::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_objs.cc:103
    #16 0x5567e29fc858 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4332
    #17 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #18 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #19 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 51 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2ba7434 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1941
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 50 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2baa0e0 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1826
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 50 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e474c19e in doHarm(TBeing*, TBeing*, TObj*) code/spec/spec_objs_deikhan_sword.cc:116
    #13 0x5567e474c3db in deikhanSword(TBeing*, cmdTypeT, char const*, TObj*, TObj*) code/spec/spec_objs_deikhan_sword.cc:154
    #14 0x5567e4695a89 in TObj::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_objs.cc:103
    #15 0x5567e29fc858 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4332
    #16 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #17 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #18 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 50 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #12 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 48 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e34a50bf in ItemLoad::raw_read_item() code/misc/rent.cc:552
    #8 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #9 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #10 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #11 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #12 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #13 0x5567e2503191 in main code/main.cc:103
    #14 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 46 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 46 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #8 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #12 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 43 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e323ef85 in TBeing::doHit(sstring const&, TBeing*) code/misc/offense.cc:94
    #16 0x5567e324979a in TBeing::doKill(char const*, TBeing*) code/misc/offense.cc:496
    #17 0x5567e3372218 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1165
    #18 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #19 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #20 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #21 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #22 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #23 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #24 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #25 0x5567e2503191 in main code/main.cc:103
    #26 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 40 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e276012c in runResetCmdE(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:2891
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #14 0x5567e479eea5 in flameWeapon(TBeing*, cmdTypeT, char const*, TObj*, TObj*) code/spec/spec_objs_weapons.cc:1881
    #15 0x5567e4695a89 in TObj::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_objs.cc:103
    #16 0x5567e29fc858 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4332
    #17 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #18 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #19 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 34 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2baa0e0 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1826
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 34 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e421f11c in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e421f11c in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e421f11c in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e421f11c in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e421f11c in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e421f11c in TCommodity::updateDesc() code/obj/obj_commodity.cc:599
    #7 0x5567e42055e7 in TCommodity::setWeight(float) code/obj/obj_commodity.cc:655
    #8 0x5567e420e76a in TCommodity::buyMe(TBeing*, TMonster*, int, int) code/obj/obj_commodity.cc:293
    #9 0x5567e357f85a in shopping_buy(char const*, TBeing*, TMonster*, int) code/misc/shop.cc:578
    #10 0x5567e359e62e in shop_keeper(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/shop.cc:2356
    #11 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #12 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #13 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #14 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #15 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #16 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #17 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #18 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #19 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #20 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #21 0x5567e2503191 in main code/main.cc:103
    #22 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 34 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #12 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 34 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e474c19e in doHarm(TBeing*, TBeing*, TObj*) code/spec/spec_objs_deikhan_sword.cc:116
    #13 0x5567e474c3db in deikhanSword(TBeing*, cmdTypeT, char const*, TObj*, TObj*) code/spec/spec_objs_deikhan_sword.cc:154
    #14 0x5567e4695a89 in TObj::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_objs.cc:103
    #15 0x5567e29fc858 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4332
    #16 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #17 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #18 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 33 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e421f2e4 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e421f2e4 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e421f2e4 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e421f2e4 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e421f2e4 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e421f2e4 in TCommodity::updateDesc() code/obj/obj_commodity.cc:593
    #7 0x5567e42055e7 in TCommodity::setWeight(float) code/obj/obj_commodity.cc:655
    #8 0x5567e420e76a in TCommodity::buyMe(TBeing*, TMonster*, int, int) code/obj/obj_commodity.cc:293
    #9 0x5567e357f85a in shopping_buy(char const*, TBeing*, TMonster*, int) code/misc/shop.cc:578
    #10 0x5567e359e62e in shop_keeper(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/shop.cc:2356
    #11 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #12 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #13 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #14 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #15 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #16 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #17 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #18 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #19 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #20 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #21 0x5567e2503191 in main code/main.cc:103
    #22 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 33 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329aee5 in TMonster::addFeared(TBeing*) code/misc/opinion.cc:388
    #3 0x5567e3254d28 in TBeing::doFlee(char const*) code/misc/offense.cc:1078
    #4 0x5567e45be4a1 in DragonBreath(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/spec/spec_mobs_dragon.cc:250
    #5 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #6 0x5567e3193c63 in TMonster::mobileActivity(int) code/misc/mobact.cc:3664
    #7 0x5567e282ac2a in procCharMobileActivity::run(TPulse const&, TBeing*) const code/sys/socket.cc:1094
    #8 0x5567e282ac2a in procCharMobileActivity::run(TPulse const&, TBeing*) const code/sys/socket.cc:1090
    #9 0x5567e28214c4 in operator() code/sys/process.cc:197
    #10 0x5567e2822f1b in TScheduler::runChar(int) code/sys/process.cc:212
    #11 0x5567e282389c in TScheduler::run(int) code/sys/process.cc:237
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 32 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #3 0x5567e29fbaee in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4016
    #4 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #5 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #6 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #7 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #8 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #9 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #10 0x5567e2503191 in main code/main.cc:103
    #11 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 32 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3293244 in TMonster::addHated(TBeing*) code/misc/opinion.cc:83
    #2 0x5567e3e4a30e in backstab(TBeing*, TBeing*) code/disc/disc_murder.cc:364
    #3 0x5567e3e5b975 in TBeing::doBackstab(char const*, TBeing*) code/disc/disc_murder.cc:250
    #4 0x5567e336f3aa in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1577
    #5 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #6 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #7 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #8 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #9 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #10 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #11 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #12 0x5567e2503191 in main code/main.cc:103
    #13 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 31 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x7f5dc3bd238d in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_mutate(unsigned long, unsigned long, char const*, unsigned long) (/lib/x86_64-linux-gnu/libstdc++.so.6+0x14338d)

Indirect leak of 31 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e3499d24 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e34f8360 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e34f8360 in ItemLoadDB::raw_read_item(int, int&) code/misc/rent.cc:840
    #7 0x5567e34fc04b in TMonster::loadItem(int, int) code/misc/rent.cc:1310
    #8 0x5567e35802f0 in shopping_buy(char const*, TBeing*, TMonster*, int) code/misc/shop.cc:553
    #9 0x5567e359e62e in shop_keeper(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/shop.cc:2356
    #10 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #11 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #12 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #13 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #14 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #15 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #16 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 30 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e421f11c in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e421f11c in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e421f11c in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e421f11c in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e421f11c in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e421f11c in TCommodity::updateDesc() code/obj/obj_commodity.cc:599
    #7 0x5567e34a85b4 in ItemLoad::raw_read_item() code/misc/rent.cc:691
    #8 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #9 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #10 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #11 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #12 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #13 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #14 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 30 byte(s) in 4 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e36f60a7 in TObj::checkOwnersList(TPerson const*, bool) code/misc/structs.cc:613
    #3 0x5567e3712840 in TPerson::operator+=(TThing&) code/misc/structs.cc:633
    #4 0x5567e2cdaee9 in TThing::removeMe(TBeing*, wearSlotT) code/misc/equip.cc:1397
    #5 0x5567e2cdbbd9 in TBeing::remove(TThing*, TBeing*) code/misc/equip.cc:1455
    #6 0x5567e2d0a52f in TBeing::doRemove(sstring const&, TThing*) code/misc/equip.cc:1624
    #7 0x5567e336e011 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1127
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 29 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e421f2e4 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e421f2e4 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e421f2e4 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e421f2e4 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e421f2e4 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e421f2e4 in TCommodity::updateDesc() code/obj/obj_commodity.cc:593
    #7 0x5567e34a85b4 in ItemLoad::raw_read_item() code/misc/rent.cc:691
    #8 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #9 0x5567e34dbce4 in TPerson::loadRent() code/misc/rent.cc:2100
    #10 0x5567e261b5ce in TPerson::genericLoadPC() code/sys/connect.cc:1375
    #11 0x5567e2642be9 in Descriptor::nanny(sstring) code/sys/connect.cc:1281
    #12 0x5567e2662fb7 in processAllInput() code/sys/connect.cc:2848
    #13 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #14 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 27 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #4 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #5 0x5567e474c19e in doHarm(TBeing*, TBeing*, TObj*) code/spec/spec_objs_deikhan_sword.cc:116
    #6 0x5567e474c3db in deikhanSword(TBeing*, cmdTypeT, char const*, TObj*, TObj*) code/spec/spec_objs_deikhan_sword.cc:154
    #7 0x5567e4695a89 in TObj::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_objs.cc:103
    #8 0x5567e29fc858 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4332
    #9 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #10 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #11 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 27 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314419f in TMonster::shamanComponentLoader() code/misc/mob_loader.cc:709
    #8 0x5567e31471aa in TMonster::createWealth() code/misc/mob_loader.cc:329
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e2c8b903 in disease_infection(TBeing*, int, affectedData*) code/misc/disease.cc:566
    #13 0x5567e33c65eb in TBeing::updateAffects() code/misc/periodic.cc:750
    #14 0x5567e28294cf in procCharAffects::run(TPulse const&, TBeing*) const code/sys/socket.cc:1180
    #15 0x5567e28214c4 in operator() code/sys/process.cc:197
    #16 0x5567e2822f1b in TScheduler::runChar(int) code/sys/process.cc:212
    #17 0x5567e282389c in TScheduler::run(int) code/sys/process.cc:237
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 27 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e36f60a7 in TObj::checkOwnersList(TPerson const*, bool) code/misc/structs.cc:613
    #3 0x5567e3712840 in TPerson::operator+=(TThing&) code/misc/structs.cc:633
    #4 0x5567e415a179 in TBaseCorpse::getObjFromMeText(TBeing*, TThing*, getTypeT, bool) code/obj/obj_base_corpse.cc:408
    #5 0x5567e395f88b in get(TBeing*, TThing*, TThing*, getTypeT, bool) code/cmd/cmd_get.cc:168
    #6 0x5567e485e672 in task_get(TBeing*, cmdTypeT, char const*, int, TRoom*, TObj*) code/task/task_get.cc:433
    #7 0x5567e414b19c in TBaseContainer::getAllFrom(TBeing*, char const*) code/obj/obj_base_container.cc:190
    #8 0x5567e396aaf4 in TBeing::doGet(char const*) code/cmd/cmd_get.cc:471
    #9 0x5567e336d630 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:787
    #10 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #11 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #12 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #13 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 26 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e36f60a7 in TObj::checkOwnersList(TPerson const*, bool) code/misc/structs.cc:613
    #3 0x5567e3712840 in TPerson::operator+=(TThing&) code/misc/structs.cc:633
    #4 0x5567e311ad92 in TBeing::postmasterReceiveMail(TMonster*) code/misc/mail.cc:576
    #5 0x5567e311f62a in postmaster(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/mail.cc:307
    #6 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #7 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #8 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #9 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #10 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #11 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #12 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 26 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #14 0x5567e3fc4014 in spontaneousCombust(TBeing*, TBeing*, int, short, int) code/disc/disc_wrath.cc:1028
    #15 0x5567e3fc62e8 in spontaneousCombust(TBeing*, TBeing*) code/disc/disc_wrath.cc:1094
    #16 0x5567e368ae59 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2206
    #17 0x5567e368eb2b in TBeing::doPray(char const*) code/misc/spell_parser.cc:726
    #18 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #19 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #20 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #21 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #22 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #23 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #24 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #25 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #26 0x5567e2503191 in main code/main.cc:103
    #27 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 26 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #14 0x5567e3fc4014 in spontaneousCombust(TBeing*, TBeing*, int, short, int) code/disc/disc_wrath.cc:1028
    #15 0x5567e3fc62e8 in spontaneousCombust(TBeing*, TBeing*) code/disc/disc_wrath.cc:1094
    #16 0x5567e368ae59 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2206
    #17 0x5567e368eb2b in TBeing::doPray(char const*) code/misc/spell_parser.cc:726
    #18 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #19 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #20 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #21 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #22 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #23 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #24 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #25 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #26 0x5567e2503191 in main code/main.cc:103
    #27 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 25 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2baa0e0 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1826
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 25 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e38daf81 in charge code/cmd/cmd_charge.cc:266
    #13 0x5567e38daf81 in TBeing::doCharge(char const*, TBeing*) code/cmd/cmd_charge.cc:310
    #14 0x5567e336cbba in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1617
    #15 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #16 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #17 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #18 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 25 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e3c22769 in TBeing::stompHit(TBeing*) code/cmd/cmd_stomp.cc:170
    #13 0x5567e3c23d82 in TBeing::stomp(TBeing*) code/cmd/cmd_stomp.cc:196
    #14 0x5567e3c23f5e in TBeing::doStomp(char const*, TBeing*) code/cmd/cmd_stomp.cc:222
    #15 0x5567e336c332 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1258
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 25 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #12 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #13 0x5567e323fec1 in TBeing::doHit(sstring const&, TBeing*) code/misc/offense.cc:167
    #14 0x5567e324979a in TBeing::doKill(char const*, TBeing*) code/misc/offense.cc:496
    #15 0x5567e3372218 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1165
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 25 byte(s) in 5 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3cf02e2 in blindness(TBeing*, TBeing*) code/disc/disc_afflictions.cc:649
    #4 0x5567e368ad6b in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2261
    #5 0x5567e368e77b in TBeing::doPray(char const*) code/misc/spell_parser.cc:721
    #6 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #7 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #8 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 25 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bc6a2f in TBeing::critPierce(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:2709
    #12 0x5567e2be6d77 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:734
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 25 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e3e46b2c in TBeing::backstabHit(TBeing*, TThing*, int) code/disc/disc_murder.cc:179
    #13 0x5567e3e4a2ab in backstab(TBeing*, TBeing*) code/disc/disc_murder.cc:351
    #14 0x5567e3e5b975 in TBeing::doBackstab(char const*, TBeing*) code/disc/disc_murder.cc:250
    #15 0x5567e336f3aa in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1577
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 25 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e39ac473 in TBeing::kneestrikeHit(TBeing*) code/cmd/cmd_kneestrike.cc:259
    #13 0x5567e39b1012 in TBeing::kneestrike(TBeing*) code/cmd/cmd_kneestrike.cc:420
    #14 0x5567e39b13d8 in TBeing::doKneestrike(char const*, TBeing*) code/cmd/cmd_kneestrike.cc:448
    #15 0x5567e336cf52 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1268
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 25 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e38c84e2 in TBeing::bodyslamHit(TBeing*) code/cmd/cmd_bodyslam.cc:208
    #13 0x5567e38cbfad in TBeing::bodyslam(TBeing*) code/cmd/cmd_bodyslam.cc:248
    #14 0x5567e38cc823 in TBeing::doBodyslam(char const*, TBeing*) code/cmd/cmd_bodyslam.cc:296
    #15 0x5567e3370b15 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1252
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 25 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e390c5bb in TBeing::deathstrokeSuccess(TBeing*) code/cmd/cmd_deathstroke.cc:180
    #13 0x5567e3d7ce7b in TBeing::doAdvancedBerserk(TBeing*) code/disc/disc_brawling.cc:237
    #14 0x5567e2a01f14 in perform_violence(int) code/misc/combat.cc:5367
    #15 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 24 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3712491 in __gnu_cxx::new_allocator<std::_List_node<TThing*> >::allocate(unsigned long, void const*) /usr/include/c++/9/ext/new_allocator.h:114
    #2 0x5567e3712491 in std::allocator_traits<std::allocator<std::_List_node<TThing*> > >::allocate(std::allocator<std::_List_node<TThing*> >&, unsigned long) /usr/include/c++/9/bits/alloc_traits.h:443
    #3 0x5567e3712491 in std::__cxx11::_List_base<TThing*, std::allocator<TThing*> >::_M_get_node() /usr/include/c++/9/bits/stl_list.h:438
    #4 0x5567e3712491 in std::_List_node<TThing*>* std::__cxx11::list<TThing*, std::allocator<TThing*> >::_M_create_node<TThing*>(TThing*&&) /usr/include/c++/9/bits/stl_list.h:630
    #5 0x5567e3712491 in void std::__cxx11::list<TThing*, std::allocator<TThing*> >::_M_insert<TThing*>(std::_List_iterator<TThing*>, TThing*&&) /usr/include/c++/9/bits/stl_list.h:1907
    #6 0x5567e3712491 in std::__cxx11::list<TThing*, std::allocator<TThing*> >::push_front(TThing*&&) /usr/include/c++/9/bits/stl_list.h:1163
    #7 0x5567e3712491 in TObj::operator+=(TThing&) code/misc/structs.cc:553
    #8 0x5567e42b01e0 in TExpandableContainer::operator+=(TThing&) code/obj/obj_expandable_container.cc:26
    #9 0x5567e3146c7b in treasureCreate code/misc/mob_loader.cc:45
    #10 0x5567e3146c7b in commodLoader(TMonster*, TObj*) code/misc/mob_loader.cc:106
    #11 0x5567e3147283 in TMonster::createWealth() code/misc/mob_loader.cc:351
    #12 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #13 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #14 0x5567e2bc6a2f in TBeing::critPierce(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:2709
    #15 0x5567e2be6d77 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:734
    #16 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #17 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #18 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #19 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 24 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e421a4f4 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e421a4f4 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e421a4f4 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e421a4f4 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e421a4f4 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e421a4f4 in TCommodity::updateDesc() code/obj/obj_commodity.cc:630
    #7 0x5567e420569a in TCommodity::setMaterial(unsigned short) code/obj/obj_commodity.cc:662
    #8 0x5567e3146c2b in treasureCreate code/misc/mob_loader.cc:42
    #9 0x5567e3146c2b in commodLoader(TMonster*, TObj*) code/misc/mob_loader.cc:106
    #10 0x5567e3147283 in TMonster::createWealth() code/misc/mob_loader.cc:351
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2bc6a2f in TBeing::critPierce(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:2709
    #14 0x5567e2be6d77 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:734
    #15 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #16 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #17 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #18 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 23 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #8 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #12 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 23 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #8 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e39ac473 in TBeing::kneestrikeHit(TBeing*) code/cmd/cmd_kneestrike.cc:259
    #13 0x5567e39b1012 in TBeing::kneestrike(TBeing*) code/cmd/cmd_kneestrike.cc:420
    #14 0x5567e39b13d8 in TBeing::doKneestrike(char const*, TBeing*) code/cmd/cmd_kneestrike.cc:448
    #15 0x5567e336cf52 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1268
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 23 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #8 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bac5e4 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1909
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 23 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #8 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e474c19e in doHarm(TBeing*, TBeing*, TObj*) code/spec/spec_objs_deikhan_sword.cc:116
    #13 0x5567e474c3db in deikhanSword(TBeing*, cmdTypeT, char const*, TObj*, TObj*) code/spec/spec_objs_deikhan_sword.cc:154
    #14 0x5567e4695a89 in TObj::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_objs.cc:103
    #15 0x5567e29fc858 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4332
    #16 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #17 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #18 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 23 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #8 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #12 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #13 0x5567e323fec1 in TBeing::doHit(sstring const&, TBeing*) code/misc/offense.cc:167
    #14 0x5567e324979a in TBeing::doKill(char const*, TBeing*) code/misc/offense.cc:496
    #15 0x5567e3372218 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1165
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 23 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #8 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #12 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #13 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #14 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 23 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #8 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e3e70922 in kwaveDamage(TBeing*, TBeing*) code/disc/disc_psionics.cc:789
    #13 0x5567e3e890bc in TBeing::doKwave(char const*) code/disc/disc_psionics.cc:824
    #14 0x5567e336b0fe in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1800
    #15 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #16 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #17 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #18 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 23 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e314057f in TMonster::mageComponentLoader() code/misc/mob_loader.cc:436
    #8 0x5567e31471c5 in TMonster::createWealth() code/misc/mob_loader.cc:331
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2ba7434 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1941
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 22 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e3499d24 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e3499d24 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e34f85d9 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e34f85d9 in ItemLoadDB::raw_read_item(int, int&) code/misc/rent.cc:841
    #7 0x5567e34fc04b in TMonster::loadItem(int, int) code/misc/rent.cc:1310
    #8 0x5567e35802f0 in shopping_buy(char const*, TBeing*, TMonster*, int) code/misc/shop.cc:553
    #9 0x5567e359e62e in shop_keeper(TBeing*, cmdTypeT, char const*, TMonster*, TObj*) code/misc/shop.cc:2356
    #10 0x5567e4432907 in TMonster::checkSpec(TBeing*, cmdTypeT, char const*, TThing*) code/spec/spec_mobs.cc:106
    #11 0x5567e3362899 in TBeing::triggerSpecial(TThing*, cmdTypeT, char const*) code/misc/parse.cc:2438
    #12 0x5567e33667e1 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:359
    #13 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #14 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #15 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #16 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 22 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #14 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 21 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #4 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #5 0x5567e29fcdfe in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4434
    #6 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #7 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #8 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #9 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #10 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #11 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #12 0x5567e2503191 in main code/main.cc:103
    #13 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 21 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #14 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #15 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #16 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #17 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #18 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 19 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #14 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #15 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #16 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #17 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #18 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 19 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e421fcdc in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e421fcdc in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e421fcdc in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e421fcdc in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e421fcdc in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e421fcdc in TCommodity::updateDesc() code/obj/obj_commodity.cc:636
    #7 0x5567e420569a in TCommodity::setMaterial(unsigned short) code/obj/obj_commodity.cc:662
    #8 0x5567e3146c2b in treasureCreate code/misc/mob_loader.cc:42
    #9 0x5567e3146c2b in commodLoader(TMonster*, TObj*) code/misc/mob_loader.cc:106
    #10 0x5567e3147283 in TMonster::createWealth() code/misc/mob_loader.cc:351
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2bc6a2f in TBeing::critPierce(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:2709
    #14 0x5567e2be6d77 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:734
    #15 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #16 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #17 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #18 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 19 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e314419f in TMonster::shamanComponentLoader() code/misc/mob_loader.cc:709
    #8 0x5567e31471aa in TMonster::createWealth() code/misc/mob_loader.cc:329
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e2c8b903 in disease_infection(TBeing*, int, affectedData*) code/misc/disease.cc:566
    #13 0x5567e33c65eb in TBeing::updateAffects() code/misc/periodic.cc:750
    #14 0x5567e28294cf in procCharAffects::run(TPulse const&, TBeing*) const code/sys/socket.cc:1180
    #15 0x5567e28214c4 in operator() code/sys/process.cc:197
    #16 0x5567e2822f1b in TScheduler::runChar(int) code/sys/process.cc:212
    #17 0x5567e282389c in TScheduler::run(int) code/sys/process.cc:237
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 19 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #14 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #15 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #16 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #17 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #18 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 18 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e27484db in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e27484db in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e27484db in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e27484db in read_object(int, readFileTypeT) code/sys/db.cc:2453
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e2bdff55 in TBeing::critBlunt(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1436
    #14 0x5567e2be7518 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:742
    #15 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #16 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #17 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #18 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 17 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e38daf81 in charge code/cmd/cmd_charge.cc:266
    #13 0x5567e38daf81 in TBeing::doCharge(char const*, TBeing*) code/cmd/cmd_charge.cc:310
    #14 0x5567e336cbba in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1617
    #15 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #16 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #17 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #18 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #19 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #20 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #21 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #22 0x5567e2503191 in main code/main.cc:103
    #23 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 17 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e3e46b2c in TBeing::backstabHit(TBeing*, TThing*, int) code/disc/disc_murder.cc:179
    #13 0x5567e3e4a2ab in backstab(TBeing*, TBeing*) code/disc/disc_murder.cc:351
    #14 0x5567e3e5b975 in TBeing::doBackstab(char const*, TBeing*) code/disc/disc_murder.cc:250
    #15 0x5567e336f3aa in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1577
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 17 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #12 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #13 0x5567e323fec1 in TBeing::doHit(sstring const&, TBeing*) code/misc/offense.cc:167
    #14 0x5567e324979a in TBeing::doKill(char const*, TBeing*) code/misc/offense.cc:496
    #15 0x5567e3372218 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1165
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 17 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e38c84e2 in TBeing::bodyslamHit(TBeing*) code/cmd/cmd_bodyslam.cc:208
    #13 0x5567e38cbfad in TBeing::bodyslam(TBeing*) code/cmd/cmd_bodyslam.cc:248
    #14 0x5567e38cc823 in TBeing::doBodyslam(char const*, TBeing*) code/cmd/cmd_bodyslam.cc:296
    #15 0x5567e3370b15 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1252
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 17 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e390c5bb in TBeing::deathstrokeSuccess(TBeing*) code/cmd/cmd_deathstroke.cc:180
    #13 0x5567e3d7ce7b in TBeing::doAdvancedBerserk(TBeing*) code/disc/disc_brawling.cc:237
    #14 0x5567e2a01f14 in perform_violence(int) code/misc/combat.cc:5367
    #15 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #16 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #17 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #18 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #19 0x5567e2503191 in main code/main.cc:103
    #20 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 17 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e34a50bf in ItemLoad::raw_read_item() code/misc/rent.cc:552
    #8 0x5567e34bc31b in ItemLoad::objsFromStore(TObj*, int*, TBeing*, TRoom*, bool) code/misc/rent.cc:1038
    #9 0x5567e34c0eb9 in TRoom::loadItems() code/misc/rent.cc:1422
    #10 0x5567e27693b7 in bootWorld code/sys/db.cc:807
    #11 0x5567e2774ca8 in bootDb() code/sys/db.cc:483
    #12 0x5567e2551e30 in run_the_game() code/sys/comm.cc:78
    #13 0x5567e2503191 in main code/main.cc:103
    #14 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 17 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2bc6a2f in TBeing::critPierce(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:2709
    #12 0x5567e2be6d77 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:734
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 17 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e3c22769 in TBeing::stompHit(TBeing*) code/cmd/cmd_stomp.cc:170
    #13 0x5567e3c23d82 in TBeing::stomp(TBeing*) code/cmd/cmd_stomp.cc:196
    #14 0x5567e3c23f5e in TBeing::doStomp(char const*, TBeing*) code/cmd/cmd_stomp.cc:222
    #15 0x5567e336c332 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1258
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 17 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e275cb26 in read_object_buy_build(TBeing*, int, readFileTypeT) code/sys/db.cc:2077
    #8 0x5567e275db78 in runResetCmdG(zoneData&, resetCom&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:3398
    #9 0x5567e26dbcbf in resetCom::execute(zoneData&, unsigned int, bool&, TMonster*&, bool&, TObj*&, bool&) code/sys/db.cc:4159
    #10 0x5567e3147849 in TMonster::createWealth() code/misc/mob_loader.cc:306
    #11 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #12 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #13 0x5567e29fd040 in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4458
    #14 0x5567e29ff897 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2553
    #15 0x5567e323ef85 in TBeing::doHit(sstring const&, TBeing*) code/misc/offense.cc:94
    #16 0x5567e324979a in TBeing::doKill(char const*, TBeing*) code/misc/offense.cc:496
    #17 0x5567e3372218 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1165
    #18 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #19 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #20 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #21 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #22 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #23 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #24 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #25 0x5567e2503191 in main code/main.cc:103
    #26 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 17 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2c1545b in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:119
    #12 0x5567e39ac473 in TBeing::kneestrikeHit(TBeing*) code/cmd/cmd_kneestrike.cc:259
    #13 0x5567e39b1012 in TBeing::kneestrike(TBeing*) code/cmd/cmd_kneestrike.cc:420
    #14 0x5567e39b13d8 in TBeing::doKneestrike(char const*, TBeing*) code/cmd/cmd_kneestrike.cc:448
    #15 0x5567e336cf52 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1268
    #16 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #17 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #18 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #19 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #20 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #21 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #22 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #23 0x5567e2503191 in main code/main.cc:103
    #24 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 17 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077587 in operator new(unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:104
    #1 0x5567e2546960 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*, std::forward_iterator_tag) /usr/include/c++/9/bits/basic_string.tcc:219
    #2 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct_aux<char const*>(char const*, char const*, std::__false_type) /usr/include/c++/9/bits/basic_string.h:251
    #3 0x5567e2748242 in void std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_construct<char const*>(char const*, char const*) /usr/include/c++/9/bits/basic_string.h:270
    #4 0x5567e2748242 in std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string<std::allocator<char> >(char const*, std::allocator<char> const&) /usr/include/c++/9/bits/basic_string.h:531
    #5 0x5567e2748242 in sstring::sstring(char const*) code/sys/sstring.h:11
    #6 0x5567e2748242 in read_object(int, readFileTypeT) code/sys/db.cc:2452
    #7 0x5567e313d3a2 in TMonster::genericMobLoader(TOpenContainer**) code/misc/mob_loader.cc:1030
    #8 0x5567e3147220 in TMonster::createWealth() code/misc/mob_loader.cc:349
    #9 0x5567e2bf457a in TBeing::damageEpilog(TBeing*, spellNumT) code/misc/damage.cc:511
    #10 0x5567e2c12215 in TBeing::applyDamage(TBeing*, int, spellNumT) code/misc/damage.cc:403
    #11 0x5567e2baa0e0 in TBeing::critSlash(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:1826
    #12 0x5567e2be76e8 in TBeing::critSuccessChance(TBeing*, TThing*, wearSlotT*, spellNumT, int*, int) code/misc/crit_combat.cc:738
    #13 0x5567e29fb3ed in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4226
    #14 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #15 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #16 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #17 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #18 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #19 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #20 0x5567e2503191 in main code/main.cc:103
    #21 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 15 byte(s) in 3 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3cf02e2 in blindness(TBeing*, TBeing*) code/disc/disc_afflictions.cc:649
    #4 0x5567e368ad6b in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2261
    #5 0x5567e368eb2b in TBeing::doPray(char const*) code/misc/spell_parser.cc:726
    #6 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #7 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #8 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 14 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #4 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #5 0x5567e29fcdfe in TBeing::oneHit(TBeing*, primaryTypeT, TThing*, int, float*) code/misc/combat.cc:4434
    #6 0x5567e29ffce9 in TBeing::hit(TBeing*, int) code/misc/combat.cc:2584
    #7 0x5567e2a01da5 in perform_violence(int) code/misc/combat.cc:5384
    #8 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #9 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #10 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #11 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #12 0x5567e2503191 in main code/main.cc:103
    #13 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 10 byte(s) in 2 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3d098bf in witherLimb(TBeing*, TBeing*) code/disc/disc_afflictions.cc:1863
    #4 0x5567e368ae00 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2242
    #5 0x5567e368e77b in TBeing::doPray(char const*) code/misc/spell_parser.cc:721
    #6 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #7 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #8 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 9 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e347956b in pissOff(TMonster*, TBeing*) code/misc/range.cc:347
    #4 0x5567e4184e21 in TBaseWeapon::catchSmack(TBeing*, TBeing**, TRoom*, int, int) code/obj/obj_base_weapon.cc:1546
    #5 0x5567e3488a5f in catch_or_smack(TRoom*, TBeing**, TThing*, TBeing*, int, int) code/misc/range.cc:411
    #6 0x5567e3488a5f in throwThing(TThing*, dirTypeT, int, TBeing**, int, int, TBeing*) code/misc/range.cc:734
    #7 0x5567e41eb388 in TBow::shootMeBow(TBeing*, TBeing*, unsigned int, dirTypeT, int) code/obj/obj_bow.cc:352
    #8 0x5567e347f27c in TBeing::doShoot(char const*) code/misc/range.cc:1300
    #9 0x5567e3371184 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1406
    #10 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #11 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #12 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #13 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 9 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #4 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #5 0x5567e4189748 in TGenWeapon::smiteWithMe(TBeing*, TBeing*) code/obj/obj_base_weapon.cc:997
    #6 0x5567e3da4ba4 in smite(TBeing*, TBeing*) code/disc/disc_deikhan.cc:306
    #7 0x5567e3da57f0 in TBeing::doSmite(char const*, TBeing*) code/disc/disc_deikhan.cc:271
    #8 0x5567e336cc1c in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1630
    #9 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #10 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #11 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #12 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #13 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #14 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #15 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #16 0x5567e2503191 in main code/main.cc:103
    #17 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 9 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e36f60a7 in TObj::checkOwnersList(TPerson const*, bool) code/misc/structs.cc:613
    #3 0x5567e36f58e2 in TObj::checkOwnersList(TPerson const*, bool) code/misc/structs.cc:621
    #4 0x5567e3712840 in TPerson::operator+=(TThing&) code/misc/structs.cc:633
    #5 0x5567e415a179 in TBaseCorpse::getObjFromMeText(TBeing*, TThing*, getTypeT, bool) code/obj/obj_base_corpse.cc:408
    #6 0x5567e395f88b in get(TBeing*, TThing*, TThing*, getTypeT, bool) code/cmd/cmd_get.cc:168
    #7 0x5567e485e672 in task_get(TBeing*, cmdTypeT, char const*, int, TRoom*, TObj*) code/task/task_get.cc:433
    #8 0x5567e414b19c in TBaseContainer::getAllFrom(TBeing*, char const*) code/obj/obj_base_container.cc:190
    #9 0x5567e3966b4d in TBeing::doGet(char const*) code/cmd/cmd_get.cc:517
    #10 0x5567e336d630 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:787
    #11 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #12 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #13 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #14 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #15 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #16 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #17 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #18 0x5567e2503191 in main code/main.cc:103
    #19 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 8 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3e56030 in TTool::garotteMe(TBeing*, TBeing*) code/disc/disc_murder.cc:1091
    #4 0x5567e3e576fe in garrotte(TBeing*, TBeing*) code/disc/disc_murder.cc:1125
    #5 0x5567e3e61c20 in TBeing::doGarrotte(char const*, TBeing*) code/disc/disc_murder.cc:1004
    #6 0x5567e336cd5a in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1608
    #7 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #8 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 7 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3fbb784 in curse(TBeing*, TBeing*) code/disc/disc_wrath.cc:680
    #4 0x5567e368c456 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2192
    #5 0x5567e368e77b in TBeing::doPray(char const*) code/misc/spell_parser.cc:721
    #6 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #7 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #8 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #9 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #10 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #11 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #12 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #13 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #14 0x5567e2503191 in main code/main.cc:103
    #15 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 7 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #4 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #5 0x5567e3c22769 in TBeing::stompHit(TBeing*) code/cmd/cmd_stomp.cc:170
    #6 0x5567e3d7cd11 in TBeing::doAdvancedBerserk(TBeing*) code/disc/disc_brawling.cc:235
    #7 0x5567e2a01f14 in perform_violence(int) code/misc/combat.cc:5367
    #8 0x5567e281936d in procPerformViolence::run(TPulse const&) const code/sys/process.cc:64
    #9 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #10 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #11 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #12 0x5567e2503191 in main code/main.cc:103
    #13 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 5 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e36f60a7 in TObj::checkOwnersList(TPerson const*, bool) code/misc/structs.cc:613
    #3 0x5567e3712840 in TPerson::operator+=(TThing&) code/misc/structs.cc:633
    #4 0x5567e302a20b in TThing::getObjFromMeText(TBeing*, TThing*, getTypeT, bool) code/misc/inventory.cc:1855
    #5 0x5567e395f88b in get(TBeing*, TThing*, TThing*, getTypeT, bool) code/cmd/cmd_get.cc:168
    #6 0x5567e485e672 in task_get(TBeing*, cmdTypeT, char const*, int, TRoom*, TObj*) code/task/task_get.cc:433
    #7 0x5567e414b19c in TBaseContainer::getAllFrom(TBeing*, char const*) code/obj/obj_base_container.cc:190
    #8 0x5567e3966b4d in TBeing::doGet(char const*) code/cmd/cmd_get.cc:517
    #9 0x5567e336d630 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:787
    #10 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #11 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #12 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #13 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #14 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #15 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #16 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #17 0x5567e2503191 in main code/main.cc:103
    #18 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)

Indirect leak of 5 byte(s) in 1 object(s) allocated from:
    #0 0x7f5dc4077787 in operator new[](unsigned long) ../../../../src/libsanitizer/asan/asan_new_delete.cc:107
    #1 0x5567e3356399 in mud_str_dup(sstring const&) code/misc/parse.cc:3525
    #2 0x5567e329325f in TMonster::addHated(TBeing*) code/misc/opinion.cc:84
    #3 0x5567e3292f0b in TMonster::developHatred(TBeing*) code/misc/opinion.cc:563
    #4 0x5567e2c156af in TBeing::reconcileDamage(TBeing*, int, spellNumT) code/misc/damage.cc:102
    #5 0x5567e368a443 in TBeing::doDiscipline(spellNumT, sstring const&) code/misc/spell_parser.cc:2537
    #6 0x5567e368e77b in TBeing::doPray(char const*) code/misc/spell_parser.cc:721
    #7 0x5567e336f0f5 in TBeing::doCommand(cmdTypeT, sstring const&, TThing*, bool) code/misc/parse.cc:1194
    #8 0x5567e33743a5 in TBeing::parseCommand(sstring const&, bool, bool) code/misc/parse.cc:2096
    #9 0x5567e2662b58 in processAllInput() code/sys/connect.cc:2804
    #10 0x5567e2849f04 in TMainSocket::handleTimeAndSockets() code/sys/socket.cc:478
    #11 0x5567e284a423 in procHandleTimeAndSockets::run(TPulse const&) const code/sys/socket.cc:1535
    #12 0x5567e282351d in TScheduler::run(int) code/sys/process.cc:227
    #13 0x5567e28553c4 in TMainSocket::gameLoop() code/sys/socket.cc:1711
    #14 0x5567e255212f in run_the_game() code/sys/comm.cc:85
    #15 0x5567e2503191 in main code/main.cc:103
    #16 0x7f5dc3757082 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x24082)
```