"Splatters" is a new wardrobe item added in R114, currently available in BodyMarkings, FaceMarkings, and Mask slots.
This LSCG feature provides a way to automatically apply this either via custom activity if arousal is high enough, or automatically upon orgasm.

# Settings
* **Enabled:** the entire feature set will be disabled by default when first loaded. This follows LSCG's general 'opt-in' philosophy. Check this to turn on the feature.
* **Give Splatters:** If this is checked you will be able to apply splatters to others. If it is unchecked, you won't see the custom activities or be prompted on orgasm.
* **Receive Splatters:** If this is checked others will be able to apply splatters to you. Uncheck this to prevent anyone from splattering you.
* **Auto Splatter:** If this is checked as well as "give splatter" you will be prompted to splatter upon orgasm. Currently your options are on yourself, nowhere, random nearby target, or the character on either side of you in a standard chat room. TODO: keep track of sexual activity as options and consider map chatroom proximity.
* **Uncontrollable when Bound:** If checked, you will no longer be able to choose a target when applying a splatter while you are restrained, which disables the activities. With auto-splatter, this means you can only choose yourself, nowhere, or random.
* **Lovers Only:** If checked only your lovers or those on the whitelist may apply splatters to you.
* **Whitelist:** comma-separated list of member id numbers explicitly allowed to apply splatter. Lovers are automatically considered whitelisted
* **Blacklist:** comma-separated list of member id numbers explicitly disallowed to apply splatter. This could include member numbers on your lovers list.
* **Splatter Color Override:** Override color [hex code] for splatter application. Can comma separate possible values (eg: #FFF, #F0F0F0).
* **Splatter Opacity % Override:** Override opacity for splatter application. Can comma separate possible values and provide range (eg: 20, 60-100).
* **Minimum Required Arousal:** Arousal you must be at to give splatters. Default 90

# Auto Splatter behavior
Upon orgasm, if you have enabled give and auto splatter you will be prompted to select a splatter target, followed by splatter location. This menu is on a timer, so if you don't choose or are afk it will timeout and resolve as nowhere.