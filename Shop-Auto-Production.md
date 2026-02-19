# Shop Auto-Production

Shops can be configured to automatically manufacture items from nothing, keeping them perpetually in stock. The game calls these "producing" items. As long as the shopkeeper has gold to cover production costs, items on the producing list will replenish over time whenever stock runs low.

## Viewing a Shop's Producing List

```
low shop info <shop_nr>
```

This displays full shop details. The "Producing Infinitely" section lists every object vnum and short description the shop auto-produces. You can also see a summary in:

```
low shop list [zone]
```

The "Producing" column shows the vnums (or an item count if there are too many to fit).

## Adding and Removing Produced Items

```
low shop addprod <shop_nr> <obj_vnum>
low shop rmprod <shop_nr> <obj_vnum>
```

These take effect after a `boot zone` or server reboot - the producing list is loaded into memory at boot time and isn't refreshed live from the database.

## How Restocking Actually Works

Production doesn't happen instantly or on a fixed timer. It's probabilistic:

1. Roughly every 2 minutes, each shopkeeper mob gets a chance to produce.
2. Only about 1 in 11 of those chances actually triggers production.
3. **Net result: a shop restocks roughly every 20-25 minutes on average**, but with natural variance.

When production does fire, the shop tries to produce **one copy of every item** on its producing list that is currently below the stock cap (default 10). So a single production cycle can create many different items at once, but only one of each.

## The Money Constraint

Production isn't free. The shopkeeper pays the item's base value out of its own gold for each item produced. If the keeper is broke, it simply stops producing until it earns money from player purchases.

This creates a natural economic loop: players buy items, the keeper earns gold, the keeper spends that gold to produce more stock.

## Stock Caps

Each item is capped at a maximum inventory count (default 10). Once the shop has 10 of a given item in stock, it won't produce more of that item until some are sold.

This cap is controlled via the `setrates` command, which you use by whispering to the shopkeeper in-game. Immortals always have access to this command on any shop, whether player-owned or not.

### Viewing current settings

To see the shop-wide default max and profit margins:

```
whisper <keeper> info
```

To see all per-item, per-keyword, and per-player overrides:

```
whisper <keeper> setrates
```

### Setting the shop-wide default

```
whisper <keeper> setrates <profit_buy> <profit_sell> <max_num>
```

For example, `whisper shopkeeper setrates 1.1 0.9 20` sets the shop to mark up purchases by 10%, mark down sell-backs by 10%, and stock up to 20 of each item.

Note: you must provide all three values every time. If you only want to change the stock cap, check the current profit values with `whisper <keeper> info` first and repeat them.

### Per-item overrides

Give the keeper an item, then reference it by keyword:

```
whisper <keeper> setrates <profit_buy> <profit_sell> <max_num> <item keyword>
```

This lets you set a different stock cap (and pricing) for specific items. For example, you might allow a shop to stock 50 arrows but only 5 bows.

### Other override types

By keyword pattern (matches item short descriptions):

```
whisper <keeper> setrates <profit_buy> <profit_sell> <max_num> match <keyword>
```

Per player:

```
whisper <keeper> setrates <profit_buy> <profit_sell> <max_num> player <name>
```

### Clearing overrides

```
whisper <keeper> setrates clear all
whisper <keeper> setrates clear <item keyword>
whisper <keeper> setrates clear match <keyword>
whisper <keeper> setrates clear player <name>
```

## What "Producing" Does Beyond Restocking

Adding an item to a shop's producing list has two side effects:

- **The shop will always buy that item back** from players, even if the item's type isn't in the shop's accepted types list. A weapon shop that produces a specific piece of armor will buy that armor back.
- **No inventory cap on sell-backs** - normally shops refuse to buy more of an item they already have too many of. Produced items are exempt from this limit.

## Practical Tips

- **Find a shop number**: `low shop list` shows all shops, or `low shop list <zone>` to filter by zone. The shop number is NOT the same as the keeper's mob vnum.
- **Verify the object exists first**: `addprod` will reject invalid vnums, but it's good practice to `load obj <vnum>` and inspect the item before adding it to a shop.
- **Remember to reboot**: Changes to the producing list are database-only until the shop data is reloaded. Use `boot zone` for the relevant zone or wait for a server restart.
- **Check keeper finances**: If a shop seems to not be restocking, the keeper may be out of money. Players buying items is what funds future production.
