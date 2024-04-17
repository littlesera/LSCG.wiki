#### Trigger Words
- By default this module will select a random word from a filtered list of common english words as your active trigger word
  - If a 'Override Words' list is set it will use this list instead.
  - Override Words and Override Members can all be comma-separated lists
- Enabled Cycle means after your trigger word is activated + Cycle Delay minutes it will rotate to a new word selected from the list
- If Cycle is disabled and an override list of words is provided, all those words will be active triggers
- If Cycle is disabled and no overrides are provided it will select a random word from the large list and never change it
#### Hypnotic State:
- Lasts for configured number of minutes or until someone "snaps" in an emote or boops your nose
- While hypnotized, you will be unable to unable to speak, but other actions allowed for RP purposes
- While hypnotized incoming speech will be blanked unless spoken by whoever triggered you or if the speaker says your name
  - Note: anti-garble cheats still work here
#### Immersive Hypnosis:
- Will prevent LSCG settings access while hypnotized
- Disables hypno console commands
- Prevents leaving rooms while hypnotized
- Hides and obfuscates triggers and awakeners in chat

## Remote Access
Enabling and configuring this allows for other LSCG users to have control over your existing hypnosis settings, including your trigger words, your hypnosis length, cooldown, and they could even lock you out after they have their way with you!
- The button is in the upper left of another character's profile page.
- It is disabled by default and you do have some control over how/who/and when someone can access your settings. There are options to require you to be in a trance to gain remote access, only allow the person who hypnotized you in, and a dangerous setting to let remote users modify your override member id list.

### [Suggestions](Hypnotic-Suggestions)

### NOTES
- If remote access is enabled, your owner will always have access to your settings. This is sort of a 'lifeline' in case you get truly stuck.
- Remote Access honors your hypnosis override member id list, including using BC item permissions if none are set!
- Brainwashing drugs will make you suggestable and count towards the "trance" requirement, but has no "hypnotizer" so will not pass any "require hypnotizer" requirement.