Welcome to the Strange Library wiki! All of the features provided by Strange Library are accessed through the `StrangeLib` global. Check the sidebar for a list of pages documenting individual features.

The rest of this page is dedicated to documenting singleton functions that are provided within the global namespace.

* `StrangeLib.safe_compare(x, op, y) -> boolean`
  * Use to safely compare numbers that may be [Talisman](https://github.com/MathIsFun0/Talisman) bignums.
  * `op` should be one of `==`, `~=`, `<`, `<=`, `>`, or `>=`.
* `StrangeLib.bulk_add(dest, src)`
  * Adds many items into a table at once, as if a variant of `SMODS.merge_defaults` for arrays.
  * Equivalent to repeatedly calling `table.insert` with each element of `src`.
  * `src` should be an array of elements to add.
* `StrangeLib.make_boosters(base_key, normal_poses, jumbo_poses, mega_poses, common_values, pack_size)`
  * Bulk create booster packs.
  * `base_key` is the key to use for the booster packs, excluding `normal`/`jumbo`/`mega` and any numerical identifier.
  * `normal_poses`, `jumbo_poses`, and `mega_poses` are arrays of positions for booster pack sprites. These arrays also control how many boosters of each type are created.
  * `common_values` is a table containing fields that will be assigned to all of the created booster packs. This is where most of the data that defines the packs should go.
  * `pack_size` determines the number of cards in a normal size pack. Jumbo packs will always have 2 more, and mega packs will allow the player to select two cards.
* `StrangeLib.load_compat()`
  * Loads and runs all lua files in the `/compat` subdirectory whose name (without extension) matches the mod ID of a loaded mod, or whose ID is provided by a loaded mod. Note that the typical order of operations for mod loading still applies. (ex. You cannot reference objects defined by a mod loaded after yours)
* `StrangeLib.as_set(list) -> table<T, true>`
  * Convert a list (mapping of `integer` keys to items) into a set (mapping of items to `true`).
* `StrangeLib.as_list(set) -> T[]`
  * Convert a set into a list.
* `StrangeLib.ltr(a, b) -> boolean`
  * Comparison function that orders cards from left to right.
* `StrangeLib.update_challenge_restrictions(filename)`
  * Adds new banned items to existing challenges, specified in a JSON document.
    * This should map challenge keys to the corresponding additions to the `restrictions` table. See the [Steamodded documentation](https://github.com/Steamodded/smods/wiki/SMODS.Challenge) for more details.
* `StrangeLib.key_to_comparator(key_func) -> function`
  * Converts a function that returns a key to sort by into a comparator function compatible with [`table.sort`](https://www.lua.org/pil/19.3.html).
* `StrangeLib.assert(call) -> unknown`
  * Serves the same function as as [`assert`](https://www.lua.org/pil/8.3.html), but sends an error message to the lovely console instead of crashing the game.
    * If the first return is `nil` or `false`, then the second argument is used as an error code and nothing is returned. Otherwise the return values from the calls are passed through.
* `context.hand_total`
  * Context that occurs after the hand score is calculated but before it is added to the round total.
  * ```lua
    context.cardarea, context.full_hand, context.scoring_hand, context.scoring_name, context.poker_hands
    context.hand_total -- value to flag this context, also is the total score for the current hand
    ```