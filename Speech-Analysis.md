Listens to your own chat and can pick up on negative or positive self-talk (including how you respond to what other people say about you), swearing, talking above a set reading level, and phrases you define yourself. Any of that can trigger a reaction — apply or remove a state, zap a shock device, apply an outfit, or force an orgasm.

Nothing happens out of the box. Every detector and every reaction is disabled by default, so it's fully opt-in.

## Settings

### General Tab
![image](https://github.com/user-attachments/assets/8e24f382-31db-4173-b0bd-365d883a3180)
* **Enabled** - Master switch. Nothing is analyzed and no reactions fire while this is off.
* **Debug log** - Prints how each line of your chat was read to the browser console. Handy for tuning thresholds.
* **Detectors** - Each of these can be switched on independently:
  * _Tone_ - Negative self-talk and positive affirmations, including comparisons ("others are cuter than me") and how you respond to what someone says about you.
  * _Profanity_ - Swearing, including disguised spellings like `f*ck` or `sh1t`.
  * _Reading level_ - Flags lines that sound too eloquent, based on grade level.
  * _Phrase lists_ - Your own named groups of words or phrases (see the Phrases tab below).
* **Negative threshold / Positive threshold** - How strongly a line has to read before it counts as negative or positive self-talk. Lower the negative threshold (more negative) if it's triggering on mild stuff; raise the positive threshold if affirmations feel too easy to trigger.
* **Context sensitivity / Context window** - Controls how Tone detection reads *responses*. If someone says something clearly positive or negative about you and you agree or disagree with it within the context window, that counts too.
* **Maximum grade level** - Reading level detector's cutoff (Flesch-Kincaid grade). Requires lines of 5+ words to check.
* **Reset** - Two buttons: one resets just the thresholds and reading-level grade, the other resets the *entire* config (detectors, vocabulary, phrase groups, every reaction rule) back to default and asks you to confirm first. Neither one touches whether the module or remote access is enabled.

### Vocabulary Tab
![image](https://github.com/user-attachments/assets/a0cd27e5-bde1-4070-bb56-171d8075e2fe)
* **Affirmation phrases** - Any phrase in this list always counts as a positive affirmation, no matter what the sentiment engine thinks of it.
* **Word scores** - Override how individual words score, from -5 (very negative) to 5 (very positive). Format: `word:score`, comma separated (e.g. `bratty:0, perfect:4`). Roleplay words like "slave" or "punish" are already neutral by default so they don't get read as self-deprecating.
* **Also profane / Never profane** - Add your own words to the profanity list, or exempt words the built-in list wrongly flags. These are exact word/phrase matches - they don't catch disguised spellings the way the built-in list does.

### Phrases Tab
![image](https://github.com/user-attachments/assets/9e0ce557-1d94-4d50-bd2b-7ee34656834d)
Define named groups of words or phrases to listen for (max 32 groups). Each group has a **Group name** and a comma-separated **Phrases** list (quote a phrase if it contains a comma). Matching is whole-word and ignores case.

A group by itself doesn't do anything, select it under a rule's "When" column on the Reactions tab ("Says: *group name*") to decide what happens when it's spoken. Two empty starter groups are included: *Release phrases* and *Banned words*.

> NOTE: a phrase group someone else set for you through remote access is hidden from you. You won't see the words themselves, only that a group exists.

### Reactions Tab
![image](https://github.com/user-attachments/assets/3060b603-da3a-4d4a-9cdd-c8c8cc2dba4d)
A table of rules. Each enabled rule runs whenever its detection fires:

* **On** - Enable/disable the rule.
* **When** - Which detection triggers it: Negative tone, Positive affirmation, Profanity, Reading level too high, or "Says a phrase from" one of your groups.
* **Do** - What happens:
  * _Apply state_ - Turns on a state (Denied, Gagged, Aroused, Trance, Blind, Deaf, Frozen, Asleep) for a set **Duration**, or until something removes it.
  * _Remove state_ - Turns a state back off. The "Outfit (restore clothes)" state removal is how you clear an applied outfit.
  * _Shock_ - Triggers the first worn shock-capable device. Does nothing if you're not wearing one.
  * _Apply outfit_ - Dresses you from your Outfit Collection. Click **Edit…** to choose the outfit, which parts to put on (Clothes and Restraints / Clothes Only / Restraints Only), and what to strip first (nothing, by default items just go on over whatever you're wearing in other slots). This outfit can be removed by using the "Remove State" option with "Outfit (restore clothes)" on another reaction.
  * _Force orgasm_ - Same as Magic™'s forced-orgasm spell. Combine with an active Denied state for a ruined orgasm.
* **Duration** - How long an applied state/outfit lasts, in seconds. 0 = until something removes it.
* **Cooldown** - Minimum time (in seconds) before the rule can fire again, so a run of bad lines doesn't restack the same effect over and over.

Two example rules ship with the module, both off: Negative tone → Shock, and Profanity → Apply Gagged for 60 seconds. Add as many more as you like, up to 128.

> NOTE: applying an outfit only remembers the slots *that reaction* changed. If someone ties your arms while a reaction has you gagged, taking the gag off later won't undo the arm ties, only the gag comes off.

### Remote Access Tab
Lets someone else configure your Speech Analysis. Same rules and options as the Hypnosis, Breathplay and Magic™ remote tabs (see [Hypnosis](Hypnosis#remote-access)).

* **Use global defaults** - Take the level and allowed member ids from General > Remote Access.
* **Allow remote configuration** - Master switch. The module must also be Enabled; a disabled module lets nobody in, owner included.
* **Who can access** - Everyone, Everyone except blacklist, Friends, Dominants, Whitelist, Lovers or Owner. Your owner always passes.
* **Allowed member ids** - Member numbers that get in whatever the level says.
* **Requires trance** - On by default. Remote configuration only works while you're hypnotized, on top of the level above.
* **Only the hypnotizer** - Only whoever hypnotized you may configure it (off by default).
* **Allow lockout** - Lets someone with access lock the settings so you can't change them yourself. Only you can turn this on, and a safeword always clears an active lock.

## Quick Instructions
A simple punishment-and-release setup:

1) Open LSCG Settings → Speech Analysis, and turn on **Enabled**.
2) On the General tab, turn on the **Profanity** detector.
3) On the Reactions tab, add a rule: **When** Profanity, **Do** Apply state, click Edit… and choose **Denied**, set a **Duration** of 0 seconds. Turn it **On**.
4) On the Phrases tab, fill in the *Release phrases* group with something like `I'm sorry for swearing`.
5) Back on Reactions, add a second rule: **When** "Says a phrase from Release phrases", **Do** Remove state, choose **Denied**. Turn it **On**.
6) Swear in chat - you'll be denied. Speak your release phrase and you'll be once again free to...

Set up remote access on the Remote tab if you'd rather someone else control the rules than configure it yourself.