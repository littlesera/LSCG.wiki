This experimental feature adds a new enhanced lighting model to map rooms in the club.
<img width="740" height="338" alt="image" src="https://github.com/user-attachments/assets/072cd4d7-7e51-47a4-9ab7-511959fe8756" />

## Settings
<img width="400" height="240" alt="image" src="https://github.com/user-attachments/assets/da11cae7-d6b6-4843-aac0-5936ec6d341e" />

* **Enhance Map Lighting** - Enabled a more dynamic lighting model in map rooms. Certain map objects will cast light rays and the room will darken to a default amount or follow the room customization filter.
* **Disable Lighting Animation** - Disables the animation step of the lighting render loop, this isn't very impactful, but it you're seeing glitches or lag try disabling this.
* **Use Room's Ambient Darkness** - Enabled by default, this will use a room's configured "Color Filter" as the ambient darkness of the map. If the filter is not set or this setting is disabled it will use a default semi-dark rgba(60, 60, 60, 1) value.
* **Use Alternate Blinding Effect** - When enabled, will add a texture overlay to the map room when blinded in addition to the default line of sight reduction.
* **Hide vanilla fog squares** - When enabled, hides the half-fog squares, leaving just the enhanced vision lines. Note: This could lead to a confusion case where hidden map objects are in a square that is only partially covered by vision line fog.

## Light Emitting Objects

### Map Objects
* Candelabra - Flickering yellow light
* Lamppost - Bright white light
* Log Fire - Flickering warm light
* Fireplace - Directional warm spread
* Christmas Tree - festive colors

### Map Lighting Effects
These are colored tile overlays introduced in BC Club R125. When used with enhanced lighting their square overlay is removed and a light of the matching color is placed.

**When Placing:** 

<img width="300" height="240" alt="image" src="https://github.com/user-attachments/assets/56d5bc1e-6bcb-42a3-92bc-93d8422c9a56" />

**When Viewing:**

<img width="300" height="240" alt="image" src="https://github.com/user-attachments/assets/43dcff50-687a-4112-96cc-2b39c78a4e65" />

### Character Lights
* Wax Candle - Flickering glow when held
* Cigarette - Small glow from the tip
* Screen Items - Directional glow up towards the face. (mobile phone, smartphone, tablet)
* "glowing" - If the character has any item with the "glowing" keyword, they will emit a pale blue pulsing glow
* "flashlight" - If the player character has any item with the "flashlight" keyword, they will get a directional white light that follows the mouse cursor. If another player matches the condition they will simply emit a white light
* Astral Projection - If the player is under the effects of 'Astral Projection' (see: [LSCG Magic](magic)), they will emit a glow that matches their spirit color tint

## Map Settings

### Ambient Darkness
To set the ambient darkness of a map, simply configure the "Color Filter" in the room customization. 
For example:
* A value of #FFFFFF or #FFFFFFFF will be full brightness and lights will have no effect. 
* A value of #000000 will entirely hide anything not lit by one of the above sources. 
* A value with 0 alpha (eg. #------00) will not darken any space, but the color of lights will still be drawn.

### Player Vision
If fog is enabled in the map and the player has not activated admin superpowers, they will see an additional darkness mask showing their "line of sight"