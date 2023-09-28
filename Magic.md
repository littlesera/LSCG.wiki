Magic is an opt-in system to craft and apply custom sets of LSCG effects.

## Configuration and Crafting

### Wild Magic
A "Wild Magic" spell is a random selection from your spell list, with a small chance of casting a true random generated spell.
If a 'paired' effect is used, a random target will be selected if available.
If an 'outfit' effect is generated into a wild spell, it will pick a random outfit from either your MBS list (if available) or your wardrobe.

* **Enabled** - opt-in for magic. Required to use spells and be affected by spell effects
* **Enable Wild Magic** - allow casting wild magic intentionally
* **Force Wild Magic** - removes the ability to cast spells normally
* **True Wild Magic** - always generate a random spell when casting wild magic, do not choose from the existing spell list

* ** No Defense** - if enabled, you will never save against a spell
* ** No Defense Member IDs** - a comma-separated whitelist of member ids against whom you will never defend

### Remote Access
Control remote access to your magic settings.
* **Allow Remote Access** - must be true to allow remote access to magic settings
* **Lockable** - allow remote users to lock you out of your magic settings
* **Require Trance** - remote access is only allowed while you are hypnotized
* **Limit to Hypnotizer** - remote access is only allowed for the person who hypnotized you
* **Allowed Member IDs** - remote access is only allowed for member numbers on this comma-separated list if populated.

Settings that can be remotely configured:
* Lock/Unlock all magic settings
* Require trance for remote access/limit access to hypnotizer
* Wild magic settings
* Blocked spell effects

### Spell Crafting
Spells may be named and crafted with up to 3 distinct spell effects. They can also be configured to be 'brewed' into potion bottles/filled glasses/mugs.
For spells in drinks, the mod will look for the spell name in the drink's crafted name or description similar to the drug enhancements keywords.

### Spell Effects
There are a number of different spell effects, with more being added over time. Their descriptions are in the LSCG settings as you cycle through them, but in general, there are 3 main types:
* **Standard** - effects like "arousing," "blinding," or "enlarging" to name a few. These effects apply a condition to the target until removed.
* **Wardrobe/Equipment Changing** - these effects take an encoded outfit string similar to BCX or MBS and apply them to the target in various ways.
* **Pairing** - these effects require a second target for their full behavior. An example is orgasm siphoning, which 'steals' orgasms from the source, denying them, and 'gifts' them to the target.

### Spell Duration
By default, a spell's length is set to 5 min * the difference in the activity rolls between the caster and target. For example, if a caster rolls 15 and the target rolls 10, the spell's effects will last 25 minutes.
There are some settings to modify this behavior:
* **Limited Spell Duration** - if this is unchecked spells cast on you will not have any expiration. True by default
* **Maximum Spell Duration** - if spell duration is limited, this value will set a maximum number of minutes spell effects can last. If set to 0 it will just do the above default behavior.

### Other Features/Instructions
* In order to cast a spell, you must be wielding a 'wand'
* If you are wielding a 'wand' crafted by another user, beware your spells might backfire
* If you and another user are both wielding 'wands' you may teach them spells from your spellbook, copying them over
  * This would be the method for a locked user to learn new spells
* When a spell is cast on you, you will make an LSCG activity roll to save against it unless configured otherwise

Casting performed using button in character dialog:

![image](https://github.com/littlesera/LSCG/assets/126942824/067143fe-7823-4e22-aade-fac1348f234d)
