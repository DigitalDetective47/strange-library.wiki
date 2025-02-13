Welcome to the Strange Library wiki! All of the features provided by Strange Library are accessed through the `StrangeLib` global. Check the sidebar for a list of pages documenting individual features.

The rest of this page is dedicated to documenting singleton functions that are provided within the global namespace.

* `StrangeLib.safe_compare(x, op, y) -> boolean`
  * Use to safely compare numbers that may be [Talisman](https://github.com/MathIsFun0/Talisman) bignums.
  * `op` should be one of `==`, `~=`, `<`, `<=`, `>`, or `>=`.
* `StrangeLib.bulk_add(dest, src)`
  * Adds many items into a table at once, as if a variant of `SMODS.merge_defaults` for arrays.
  * Equivalent to repeatedly calling `table.insert` with each element of `src`.
  * `src` should be an array of elements to add.