## Outfit Listing
![Outfit listing](https://github.com/user-attachments/assets/ab948c1f-9f4c-4bba-8985-20781140836a)

1. **Outfit List** - The list of your current outfits. Click one to edit.
2. **Create New Outfit** - Create a new outfit. A new outfit starts as your own naked character. Build it with the wardrobe button and item panel, parse an outfit code, or combine multiple existing outfits.
3. **Storage Meter** - If storing outfits on BC server, this gives you an indication of the maximum allowed collection capacity. If you start experiencing rate limits and this storage is full, try removing some outfits or changing storage location.
4. **Storage Location** - Determines where your outfit collection data will be stored. Options include:

>* **BC Server** - The default, stores LSCG outfit data in its own keyed extension storage location separate from LSCG main settings.
>* **Local Storage** - Stores LSCG outfit data in your browser's localStorage location. <br> [_**WARNING:** This location does not persist if using incognito mode, and will be deleted when the window closes!_]

## Outfit Editor
![Outfit editor](https://github.com/user-attachments/assets/6368d722-278f-46ad-b2db-8082f0c4dc85)

1. **Outfit Name** - This is used to identify the outfit (eg. when used in cursed items, magic spells, etc).
2. **Outfit Code** - This is the base64 encoded representation of the outfit. Paste new codes in here or copy out for sharing/saving.
3. **Parse Button** - After pasting in a code in (2), click here to parse the code into a savable preview outfit.
4. **Filter Button** - Opens a menu of filter checkboxes (clothing, restraints/items, cosplay, body parts). The code does not change when you apply filters, but the preview updates and the saved outfit has the filters applied.
5. **Wardrobe Button** - The dress icon in the top bar. See [Wardrobe](#wardrobe).
6. **Item Panel** - The row along the bottom, for restraints and other items. See [Editing Items](#editing-items).
7. **Outfit Inheritance** - Select any of your other existing outfits to inherit from. This current outfit will be a combination of all its inherited base outfits, plus the code above.

NOTE: If you rename an outfit, LSCG updates the cursed items, magic spells and other outfits that use it. A name already used by another outfit is refused.

## Wardrobe
![Wardrobe](https://github.com/user-attachments/assets/93e860de-b37f-4856-bd2b-0dd21bd3ef2d)

The wardrobe button opens BC's own Appearance editor on the outfit as it currently stands. A new outfit starts as your own naked character; a saved outfit starts with its items. Add, change and recolour clothes and body items just like in the BC wardrobe.

* **Accept** brings your changes back into the outfit. **Cancel** leaves it as it was.
* Only what the outfit already had, plus anything you changed or added, is saved. Your own untouched hair, skin and so on are not added to a clothes-only outfit.

## Editing Items
![Editing items](https://github.com/user-attachments/assets/50be0eca-46ac-493d-ba07-22a1a314564e)

The item panel edits restraints and other `Item` groups on the character preview, and writes into the outfit code as you go. Nothing here is limited by item permissions or what you own. When the outfit is later applied to someone, their own blocked and limited items are still respected.

1. **Pick a group** - Click a zone on the character, or use the group dropdown. Every item zone is shown, whether empty or not. The picked zone is outlined in cyan, and hovering a zone names the group and what is on it.
2. **Item box** - Shows the item currently on in that group. If the group is empty, picking it opens the item grid. If it already has an item, click the item box to open the grid.
3. **Item buttons** - Beside the item box, left to right:
   * **Item options** (puzzle piece) - BC's own screen for the worn item: types, modules, vibrator settings, text, and Tighten / Loosen. Everything you set is saved in the outfit. Use **Back** (top right) or Escape to return.
   ![Item options](9-item-options.png)
   * **Color** (color wheel) - BC's color picker. See [Colors](#colors).
   * **Lock** (padlock) - Opens the lock modal. See [Locks](#locks). Disabled when the item does not take a lock.
   * **Remove** (trash) - Takes the item in that group out of the outfit.

### Item Grid
![Item grid](https://github.com/user-attachments/assets/69ec989a-6508-4fe3-9e15-3e6e1284d809)

A scrollable popup of the group's items with BC's own preview pictures.

1. **Tabs** - **Items** lists everything BC offers for the group. **Crafted** lists your own crafted items that fit the group (see below). Crafted is disabled when none fit.
2. **Items** - Click one to put it on and close the grid. Hover for its full name. The item currently on is highlighted in light teal, and the grid opens scrolled to it.
3. **Close** - The **×**, or Escape, closes the grid without choosing.

### Crafted Items
![Crafted items](https://github.com/user-attachments/assets/70e1a33f-8e1e-47b0-b0bf-facf7c5204b0)

1. **Crafted tab** - Your crafted items from your crafting lists whose base item fits the group. Picking one puts on the underlying item with the craft's color, type and lock, and saves the craft's name, description and effects in the outfit. Your own crafting list is not changed.
2. **Tooltip** - Hovering a crafted item shows its name, the base item, its description, and any LSCG behavior its text gives it:
   * Chaotic and evolving keywords such as `[chaotic]` or `[evolving]`.
   * Drug types (for example sedative or horny) that the injector module reads from the name and description, using your own injector keyword settings.

NOTE: Crafted items carry their name and description in the outfit code, so outfits with many crafted items take more of your storage.

### Colors
![Color picker](https://github.com/user-attachments/assets/bfe81d15-9103-4522-805d-92f90e669df0)

BC's color picker opens with the character centered, just like the normal color screen.

1. **LSCG controls** - **All Layers**, the **Opacity** slider, and **Translate**.
2. **Character** - With **Translate** on, drag on the character to move the selected layer.
3. **Layers** - Pick a layer's color, or the whole item.

### Locks
![Lock modal](https://github.com/user-attachments/assets/6aad256b-a128-4765-b11c-bd9cb4ad575e)

The lock button opens a modal for the worn item.

1. **Locks** - Click one to put it on; the selected lock is highlighted. The modal stays open so you can set the lock up straight away.
2. **No lock** - Takes the lock off. It only appears once the item is locked.
3. **Settings** - The selected lock's settings, shown as plain fields. A value that isn't allowed turns the field red and is not saved.

   | Lock | Settings |
   |------|----------|
   | Combination Padlock | Combination (4 digits) |
   | Password Lock, Safeword Padlock | Password (1 to 8 letters), Hint (up to 140 characters) |
   | High-Security Padlock | Keys: the member numbers allowed to open it, comma separated |
   | Other locks (metal, owner, lovers, family...) | None |

4. **Close** - The **×**, or Escape.

Notes:
* Locks go on as locked by you.
* Timer locks are not offered. They store an absolute expiry time, which would already have passed whenever the outfit is applied.
* Locks the wearer is not allowed to have (for example owner or lover locks when the person applying is not their owner or lover) are removed when the outfit is applied, as they always have been.

## Keyboard
**Escape** (and the exit door) backs out one layer at a time: lock modal, item grid, item screen, editor, outfit list, LSCG main menu, and only then out of LSCG settings.

## To get an outfit code:
```/lscg get-outfit-code <target>```

You can only copy someone's outfit if BC's item permission lets you use items on them. LSCG users can also choose **Who can copy my outfit** in General settings: Everyone, Whitelist (plus lovers and owner), or Nobody.
