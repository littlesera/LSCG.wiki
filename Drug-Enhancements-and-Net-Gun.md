This module inspects equipped items for keywords in the crafted name and description and enhances them with additional features when used. There are 5 supported "drug" types. Keywords are currently not configurable.

- All three "debilitating" drug types are disabled by default and can be toggled individually.
- The 'Immersive' option will prevent LSCG setting access while incapacitated.
- Drugs can be administered via medical injector, filled glass, or mug.
  - (v0.1.13) Number of 'sips' per filled glass is now configurable. Set to 0 for unlimited.
- If the drug is administered via a drink, you and the target will roll activity checks to determine if the force is successful
  - If the target's mouth is forced open by a gag they automatically fail.
  - The results of this check roll is displayed in the message, this can be toggled off in the general settings configuration.

### Sedative
- Keywords: "_sedative_" "_tranquilizer_"
- When used, the victim will be dosed with a sedative and have to play a 'click-fast' minigame to stay awake, aided by their willpower.
- Further doses will increase the total amount in the victim's system and make the minigame more and more difficult.
- If the victim fails the minigame, they will fall unconscious and remain asleep until booped (configurable), dosed with a cure, or the sedative flushes from their system.
### Mind Control
- Keywords: "_mind control_" "_brainwashing_" "_hypnotizing_"
- Currently runs a similar minigame to the sedative, but failure results in falling into a trance instead of unconsciousness.
- Methods of awakening are the same as the sedative.
### Aphrodisiac
- Keywords: "_aphrodisiac_" "_horny_"
- Increasing levels of aphrodisiac will cause the victim to be more and more aroused, but will only orgasm if injected beyond the max.
- Includes togglable 'heartbeat' sound that increases in frequency the higher the level of the drug.
### Antidote
- Keywords: "_antidote_" "_healing_" "_curing_" "_cure_"
- Will cure a victim of all their current drug effects and awaken them from any drug-related incapacitated state.
### Net Gun
- Medical Injector only <sub>(also wand and baguette for comedy purposes!)</sub>
- Keywords: "_net gun_" "_netgun_"
- Replaces "Inject" activities with a "Shoot Netgun" on the arms location, if the 'devices' slot is not already used.
- Will fire a net at the target!
- If the "Chaotic netgun" setting (now under **General**) is enabled, there is a 50/50 chance that the user will miss-fire and hit someone else (including themselves!)
- If a net gun's name/description contains the name of a crafted net of yours, it will apply that net
  - If your craftign list does not contain the item, but your gun's crafter is in the room and their list has the net, it will use theirs.
  - eg: Player 1 crafts a netgun and net, Player 2 who has no crafted net of the same name steals the netgun and uses it, the netgun will apply the crafted net from Player 1 to the target.

## Continuous Delivery
### Latex Respirator
- Requires a crafted Latex Respirator with LSCG drug keyword(s)
- Respirator must have small or large tubes and they must have glow on to be "activated"
- Drug levels will slowly grow over time, with random events resulting in emotes, jumps in drug level, incapacitation minigames, and forced orgasms
- Once a respirator is "activated" (by wearing + turning the glow on) it will last an hour until it runs out of "gas"
  - Repirators can be reloaded by turning the 'glow' back on.
- Supports BCX cursing the respirator settings which can result in auto-reloading.

## Chloroform
- Having chloroform applied to your mouth will start a ~30s chain of events that will result in your unconsciousness
- If you are able to remove the chloroform before fully passing out it will reset
- Once asleep your chat will be blocked similarly to being under hypnosis
- Removing chloroform after falling asleep will result in a gradual reawakening
- By default a 'dose' of chloroform lasts for an hour unless configured to never run out.
  - Wearing off will be a more gradual awakening, and the cloth can be removed and replaced to re-apply 'dosage'
#### Immersive Chloroform:
- Will prevent LSCG settings access while asleep
- Prevents self or other character access, leaving rooms, accessing wardrobe while asleep
- Blinds and deafens while asleep