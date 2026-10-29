Allows for the creation of key items linked to outfits that, when worn, will apply their outfit one item at a time until the entire outfit is applied or the key item is removed.

Inspiration from @Azer147

## Settings

### Page 1 - General Settings
![image](https://github.com/user-attachments/assets/e808383a-7c39-44b2-b4dc-4fa4d962e00c)

* **Enable Cursed Items** - Enables using cursed items. Required to create or wear.
* **Vulnerable** - If true, cursed items applied to you will be active. Otherwise you will not be affected.
* **Allowed Crafter** - Configure who's cursed items are allowed to activate on you. Follows: Everyone > Friends > Lovers > Whitelist > Owner > Self
* **Suppress Emotes** - Fast cursed items can be fairly chatty. If this is true, you will never give public emoted when cursed items worn by you spread.
  * NOTE: you will recieve local messages letting you know of their growth.
* **Always Exhaust:** - Will treat every cursed item on you as exhuastable, regardless of item setting. (Key item will always fall off when complete)

### Page 2 - Crafting
![image](https://github.com/user-attachments/assets/a4674f04-6eca-4868-adda-b9b9ef3de0fa)
* **Cursed Item Name** - Identifier of the cursed item. Used in the crafted 'key item' name or description.
* **Applied Outfit** - Name of the LSCG outfit that will be applied by this curse.
* **Inexhaustable** - If true, the 'key item' will continue to enforce the outfit is applied until it is either removed or dispelled. If false, the 'key item' will deactivate and fall off once it completes its full outfit.
* **Enabled** - Whether this specific curse will activate. NOTE: if someone is already wearing an activated instance of this curse, it will not deactivate on disable. This applies to new instances only.
* **Suppress Emote** - Similar to the general setting, but specific to this cursed item only and suppresses for anyone wearing it.
* **Strip Level** - Determines what type of wardrobe items are removed with the curse. These are removed one at a time alongside added items.
* **Insta-Strip** - Removes all stripped items at the start of the curse, regardless of the apply speed below.
* **Apply Speed** - Determines at what interval the cursed item will check and apply its next item.
  * _Slow_ - Every 15 minutes
  * _Medium_ - Every 1 miunute
  * _Fast_ - Every 10 seconds
  * _Instant_ - The outfit will be applied in its entirety all at once
  * _Custom_ - Configurable interval in seconds, between 1 second and 1 hour

## Crafting and Using

To craft a 'key item' for a curse: 
* Craft anything that includes the keywords "cursed" or "enchanted" in its name or description.
* Make sure this crafted item also includes the Cursed Item Name from the above configuration.
* That's it! Slap your new cursed item onto any consenting vulnerable victim and watch it grow!
* When crafting, the cursed item dropdown lists your curses with the outfit each applies (e.g. "Maid (Uniform)"), and marks disabled ones.
* If several curse names match an item's text, the longest name wins, so a craft for "Maid Uniform" is not taken by a curse named "Maid".

NOTE: This crafted 'key item' might overlap with a slot in the applied outfit. If that is the case LSCG will follow this logic:
* If the curse is inexhaustable, the key item will remain and the outfit's overlapping item will not be applied.
* Otherwise, the overlapping item will be the last item applied by the curse, deactivating as it is finally replaced!
* Items applied will attempt to remove any currently work items in the same slots using the crafter's lock access.
  * A rando stranger giving you a cursed item will not replace a lover locked item, only a cursed item crafted by your owner can replace owner locked items, etc.

## Quick Instructions
1) Make sure you're using the LSCG v0.7.+
2) In the LSCG settings -> [Outfit Collection](https://github.com/littlesera/LSCG/wiki/Outfit-Collection), make sure the outfit you want to use for a cursed item is in there
3) In the LSCG Settings -> Cursed Items, make sure "Enable Cursed Items" is enabled
4) In Page 2 of the Cursed Items, create a new Cursed Item.  Under "Cursed Item Name", name it whatever you want. This will be the Key Word (mentioned in the wiki) to include when making your Crafted Item.  Make sure all the cursed item settings are to your liking
5) In the Crafting screen, craft a new item.  Include "cursed" of "enchanted" and the Key Word in the crafted item's name/description. Note: These don't have to both be together. For example if a item is named "**cursed** rope" with the description "Turns the wearer into a **rope bunny**" it will apply the 'rope bunny' curse on its wearer.