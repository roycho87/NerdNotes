# Test 28: does front late lock help Keystone hold brightness?

> **Unsupervised.** Claude set this test up, rendered it and measured it automatically. roycho has watched the clips side by side (his notes are under the results); he hasn't reviewed the numbers.

Late lock is now built into Geiru Keystone (suite 1.1.49): `front_late_lock` makes the model see the chain's own latent 0 for the first steps and switch to the keystone at that step. This test asks whether front late lock at step 4 holds brightness better or worse than the current defaults without it, and how both compare with a chain that has no protection at all.

**Status:** done (one 20-clip chain per setting; the plan was 30 clips, cut to 20 by roycho).

## Setup

* The beach run: seed 1234, the [beach_lora50](../20261105/prompts/beach_lora50) prompts, the clown sundress reference, 544×960, 192 frames, Geiru Context 39 held frames, drop last 17. Same base workflow as [test 24](../20261202/keystone_attention_defaults.md).
* Suite defaults (1.1.49): Geiru Context Noise 0.8 linear; Geiru Keystone `keystone front`; Geiru Keystone Attention balance 10 on the lighting blocks 31–33, 36–44, 47 from the context slice.
* Two chains, both starting from the same clip 1:
  * **Defaults:** `front_late_lock` 0.
  * **Late lock 4:** `front_late_lock` 4.
* For comparison, the **no protection** chain is the "context only" run from [test 16](../20261107/beach30_protection_combos.md): same prompts and seed, no keystone, no attention, no context noise. It has its own clip 1, and older settings otherwise, so it's a rough reference, not a strict baseline.

## What was measured

* Whole-frame brightness of frames 166–178 of every clip, against the same frames of that chain's own clip 1, as a percentage. Also the four corners (34×60 of a 136×240 frame each).
* Brightness was measured. Motion was judged by eye only (roycho); cuts and timing weren't measured.

## Results

![Brightness against clip 1 for every clip, three chains](media/late_lock_chart.png)

| | No protection (test 16) | Defaults | Late lock 4 |
|---|---|---|---|
| Average of clips 2–20, whole frame | −22.5% | −12.0% | −16.4% |
| Average of clips 2–20, corners | −30.0% | −21.1% | −22.7% |
| Clip 2 | −4.5% | −9.2% | −6.4% |
| Clip 10 | −27.3% | −11.6% | −19.0% |
| Clip 20 | −30.4% | −12.4% | −18.2% |

![Clip 1 and clip 20 of each chain](media/late_lock_clip20.jpg)

Frame 172 of clip 1, then frame 172 of clip 20 of each chain.

Side by side, all 20 clips of each chain (held frames trimmed): [test28_side_by_side.mp4](media/test28_side_by_side.mp4).

* **No protection** keeps getting darker: about −27% by clip 9 and −30% by clip 20, with the corners about 44% darker. By eye its clip 20 is badly burned (streaks in the sky, smeared sand).
* **Defaults** roughly halve the darkening and stay flat from clip 3 on, at around −12%. They start a little darker than the others at clip 2. The jump at clip 16 is in test 24's balance 10 run too.
* **Late lock 4** starts closer to clip 1 but keeps sliding until about clip 8, then settles around −18%. It ends between the other two, closer to the keystone-only run from test 24 (about −20% at clip 20).
* By eye, the two protected chains both look clean at clip 20; late lock 4 is a little darker.

**roycho, after watching the chains side by side:** late lock 4 lets motion flow a lot better from clip to clip; the keystone doesn't pull the movement back as much. It doesn't seem to cost much detail, but it does cost brightness: it's a lot darker by the end, and the default at 0 holds brightness a lot better.

## What this says

* Front late lock 4 holds brightness worse than the defaults on this chain (−16.4% against −12.0% on average). That supports leaving the default at 0.
* Front late lock is a trade: use it when the keystone holds the motion back too much, and accept a darker chain.
* Both protected chains do much better than no protection.

### Limits

* Unsupervised, and the numbers aren't reviewed, as above.
* One scene, one seed, one late-lock step (4). Other steps weren't tried.
* The no-protection chain comes from an older test with its own clip 1 and older settings.
* Each chain was measured at one point per clip (frames 166–178). Claude only checked clip 20 by eye; roycho watched the whole chains.
* The numbers are in [data/late_lock_beach20.json](data/late_lock_beach20.json).
