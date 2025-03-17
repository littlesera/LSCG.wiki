Currently, all custom activities are enabled, with potential toggles coming later. These all behave like normal activities, respecting item permissions, and can be configured with arousal in BC standard settings (further testing is needed to make sure configured arousal works ok).

All custom activities register themselves just like normal ones, and users of LSCG can 'forbid' certain selections from the standard BC Arousal preferences.
#### Basic Activities (Simple action emotes)
- Hug, Tackle, Flop, Kiss Eyes, Rub Pussy/Penis, Nibble Tail, Fuck with Pussy, Fuck with Ass, Pinch Butt
#### Special Activities
- Grab/Release Tongue
  - If the receiver is also using LSCG, grabbing will garble their speech and prevent licking.
- Hold/Release Hand
  - If the receiver is also using LSCG, will behave like a leash and work in both directions. The holder can use "Release Hand" activity to release.
- Pinch/Release Ear
  - Patches vanilla pinch ear to be a toggle state that will also behave like leashing.
- Grab/Release Arm
  - Behaves like Hold-Hand, currently piggy backs directly on that listing
- "Eat"
  - BC now has an eat for popcorn, which is separate. LSCG requires either baguette, or 'edible' in the crafted description. Upon eating any crafted drug/potion could apply.
- Many more!

### Activity Configuration
This configuration module allows users to configure individual activities on individual location to behave in LSCG customized ways.
These activities can:

- Act as a hypnotic trigger, with configurable values for:
  - How many times within 5 minutes the activity must be performed
  - What the user's arousal must be at for this activity + zone to induce a trance
- Act as an awakener for hypnosis and drugged sleep
  - This replaces the previous "allow boop awake" and adds 'boop nose' as an awakener by default
- Cause an orgasm if the user's arousal is above a certain threshold