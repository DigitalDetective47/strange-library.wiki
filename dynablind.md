`dynablind` is a feature that allows Blinds to dynamically change their required score as the game is played.

* `StrangeLib.dynablind.find_blind(key, count_defeated, count_skipped) -> table`
  * Like an blind analogue to `SMODS.find_card()`.
  * Given a `key`, returns a set of which blind slots (Small, Big, or Boss) that blind currently occupies.
  * The returned table is *not* an array. For example, if the requested blind is in the boss blind slot, the returned table would be `{ Boss = true }`.
  * `count_defeated` and `count_skipped` determine whether defeated and skipped blinds are included when searching for the specified blind.
* `StrangeLib.dynablind.get_blind_score(blind, base) -> number`
  * Returns the required score for a particular blind.
  * `base` is an optional parameter, defaulting to the current base blind size for the current ante and stake.
  * `blind` should be a blind table, not a key to a blind. Use `G.P_BLINDS` if you have only a key.
* `StrangeLib.dynablind.update_blind_scores(which)`
  * Call this function to update the displayed sizes of blinds. (ex. when your boss is disabled)
    * Called automatically whenever new blinds are loaded (new ante/boss reroll).
      * Is *not* called automatically when summoning in a blind though DebugPlus. I tried.
  * Optionally can take a `which` parameter to only update certain blinds. Uses the same table format as `StrangeLib.dynablind.find_blind`'s return value.
* `Blind:score(self, base) -> number`
  * A new element in `SMODS.Blind` objects. Allows you to define a custom score function. `base` is the base blind size.
  * If omitted, uses the default method of multiplying `base` by `self.mult`.
* `G.localization.descriptions.Blind[key].score_at_least`
  * Replaces the default scoring requirement text. (ex. &ldquo;2&times; Base&rdquo;)
  * Goes in the same table as the `name` and `text` keys in the localization.