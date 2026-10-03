## Outfit Listing
<!-- screenshot: 1-listing.png -->
![image](https://github.com/user-attachments/assets/50b14ff2-e30f-49ae-b6b7-507bcfe9524c)

1. **Outfit List** - The list of your current outfits. Click one to edit.
2. **Create New Outfit** - Create a new outfit. A new outfit starts as your own naked character. Build it with the wardrobe button and item panel, parse an outfit code, or combine multiple existing outfits.
3. **Storage Meter** - If storing outfits on BC server, this gives you an indication of the maximum allowed collection capacity. If you start experiencing rate limits and this storage is full, try removing some outfits or changing storage location.
4. **Storage Location** - Determines where your outfit collection data will be stored. Options include:

>* **BC Server** - The default, stores LSCG outfit data in its own keyed extension storage location separate from LSCG main settings.
>* **Local Storage** - Stores LSCG outfit data in your browser's localStorage location. <br> [_**WARNING:** This location does not persist if using incognito mode, and will be deleted when the window closes!_]

## Outfit Editor
<!-- screenshot: 2-editor.png -->
![image](https://github.com/user-attachments/assets/af867528-3123-4647-9253-3bface38454b)

1. **Outfit Name** - This is used to identify the outfit (eg. when used in cursed items, magic spells, etc).
2. **Outfit Code** - This is the base64 encoded representation of the outfit. Paste new codes in here or copy out for sharing/saving.
3. **Parse Button** - After pasting in a code in (2), click here to parse the code into a savable preview outfit.
4. **Filter Button** - Opens a menu of filter checkboxes (clothing, restraints/items, cosplay, body parts). The code does not change when you apply filters, but the preview updates and the saved outfit has the filters applied.
5. **Wardrobe Button** - The dress icon in the top bar. See [Wardrobe](#wardrobe).
6. **Item Panel** - The row along the bottom, for restraints and other items. See [Editing Items](#editing-items).
7. **Outfit Inheritance** - Select any of your other existing outfits to inherit from. This current outfit will be a combination of all its inherited base outfits, plus the code above.

NOTE: If you rename an outfit, LSCG updates the cursed items, magic spells and other outfits that use it. A name already used by another outfit is refused.

## Wardrobe
<!-- screenshot: 6-wardrobe.png -->
The wardrobe button opens BC's own Appearance editor on the outfit as it currently stands. A new outfit starts as your own naked character; a saved outfit starts with its items. Add, change and recolour clothes and body items just like in the BC wardrobe.

* **Accept** brings your changes back into the outfit. **Cancel** leaves it as it was.
* Only what the outfit already had, plus anything you changed or added, is saved. Your own untouched hair, skin and so on are not added to a clothes-only outfit.

## Editing Items
<!-- screenshot: 2-editor.png (item panel along the bottom) -->
The item panel edits restraints and other `Item` groups on the character preview, and writes into the outfit code as you go. Nothing here is limited by item permissions or what you own. When the outfit is later applied to someone, their own blocked and limited items are still respected.

1. **Pick a group** - Click a zone on the character, or use the group dropdown. Every item zone is shown, whether empty or not. The picked zone is outlined in cyan, and hovering a zone names the group and what is on it.
2. **Choose an item** - If the group is empty, the item grid opens. If it already has an item, click the item box (it shows the worn item's name) to open it.
3. **Item box and buttons** - Next to the item box:
   * **Item options** (puzzle piece) - BC's own screen for the worn item: types, modules, vibrator settings, text, and Tighten / Loosen. Everything you set is saved in the outfit. Use **Back** (top right) or Escape to return.
   * **Color** (color wheel) - BC's color picker for the worn item. See [Colors](#colors).
   * **Lock** (padlock) - Opens the lock modal. See [Locks](#locks). Disabled when the item does not take a lock.
   * **Remove** (trash) - Takes the item in that group out of the outfit.

### Item Grid
<!-- screenshot: 3-item-grid.png -->
A scrollable popup of the group's items with BC's own preview pictures.

* Click an item to put it on and close the grid. The **×** or Escape closes it without choosing.
* Hover an item for its full name. The item currently on is highlighted in light teal, and the grid opens scrolled to it.
* The **Items** tab lists everything BC offers for the group.
* The **Crafted** tab lists your own crafted items that fit the group, from your crafting lists. It is disabled when none fit.

### Crafted Items
<!-- screenshot: 7-crafted-tab.png, 8-crafted-tooltip.png -->
Picking a crafted item puts on the underlying item with the craft's color, type and lock, and saves the craft's name, description and effects in the outfit. Your own crafting list is not changed.

Hovering a crafted item shows its name, the base item, its description, and any LSCG behavior its text gives it:
* **Chaotic and evolving keywords** such as `[chaotic]` or `[evolving]`.
* **Drug types** (for example sedative or horny) that the injector module reads from the name and description, using your own injector keyword settings.

NOTE: Crafted items carry their name and description in the outfit code, so outfits with many crafted items take more of your storage.

### Colors
<!-- screenshot: 5-item-color.png -->
BC's color picker opens with the character centered, just like the normal color screen. LSCG's opacity and translation controls are available here: **All Layers**, the **Opacity** slider, and **Translate** (drag on the character to move a layer). Opacity and translation are saved in the outfit.

### Locks
<!-- screenshot: 12-lock-modal.png -->
The lock button opens a modal for the worn item.

* The top of the modal lists the available locks. Click one to put it on; the selected lock is highlighted. **No lock** takes the lock off. The modal stays open so you can set the lock up straight away.
* Below the locks are the selected lock's settings, shown as plain fields. A value that isn't allowed turns the field red and is not saved.

| Lock | Settings |
|------|----------|
| Combination Padlock | Combination (4 digits) |
| Password Lock, Safeword Padlock | Password (1 to 8 letters), Hint (up to 140 characters) |
| High-Security Padlock | Keys: the member numbers allowed to open it, comma separated |
| Other locks (metal, owner, lovers, family...) | None |

Notes:
* Locks go on as locked by you.
* Timer locks are not offered. They store an absolute expiry time, which would already have passed whenever the outfit is applied.
* Locks the wearer is not allowed to have (for example owner or lover locks when the person applying is not their owner or lover) are removed when the outfit is applied, as they always have been.

## Keyboard
**Escape** (and the exit door) backs out one layer at a time: lock modal, item grid, item screen, editor, outfit list, LSCG main menu, and only then out of LSCG settings.

## To get an outfit code:
```/lscg get-outfit-code <target>```
