## Injector Enhancements
This module inspects equipped medical injectors for keywords in the crafted name and description and enhances them with additional features when used. There are 5 supported "injector" types. Keywords are currently not configurable, but this may change in the future.

- All three "debilitating" drug types are disabled by default and can be toggled individually.
- The 'Immersive' option will prevent LSCG setting access while incapacitated.

### Sedative
- Keywords: "_sedative_" "_tranquilizer_"
- When used, the victim will be injected with a dose of sedative and have to play a minigame to stay awake, aided by their willpower.
- Further injections will increase the total amount in the victim's system and make the minigame more and more difficult.
- If the victim fails the minigame, they will fall unconscious and remain asleep until booped (configurable), injected with a cure, or the sedative flushes from their system.
### Mind Control
- Keywords: "_mind control_" "_brainwashing_" "_hypnotizing_"
- Currently runs a similar minigame to the sedative, but failure results in falling into a trance instead of unconsciousness.
- Methods of awakening are the same as the sedative.
### Aphrodisiac
- Keywords: "_aphrodisiac_" "_horny_"
- Increasing levels of aphrodisiac will cause the victim to be more and more aroused, but will only orgasm if injected beyond the max.
- Includes togglable 'heartbeat' sound that increases in frequency the higher the level of the drug.
### Antidote
- Keywords: "_antidote_" "_curing_" "_healing_"
- Will cure a victim of all their current drug effects and awaken them from any injector-related incapacitated state.
### Net Gun
- Keywords: "_net gun_" "_netgun_"
- Replaces "Inject" activities with a "Shoot Netgun" on the arms location, if the 'devices' slot is not already used.
- Will fire a net at the target!
- If "Chaotic netgun" setting is enabled, there is a 50/50 chance that the user will miss-fire and hit someone else (including themselves!)