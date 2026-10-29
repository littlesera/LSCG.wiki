#### Trigger Words
- By default this module will select a random word from a filtered list of common english words as your active trigger word
  - If a 'Override Words' list is set it will use this list instead.
  - Override Words and Whitelist Member IDs can all be comma-separated lists
- Enabled Cycle means after your trigger word is activated + Cycle Delay minutes it will rotate to a new word selected from the list
- If Cycle is disabled and an override list of words is provided, all those words will be active triggers
- If Cycle is disabled and no overrides are provided it will select a random word from the large list and never change it
- If **Whitelist member IDs** is empty, BC item permissions decide who can use your triggers. If it is filled in, only those members can.
#### Hypnotic State:
- Lasts for configured number of minutes or until someone "snaps" in an emote or boops your nose
- While hypnotized, you will be unable to speak, but other actions allowed for RP purposes
- While hypnotized incoming speech will be blanked unless spoken by whoever triggered you or if the speaker says your name
  - Note: anti-garble cheats still work here
- Hypnosis settings are split across tabs: **Triggers**, **Remote Access**, **Trance** (what happens while hypnotized) and **Suggestions**.
#### Immersive Hypnosis:
- Will prevent LSCG settings access while hypnotized
- Disables hypno console commands
- Prevents leaving rooms while hypnotized
- Hides and obfuscates triggers and awakeners in chat

## Remote Access
Enabling and configuring this allows other LSCG users to control your hypnosis settings, including your trigger words, hypnosis length and cooldown. They can even lock you out after they have their way with you!
- The button is in the upper left of another character's profile page.
- It is disabled by default. It lives on the **Remote Access** tab, which every section with remote access shares (Hypnosis, Breathplay collar, Magic™ and Speech Analysis).

### Who gets in
All of these must be true for someone who is not your owner:
1. Hypnosis is **Enabled** and **Allow remote access** is on.
2. They are within your **Who can access** level, **or** their member number is in **Allowed member ids**. Levels, most open to most closed: Everyone, Everyone except blacklist, Friends, Dominants, Whitelist, Lovers, Owner. BC item permissions play no part.
3. They pass the trance options: **Requires trance** (you must be hypnotized; on by default for hypnosis) and **Only the hypnotizer** (they must be whoever hypnotized you; off by default).

### Global defaults
**General > Remote Access** holds a level and allowed member ids that every section can share. Each section's Remote Access tab has **Use global defaults**. When it is on, that section uses the global level and ids (shown locked). New installs start with every section on the defaults, and the defaults start at *Owner*. Older saves were migrated with it off, so nothing changed for them. The trance options are always the section's own.

### Other options
- **Lockable** - allowed users can lock you out of these settings.
- **Allow remote override member modification** - remote users may change your Whitelist member IDs list (otherwise only your owner can). Dangerous.
- A remote user can never change your access level, allowed member ids, whether remote access is on, or the lock flags.

### [Suggestions](Hypnotic-Suggestions)

### NOTES
- Your owner always passes the level and trance rules, **but only while Hypnosis is enabled and remote access is on.** A module that is switched off lets nobody in, owner included.
- Remote settings are ignored while LSCG is off for you.
- Anything that is not on the module's remote allowlist (stats, remote access itself, who may use it, `enabled`) is dropped from what a remote user sends.
- Hypnosis from drinks, injections, and worn hypno headsets, visors and respirators now records a hypnotizer (the giver, or the crafter of the worn item), so *Only the hypnotizer* works for them. Mind control builds up over doses, so whoever added the last dose is the hypnotizer when it takes hold.
- A trance nobody can be named for has no hypnotizer, so only your owner can pass *Only the hypnotizer*.
