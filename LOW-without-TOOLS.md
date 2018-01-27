Since the lowtools seem to be very simple-minded wrappers around a few sql queries, here are some sql statements that should replace them.

**NOTE**: These statements are MySQL-specific and will not work on other databases.

## Picking a WHERE clause

Before running any of these queries, you must replace the string `XXX` with your where clause. Here are some useful where clauses. We use `vnum in (select...)` so that the where clause works generically against any of the appropriate tables.

* `(vnum < 10000 and vnum > 9989)` -- by allocated range, say 9900 to 9999
* `vnum in (select vnum from immortal.obj where action_flag & (4 | 16))` -- by has been edited
* `vnum in (select vnum from immortal.obj where owner = 'aion')` -- by your immortal name
* `vnum in (select vnum from immortal.obj where action_flag & (4 | 16) and owner = 'aion')`

## Moving objects from immortal to sneezy

This query is careful to strip ACT_PROTOTYPE and ACT_STRUNG from action_flag.

```
BEGIN;

INSERT INTO sneezy.obj
     ( vnum, name, short_desc, long_desc, action_desc, type, action_flag,               wear_flag, val0, val1, val2, val3, weight, price, can_be_seen, spec_proc, max_exist, max_struct, cur_struct, decay, volume, material )
SELECT vnum, name, short_desc, long_desc, action_desc, type, action_flag & (~(4 | 16)), wear_flag, val0, val1, val2, val3, weight, price, can_be_seen, spec_proc, max_exist, max_struct, cur_struct, decay, volume, material
FROM immortal.obj i WHERE
  XXX
ON DUPLICATE KEY UPDATE vnum = i.vnum, name = i.name, short_desc = i.short_desc, long_desc = i.long_desc, action_desc = i.action_desc, type = i.type, action_flag = i.action_flag & (~(4 | 16)), wear_flag = i.wear_flag, val0 = i.val0, val1 = i.val1, val2 = i.val2, val3 = i.val3, weight = i.weight, price = i.price, can_be_seen = i.can_be_seen, spec_proc = i.spec_proc, max_exist = i.max_exist, max_struct = i.max_struct, cur_struct = i.cur_struct, decay = i.decay, volume = i.volume, material = i.material;

-- objaffect and objextra have no indexes, so we can't use ON DUPLICATE KEY
-- instead just delete and re-insert
-- we can fix this by adding proper indexes to these extra tables

DELETE FROM sneezy.objaffect WHERE
  XXX;

INSERT INTO sneezy.objaffect
     ( vnum, type, mod1, mod2 )
SELECT vnum, type, mod1, mod2
FROM immortal.objaffect i WHERE
  XXX;

DELETE FROM sneezy.objextra WHERE
  XXX;

INSERT INTO sneezy.objextra
     ( vnum, name, description )
SELECT vnum, name, description
FROM immortal.objextra i
WHERE
  XXX;

-- clear action_flag now that the objects have been migrated
UPDATE immortal.obj SET action_flag = action_flag & (!(4 | 16)) WHERE
  XXX;

COMMIT;
```
