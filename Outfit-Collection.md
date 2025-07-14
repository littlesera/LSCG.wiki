## Outfit Listing
<img width="1799" height="905" alt="image" src="https://github.com/user-attachments/assets/50b14ff2-e30f-49ae-b6b7-507bcfe9524c" />

1) **Outfit List** - The list of your current outfits. Click one to edit.
2) **Create New Outfit** - Create a new outfit. Parse an outfit code, or simply create a combination of multiple existing outfits.
3) **Storage Meter** - If storing outfits on BC server, this gives you an indication of the maximum allowed collection capacity. If you start experiencing rate limits and this storage is full, try removing some outfits or changing storage location.
4) **Storage Location** - Determines where your outfit collection data will be stored. Options include:
> **BC Server** - The default, stores LSCG outfit data in its own keyed extension storage location separate from LSCG main settings.
> **Local Storage** - Stores LSCG outfit data in your browser's localStorage location. [_**WARNING:** This location does not persist if using incognito mode, and will be deleted when the window closes!_]

## Outfit Editor
<img width="1794" height="892" alt="image" src="https://github.com/user-attachments/assets/c56a0e4e-e463-49af-a389-bc752f14f918" />

1) **Outfit Name** - This is used to identify the outfit (eg. when used in cursed items, magic spells, etc).
2) **Outfit Code** - This is the base64 encoded representation of the outfit. Paste new codes in here or copy out for sharing/saving.
3) **Parse Button** - After pasting in a code in (2), click here to parse the code into a savable preview outfit.
4) **Filter Button** - After parsing a code, click here to open up a menu of filters checkboxes. While the code will not change while applying filters, the preview will update and the saved outfit will have the filters applied.
5) **Item Toggles** - Toggle on/off any items present in the parsed outfit code. Hover over the location to get the name, and click to toggle off and on.
6) **Outfit Inheritance** - Select any of your other existing outfits to inherit from. This current outfit will be a combination of all its inherited base outfits, plus the filtered code above.

NOTE: If renaming an outfit be aware that this might break any uses of the outfit, including cursed items, magic spells, or outfit inheritance.


## To get an outfit code:
```/lscg get-outfit-code <target>```