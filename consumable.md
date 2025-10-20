`consumable` is a feature that contains various uitilites to ease the implementation of Consumables.

* `StrangeLib.consumable.tarot_animation(targets, modification, deselect)`
  * Plays the animation from the vanilla tarot cards: flips the cards held in hand, modifies them, and then flips them back.
    * Cards in the `targets` array which are not in hand have `modification` applied immediately.
    * Cards in `targets` which are in hand will be animated in the order they appear.
  * If `default = false`, selected cards will not be deselected after the animation finishes.
* `StrangeLib.consumable.nope(card, colour)`
  * Plays the *Nope!* effect used by **The Wheel of Fortune**.
* `StrangeLib.consumable.use_templates`
  * Functions to be assigned to the `can_use` field of a consumable definition.
  * `StrangeLib.consumable.use_templates.always_usable`
    * The consumable can always be used.
  * `StrangeLib.consumable.use_templates.hand_not_empty`
    * The consumable can be used if the player's hand is not empty.
  * `StrangeLib.consumable.use_templates.selection_limit`
    * The consumable can be used if the number of cards selected in hand is &le;`card.ability.max_highlighted` and &ge;`card.ability.min_highlighted`.