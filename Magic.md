Magic is an opt-in system to craft and apply custom sets of LSCG effects.

Edited by @dwfree

## Configuration and Crafting

### Configuration
Once you've installed LSCG, open Settings and choose Magic™. It has six tabs; you'll spend most of your time on **Spells**, where you craft your own.

* **General** - **Enabled** opts you in to magic. It's required to cast spells and to be affected by them. This tab also has the Wild Magic options and **Prevent X-ray vision**, which lead-lines all your clothing against X-ray effects.
* **Effects** - The list of every spell effect, grouped by domain, with a short description of each. By default all are allowed. Tick **Block** on any you never want applied to you, and tick **Allow self** to still let your own spells use a blocked effect on you. You can change these at any time.
* **Spells** - Your spell book. See Spell Crafting below.
* **Defense** - Saving throws, spell duration and outfit permissions. See Spell Duration below.
* **Remote access** - See Remote Access below.
* **Astral projection** - How your spirit form looks and sounds while the Astral Projection effect is on you.

### Wild Magic
A "Wild Magic" spell is a spell randomly chosen from your spell list, with a small chance of casting an entirely random spell. If a "paired" effect is used, a random target is selected if available. If an "outfit" effect is part of a wild spell, it picks a random outfit from your LSCG Outfit Collection, your MBS list (if you have one) or your wardrobe.

Options (on the General tab):
* **Enable wild magic** - Lets you intentionally cast wild magic.
* **Force wild magic** - Removes your ability to pick spells from your spell book; you can only cast wild magic.
* **True wild magic** - Always generates a truly random spell, never one from your list.

### Spell Crafting
Spells are named and crafted with up to 3 spell effects, applied one after another in the order you choose. Each effect has its own settings, which appear under it in the spell editor. Some effects can be added more than once in the same spell, for example Damaging with two different damage types.

Each spell can also be allowed for:
* **Voice casting** - Cast by typing the spell's name, or its optional casting phrase, followed by the target's name in chat. For effects that ask a question when cast, you can add your answer after the target's name, like "obey Alice kneel". Anything inside (parentheses) is out of character and never casts.
* **Potions** - The spell can be 'brewed' into crafted bottles, glasses or mugs. The mod looks for the spell's name in the drink's crafted name or description, the same way the drug enhancement keywords work. Not possible for spells with a paired effect.

### Spell Effects
(replace the Warding line and add to "A few things worth knowing")

* **Warding** - Magic Barrier, Dispel, Remove Curse

* **Remove Curse** lifts a single magical effect from the target, unlike Dispel which lifts them all. The caster picks which one when casting (from what the target currently has on them), or "a random one". Voice casting lifts one at random.
* **Grasping on the neck** can also *Tighten over time*: the hand squeezes harder every minute until the target passes out, then takes hold again once they recover. A repeat cast, or a Tightening/Loosening spell, tightens or eases it too.
* **Effect delay.** Effects after the first normally wait 2 seconds after the one above. In the spell editor, tick **Custom delay** on an effect to pick your own (0 to take hold together, up to 30 seconds).
* **Spellbook.** `/lscg spellbook [voice/potion/all]` lists the spells you know, the phrase that voice-casts each, and which can be brewed into potions. See [Commands](Commands).

### Remote Access
Control remote access to your magic settings. It works exactly like the other remote tabs; see [Hypnosis](Hypnosis#remote-access) for the full rules.
* **Use global defaults** - Take the level and allowed member ids from General > Remote Access.
* **Allow remote access** - Must be on to allow remote access to magic settings.
* **Lockable** - Allow remote users to lock you out of your magic settings.
* **Who can access** - Everyone, Everyone except blacklist, Friends, Dominants, Whitelist, Lovers or Owner. Your owner always passes.
* **Allowed member ids** - Member numbers that get in whatever the level says.
* **Requires trance** - Remote access only works while you are hypnotized (off by default for magic).
* **Only the hypnotizer** - Remote access is only allowed for the person who hypnotized you.

Settings that can be remotely configured:
* Lock/unlock all magic settings
* Require trance for remote access / limit access to the hypnotizer
* Wild magic settings
* Blocked spell effects
* **Forbidden spell effects** (see below)
* Defense and duration settings
* Whether Polymorph may change genitals

The access level, allowed member ids and the remote access switch itself stay yours.

#### Forbidden effects
A remote user with magic access can mark effects as **Forbidden** in the Effects table (next to your own *Block* and *Allow self*). You can no longer cast those: when you cast a spell, a forbidden effect fizzles on its step with a message only you see and the rest of the spell goes ahead. If every effect is forbidden the whole spell fizzles. Only a remote user can change this list; you see it read-only. The Effects table can be sorted by group or A-Z.

Settings that can be remotely configured:
* Lock/unlock all magic settings
* Require trance for remote access / limit access to the hypnotizer
* Wild magic settings
* Blocked spell effects
* Defense and duration settings
* Whether Polymorph may change genitals

### Saves and Spell Duration
When someone casts a harmful spell on you, you and the caster each roll. If you roll **higher**, you save: the spell is resisted, and if you were wearing a Magic Barrier it bounces back to the caster. The result is shown in chat:

`Save vs Zap: 17 (14+3) vs 11 (6+5), saved!`

Damaging has its own save on top of this. Each Damaging effect can be set to **half damage** or **no damage** on a successful save, and it still rolls the save even if you never defend against other spells.

If the spell lands, its duration is 5 minutes multiplied by how much the caster's roll beat yours. For example, if a caster rolls a 15 and you roll a 10, the difference is 5, so the effects last 25 minutes. Beneficial spells have no save.

Settings on the **Defense** tab:
* **Never defend** - You never roll to resist spells (except Damaging's own save). Good luck!
* **Defenseless against** - Member numbers, comma separated, who can always cast on you without a roll.
* **Limited spell duration** - On by default: harmful effects wear off eventually. If off, they last until removed.
* **Maximum duration (minutes)** - The longest any effect can last. 0 means no maximum.
* **Require whitelist** - Only people on your whitelist can cast on you or teach you spells.
* **Outfits may change neck items**, **Polymorph may change genitals** and **Polymorph may change pronouns** - What Outfit and Polymorph are allowed to change on you.

### Spell Casting
Now that everything is set up, you're ready to cast. Make sure you have a magic item in hand. You'll often see people with the **Rainbow Wand**, which can be obtained at the Magic Club. Others work too:
* **Full-sized and Mini "Magic Wands"** - The classic vibrating wands. Be sure to clean them off before using them for spellcasting.
* **Shock Wand** - Yes, it's a wand, and it can be a rather silly choice. But why not?
* **Baguette** - Who says French bread can't be magical?
* **Crafted items** - A crafted handheld item with "wand", "magic" or "enchanted" in its name or description counts too.

You can use someone else's wand, but exercise caution. While it may work at times, there's a chance it could backfire on you.

Once you have your wand in hand, follow these steps:
1. Click on your target (including yourself).
2. Choose the "Magic" button.
3. Select the type of magic you want to perform: "Cast Spell," "Wild Magic," or "Teach Spell."

![image](https://github.com/littlesera/LSCG/assets/126942824/067143fe-7823-4e22-aade-fac1348f234d)

If you cast or teach a spell, you'll see a searchable list of your spells. Spells with a blocked effect show it as blocked, and a spell can't be cast at all if none of its effects can land on the target. If a spell asks you a question (such as which word a Commanding spell commands), you pick it next, then a second target if the spell is paired. If you choose wild magic, the spell is cast immediately.

Dice are rolled for the save, and you'll see the result in chat.

**NOTE: to "Teach" you and your pupil must both be holding a magic item (wand, etc)**
