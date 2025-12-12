`strange_suits` is a feature that allows suits to give playing cards custom effects.

* `Suit:strange`
  * Setting this flag on your suit enables Strange Suit features.
  * Everything else documented on this page assumes that the suit in question has this flag set.
  * Cards with this suit do not give base chips when scored.
* `Suit:set_ability(card)`
  * Called when a card is converted to this suit, or when a card of this suit is added to your deck.
* `Suit:calculate(card, context) -> table?`
  * Works exactly like `Enhancement:calculate`.
* `G.localization.descriptions.Other[key]`
  * Localization entry for your suit.
  * The `name` field is auto&hyphen;populated from `G.localization.misc.suits_plural[key]`, so only the `text` field is required.
  * Replaces the _+n Chips_ text on playing cards. As a member of the `Other` table, it can also be inserted into a card's info queue manually.
    * Quick recipe to add a Strange Suit's description to an info queue: `table.insert(info_queue, SMODS.merge_defaults(SMODS.Suits.your_suit_key:loc_vars(info_queue), { key = "your_suit_key", set = "Other" }))`
* `Suit:loc_vars(info_queue, card) -> table?`
  * Now supports return values, which will be inserted into the Suit's description.
  * Should check for `card = nil`, which is standard to display a generic description.
  * `card.base.nominal` is the chip value of the card's rank. While the card will not give base chips, this value can be repurposed for the suit's unique effect.