## Outfit Listing
<!-- TODO: retake screenshot if the listing changed -->
![image](https://github.com/user-attachments/assets/50b14ff2-e30f-49ae-b6b7-507bcfe9524c)

1. **Outfit List** - The list of your current outfits. Click one to edit.
2. **Create New Outfit** - Create a new outfit. Start from your naked character and add clothes and items with the tools below, parse an outfit code, or simply create a combination of multiple existing outfits.
3. **Storage Meter** - If storing outfits on BC server, this gives you an indication of the maximum allowed collection capacity. If you start experiencing rate limits and this storage is full, try removing some outfits or changing storage location.
4. **Storage Location** - Determines where your outfit collection data will be stored. Options include:

>* **BC Server** - The default, stores LSCG outfit data in its own keyed extension storage location separate from LSCG main settings.
>* **Local Storage** - Stores LSCG outfit data in your browser's localStorage location. <br> [_**WARNING:** This location does not persist if using incognito mode, and will be deleted when the window closes!_]

## Outfit Editor
<!-- TODO: retake screenshot: shows the new top-bar wardrobe button and the item panel along the bottom -->
![image](https://github.com/user-attachments/assets/af867528-3123-4647-9253-3bface38454b)

1. **Outfit Name** - This is used to identify the outfit (eg. when used in cursed items, magic spells, etc).
2. **Outfit Code** - This is the base64 encoded representation of the outfit. Paste new codes in here or copy out for sharing/saving.
3. **Parse Button** - After pasting in a code in (2), click here to parse the code into a savable preview outfit.
4. **Filter Button** - Opens a menu of filter checkboxes (clothing, restraints/items, cosplay, body parts). While the code will not change while applying filters, the preview will update and the saved outfit will have the filters applied.
5. **Wardrobe Button** - The dress icon in the top bar. Opens BC's own Appearance editor on the outfit as it currently stands, so you can add, change and recolour clothes and body items just like in the BC wardrobe. A new outfit starts as your own naked character; a saved outfit starts with its items. Accept to bring your changes back into the outfit, or cancel to leave it as it was.
   * Only what the outfit already had, plus anything you changed or added, is saved. Your own untouched hair, skin and so on are not added to a clothes-only outfit.
6. **Item Panel** - The row along the bottom. Use it to add and edit restraints and other items on the outfit. See [Editing Items](#editing-items) below.
7. **Outfit Inheritance** - Select any of your other existing outfits to inherit from. This current outfit will be a combination of all its inherited base outfits, plus the code above.

NOTE: If you rename an outfit, LSCG updates the cursed items, magic spells and other outfits that use it. A name already used by another outfit is refused.

## Editing Items
The item panel works on the character preview and writes into the outfit code as you go. Nothing here is restricted by item permissions or what you own. When the outfit is later applied to someone, their own blocked and limited items are still respected.

1. **Pick a group** - Click a zone on the character preview, or use the group dropdown. Every item zone is shown, whether it has something on or not. The picked zone is outlined in cyan, and hovering a zone names the group and what is on it.
2. **Choose an item** - Picking a group opens a scrollable grid of the group's items, with BC's own preview pictures. Hover an item for its full name, then click it to put it on and close the grid. The × (or Escape) closes the grid without choosing. The **Choose item** button reopens it.
3. **Action buttons** - Next to the item selector:
   * **Set** (check mark) - Puts the selected item on the preview and in the outfit.
   * **Item options** (puzzle piece) - Opens BC's own screen for the worn item: types, modules, vibrator settings, text, and **Tighten / Loosen**. Everything you set is saved in the outfit. Use **Back** (top right) or Escape to return.
   * **Color** (color wheel) - Opens BC's color picker for the worn item. LSCG's opacity and translation controls are available here, and dragging on the centered character moves the selected layer when Translate is on.
   * **Remove** (trash) - Takes the item in that group out of the outfit.

## Keyboard
**Escape** (and the exit door) backs out one layer at a time: item screen, item grid, editor, outfit list, LSCG main menu, and only then out of LSCG settings.

## To get an outfit code:
```/lscg get-outfit-code <target>```
