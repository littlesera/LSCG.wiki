Every LSCG chat command starts with `/lscg`. Type `/lscg help` in game to open the in-game list. Commands only affect you (or show you information) unless noted. Several are blocked while the relevant module is **immersive**.

Arguments: `<x>` is required, `[x]` is optional.

## General
| Command | What it does |
| --- | --- |
| `/lscg help` | Opens the help for LSCG commands. |
| `/lscg conditions [target]` | Lists which LSCG conditions (states) are active on you or on `target`. |
| `/lscg show-triggers` | Shows your current hypnosis triggers, awakeners and collar tighten/loosen words. Hidden while the module is immersive. |
| `/lscg roll` | Makes an unopposed activity roll and shows the result. |
| `/lscg roll-attack [defender]` | Makes a contested roll against another player, with you as the attacker. |
| `/lscg roll-defend [attacker]` | Makes a contested roll with you as the defender. |
| `/lscg escape` | If you are arm-grabbed or ear-pinched, attempts to escape the grip. |
| `/lscg speech <text>` | Shows how Speech Analysis reads a line of text. Nothing is sent. See [Speech Analysis](Speech-Analysis). |

## Settings and safety
| Command | What it does |
| --- | --- |
| `/lscg export` | Copies all your LSCG settings to the clipboard. |
| `/lscg import` | Imports LSCG settings from the clipboard, **overwriting** your current configuration (asks first). |
| `/lscg emergency` | Resets **all** LSCG settings to their defaults (asks first). Make an export first if you can. |

## Hypnosis
See [Hypnosis](Hypnosis) and [Hypnotic Suggestions](Hypnotic-Suggestions). Hypnosis must be enabled, and these are disabled while you are immersive.

| Command | What it does |
| --- | --- |
| `/lscg zonk` | Hypnotizes yourself. |
| `/lscg unzonk` | Awakens yourself. |
| `/lscg cycle-trigger` | Forces a cycle to a new trigger word, if cycling is enabled. |
| `/lscg show-influence` | Shows who has hypnotic influence over you. |
| `/lscg show-suggestions` | Shows the suggestions currently in your mind. |
| `/lscg remove-suggestion <name>` | Removes an installed suggestion. Needs *Allow suggestion removal* on, and doesn't work while immersive or on extreme difficulty. A safeword also unlocks this. |
| `/lscg sleep [minutes]` | Falls asleep (default 10 minutes). |
| `/lscg wake` | Wakes you up. While immersive it only sets a timer instead. |

## Breathplay
| Command | What it does |
| --- | --- |
| `/lscg collar [tight/loose/stat]` | Self-tightens, self-loosens, or reads out information about your control collar, if allowed. You must be unrestrained and wearing your configured collar. See [Breathplay](Breathplay). |

## Magic
| Command | What it does |
| --- | --- |
| `/lscg spellbook [voice/potion/all]` | Lists the spells you know, the phrase that voice-casts each, and which can be brewed into potions. Filter to voice-castable or potion-able spells. See [Magic](Magic). |

## Drugs
| Command | What it does |
| --- | --- |
| `/lscg drug-boost <sleepy/hypno/horny>` | Applies a one-drink boost of that drug to yourself. Requires Drug Enhancements enabled. See [Drug Enhancements](Drug-Enhancements-and-Net-Gun). |

## Outfits
See [Outfit Collection](Outfit-Collection).

| Command | What it does |
| --- | --- |
| `/lscg get-outfit-code [target]` | Copies the base64 outfit code for you or `target`. You need BC item permission on them, and they can restrict this under General > *Who can copy my outfit*. |
| `/lscg parse-code` | Reports the items in an outfit code on your clipboard. |
| `/lscg list-outfits` | Lists all outfit keys in your collection. |
| `/lscg add-outfit <key> <code>` | Adds an outfit to your collection. |
| `/lscg remove-outfit <key>` | Removes an outfit from your collection. |
| `/lscg clear-outfits` | Removes **all** outfits from your collection. |
| `/lscg apply-outfit [key]` | Wears an outfit from the collection. Without a key, opens a dialog to preview and choose one. |

## Notes
- Commands that touch another player's settings are not chat commands: remote settings, suggestions and the like are sent between LSCG clients and checked by the receiving player's own settings. See [Hypnosis](Hypnosis#remote-access).
- Extensions can't intercept or add to `/lscg` commands.
