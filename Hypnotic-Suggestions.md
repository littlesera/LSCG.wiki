These are sets of instructions tied to a trigger that other players can implant deep in your mind while you are under trance.
When you hear the trigger spoken, you will have the option to submit or attempt to resist the compulsion.
It is an opt-in system that is configurable in the Hypnosis section of the LSCG settings.

### Configuration
* Suggestion enabling is on the **Suggestions** tab of the hypno settings, as well as the ability to remove suggestions on you.
* Suggestion installing is done entirely through remote settings.
* You can set blocked instruction types in your hypno settings.
* **Programming limited to hypnotizer** (on by default) means only whoever hypnotized you can program you.
* **Always submit to suggestions** and **Always submit to member IDs** skip the resist roll entirely.
* Using your safeword will switch off suggestions and enable the ability to remove them via "/lscg remove-suggestion <suggestion name>"

### Who can edit your suggestions
Suggestions have their own switch and do **not** need Remote Access turned on:
* Your owner and lovers always can (with hypnosis on).
* Anyone else can only while you are hypnotized, have *Enable suggestion programming* on, item permissions (or your Whitelist member IDs) allow them, and, if *Programming limited to hypnotizer* is on, they are the one who hypnotized you.
* Your own client enforces this on whatever is sent to it.

### Details
* Once a suggestion is set, it will listen for its trigger whether you are in trance or not.
* If the trigger is spoken, you (the subject) will be given a opportunity to resist the suggestion. The way resisting works is it is a d100 dice roll + half your dom rating (negative for sub). If this number is higher than half the speaker's influence + half the suggestion creator's influence, you successfully resist.
* If the target influence is already high enough you will auto-fail and submit to the suggestion.
* If an Activity instruction cannot run (no target, wrong zone, item permissions, out of reach, unmet prerequisite), the reason is logged to the browser console as `[LSCG Suggestion] ...`.

### Influence
* Someone's influence over you changes over time, increasing when you submit to their suggestions and decreasing if you resist, if the suggestion is invalid, and gradually over time.
* You can see who has influence over you with the "/lscg show-influence" command
* You can additionally see what suggestions are in your mind with "/lscg show-suggestions"
* Both of these commands are blocked if LSCG is set to be immersive.
