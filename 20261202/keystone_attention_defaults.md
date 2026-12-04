# Test 24: how low can Keystone Attention go?

Follow-up to [test 19](../20261113/attention_sweep.md) and [test 20](../20261115/keystone_attention_motion_and_hybrid.md). Geiru Keystone Attention ships with balance 20 on the 13 lighting blocks. That looks stronger than it needs to be, and it has a cost (stiffer hair in test 20, and the keystone pulling the scenery back to clip 1's view in test 19). This test looks for the lowest balance that still holds brightness over 20 clips, on 10 scenes with 10 different characters.

**Status:** done.


**Decision (roycho, Dec 4 2026):** the default balance is now **10** (was 20), after [test 27](../20261203/keystone_balance_5to10.md) checked 6–9 as well.
## Why 20 looks too high

The node prints the keystone's real share of attention on the first step. On the beach benchmark at 192 frames:

| Balance | Keystone's share of attention |
|---|---|
| off | about 2% |
| 3 to 5 | about 4.5% to 5.5% |
| 10 | close to 7% |
| 20 | about 7% |

* The share levels off. Going from 10 to 20 adds almost nothing, and 3 to 5 already gets most of the way.
* Test 19's low end was balance 2 on all 50 blocks, which didn't hold (−19.4% at clip 10). Nothing between 2 and 20 has been run on the lighting blocks.

## Setup

* The 30-clip beach benchmark graph from test 19, same reference, prompts and seed (1234). 544×960, 192 frames, 39 held frames, 8 steps, er_sde / beta, the 8-step ref2v turbo LoRA.
* Keystone front (clip 1's first frame), no capstone, no Late Lock.
* Context noise on (strength 1, linear), since test 19 found keystone attention + context noise gives the steadiest chain.
* Geiru Keystone Attention from the released suite (1.1.20): lighting blocks 31–33, 36–44, 47, taking from the context slice. Sage attention on.
* 20 clips per chain. Every chain of a scene continues from the same clip 1.
* Brightness is measured the same way as tests 16 to 20: four corner patches, frames 166–178, compared with clip 1. The limit for "holds" stays at 5% to 10%, in line with the −9% the balance 20 runs held in test 19.

### Order

1. Beach at balance 20 and 10.
2. Keep halving (5, 3, ...) until the brightness stops holding, then fill in around the edge.
3. Run the lowest value that held (5), 20 and keystone only on the nine other scenes. 10 was added on those scenes afterwards.

### Scenes and characters

All reference pictures are AI-generated. All ten are character sheets (full body turnarounds plus head views).

| # | Scene | Character | Seed |
|---|---|---|---|
| 1 | Beach (the benchmark) | Geiru: pink-haired clown in a sundress | 1234 |
| 2 | Desert road | Woman with a long blue ponytail, red leather jacket and trousers | 2101 |
| 3 | Snowy street at night | Brunette in a blue top and white shorts | 2102 |
| 4 | Marina | Blonde in a floral dress | 2103 |
| 5 | Supermarket aisle | Man in a black pinstriped suit and fedora, with a moustache | 2104 |
| 6 | Torch-lit cathedral | Woman with wavy auburn hair in a long cream dress | 2105 |
| 7 | Neon street | Glowing blue hologram woman | 2106 |
| 8 | Misty moor | Undead woman in an olive and purple dress | 2107 |
| 9 | Ruined city street | Chrome robot skeleton | 2108 |
| 10 | Subway platform | Man with spiky black hair in a blue suit | 2109 |

* Scenes 2 to 10 use the same 20 beats (walk, glance, look up, look back, turn, speed up, slow down, and so on) rewritten for each place, so the motion is comparable between scenes.
* The lighting differs on purpose: daylight, night, snow, firelight, neon and flat white indoor light.

![Frame 39 of clip 1 in each of the ten scenes](media/scenes_clip1_frame39.jpg)

Frame 39 of clip 1 in each scene. Every chain of a scene continues from this clip.

## Results

### Beach

Corner brightness against clip 1, frames 166–178.

| Balance | Clip 2 | Clip 5 | Clip 8 | Clip 10 | Clip 12 | Clip 15 | Clip 18 | Clip 20 |
|---|---|---|---|---|---|---|---|---|
| 20 | −6.8% | −10.3% | −9.6% | −10.1% | −11.4% | −10.7% | −10.3% | −9.3% |
| 10 | −6.6% | −11.6% | −12.1% | −10.4% | −12.0% | −11.2% | −11.3% | −10.1% |
| 7 | | −13.2% | | −9.3% | | −11.4% | | −10.8% |
| 5 | −5.8% | −13.5% | −12.7% | −8.8% | −11.6% | −12.7% | −10.4% | −10.7% |
| 4 | | −13.3% | | −11.0% | | −12.8% | | −11.4% |
| 3 | −5.6% | −14.2% | −13.5% | −11.4% | −14.8% | −17.0% | −12.8% | −14.0% |
| Keystone only | −5.6% | −12.9% | −16.0% | −15.9% | −18.0% | −20.8% | −19.3% | −20.8% |

* Balance 20 lands where it did in test 19 (about −10%, flat from clip 4 on).
* Balance 10 holds just as flat, under a point darker on average.
* Balance 5 still holds (about −11% over clips 10–20), but it wobbles more from clip to clip.
* Balance 3 starts to slip: −17% at clip 15 and about −14% at the end.
* Keystone only keeps darkening, to about −21% by clip 15.
* Balance 7 lands between 5 and 10, and 4 holds like 5 through clip 20, so on the beach the edge is between 3 and 4. (7 and 4 were only measured at clips 5, 10, 15 and 20.)

### All ten scenes

Whole-frame brightness against clip 1, frames 166–178. In these scenes the camera travels, so the corner patches are scenery going past and jump around (on the neon street they read +18%); the whole frame is the steadier number. The beach table above uses the corner patches, so the two tables aren't directly comparable.

**Balance 20**

| Scene | Clip 5 | Clip 10 | Clip 15 | Clip 20 |
|---|---|---|---|---|
| Desert road | −9.7% | −9.6% | −8.4% | −9.0% |
| Snow | −8.4% | −8.0% | −5.4% | −4.8% |
| Marina | −9.5% | −7.7% | −5.8% | −8.8% |
| Supermarket | −5.4% | −2.2% | −6.4% | −5.2% |
| Cathedral | −4.5% | −4.4% | −4.4% | −5.6% |
| Neon street | −5.7% | +0.3% | −2.5% | −3.3% |
| Misty moor | −2.6% | −5.8% | −2.0% | −5.5% |
| Ruined street | −2.8% | −3.2% | −3.8% | −4.4% |
| Subway platform | −6.4% | −6.3% | −6.9% | −7.9% |

* All nine hold through clip 20, between 0% and −10%. None keeps sliding.
* The character still looks right at clip 20 in every scene.
* The snow scene came out as a daytime forest road, not the night street in the prompt.

**Balance 10**

| Scene | Clip 5 | Clip 10 | Clip 15 | Clip 20 |
|---|---|---|---|---|
| Desert road | −9.7% | −10.6% | −9.2% | −9.9% |
| Snow | −7.0% | −7.9% | −3.5% | −6.5% |
| Marina | −9.6% | −8.4% | −5.7% | −7.1% |
| Supermarket | −6.4% | −2.1% | −5.7% | −5.6% |
| Cathedral | −6.7% | −6.2% | −3.1% | −4.9% |
| Neon street | −7.9% | −1.7% | −5.4% | −2.8% |
| Misty moor | −3.0% | −6.1% | −4.7% | −6.1% |
| Ruined street | −3.1% | −5.5% | +4.4% | −2.2% |
| Subway platform | −6.5% | −3.1% | −9.2% | −8.3% |

* 10 matches 20: the average over all nine scenes and checkpoints is −5.8% at 10 against −5.6% at 20, and 27 of the 36 checkpoints are within 2 points of each other.
* It doesn't have the mid-chain dips 5 has. The marina at clip 10 is −8.4% (−14.2% at 5), and the ruined street never goes below −5.5% (−14.9% at 5). The one odd reading is the ruined street at clip 15, which is 4.4% brighter than clip 1.

**Balance 5**

| Scene | Clip 5 | Clip 10 | Clip 15 | Clip 20 | Average against balance 20 |
|---|---|---|---|---|---|
| Desert road | −9.2% | −11.5% | −10.8% | −11.1% | −1.5% |
| Snow | −7.9% | −5.8% | −5.1% | −3.6% | +1.1% |
| Marina | −10.0% | −14.2% | −8.5% | −8.7% | −2.4% |
| Supermarket | −4.7% | −6.5% | −6.0% | −7.7% | −1.4% |
| Cathedral | −3.6% | −2.7% | −5.1% | −6.0% | +0.4% |
| Neon street | −1.8% | +0.2% | −0.7% | −3.5% | +1.3% |
| Misty moor | −4.7% | −9.3% | −4.5% | −8.2% | −2.7% |
| Ruined street | −5.6% | −6.3% | −14.9% | −7.2% | −5.0% |
| Subway platform | −6.7% | −7.0% | −7.9% | −8.8% | −0.7% |

* All nine hold through clip 20 at balance 5 as well: none keeps sliding, and clip 20 sits between −3.5% and −11%.
* On average 5 is 1.2 points darker than 20 (average of all checkpoints, −5.6% at 20 against −6.8% at 5). Snow, cathedral and neon street are level or slightly brighter at 5; desert, moor and ruined street are 2 to 5 points darker.
* 5 is also less even from clip to clip in some scenes: the ruined street dips to −14.9% at clip 15 and the marina to −14.2% at clip 10, where 20 stays within a few points.

**Keystone only (no attention)**

| Scene | Clip 5 | Clip 10 | Clip 15 | Clip 20 |
|---|---|---|---|---|
| Desert road | −5.9% | −8.7% | −8.4% | −11.3% |
| Snow | −9.1% | −8.6% | −7.1% | −11.9% |
| Marina | −12.9% | −14.1% | −14.4% | −15.9% |
| Supermarket | −6.6% | −11.4% | −20.5% | −26.4% |
| Cathedral | −3.7% | −4.9% | +0.8% | +1.5% |
| Neon street | +2.9% | −0.6% | −4.1% | −1.5% |
| Misty moor | −11.2% | −17.9% | −16.4% | −7.2% |
| Ruined street | −6.5% | −18.7% | −15.8% | −8.7% |
| Subway platform | −6.8% | −12.0% | −10.8% | −13.2% |

* Without the attention, five of the nine scenes darken clearly: the supermarket slides the whole way to −26.4%, the marina to −15.9%, the subway to −13.2%, and the moor and the ruined street dip to about −18% mid-chain.
* The cathedral and the neon street barely move with or without it. Both are dark scenes lit by their own lights (torches, signs).

**Averages over the nine scenes** (all four checkpoints)

| Balance | Average | Average at clip 20 | Worst checkpoint |
|---|---|---|---|
| 20 | −5.6% | −6.1% | −9.7% |
| 10 | −5.8% | −5.9% | −10.6% |
| 5 | −6.8% | −7.2% | −14.9% |
| Keystone only | −9.7% | −10.5% | −26.4% |

### Every clip

The tables above only look at clips 5, 10, 15 and 20. This is the same whole-frame measurement for every clip, on all ten scenes (the beach included).

![Brightness against clip 1 for every clip, ten scenes, four settings](media/brightness_every_clip.png)

* Thin lines are single scenes, bold lines are the average of the ten, and the thin vertical bars are the spread between scenes (±1 standard deviation).

| Balance | Average of clips 2–20 | Average at clip 20 |
|---|---|---|
| 20 | −6.2% | −6.6% |
| 10 | −6.4% | −6.4% |
| 5 | −7.0% | −7.7% |
| Keystone only | −9.7% | −11.4% |

* Same picture as the checkpoints: 20 and 10 run together, 5 sits a little lower, and keystone only keeps sinking and spreads out far more between scenes (±8.2 at clip 20, against about ±2.8 with attention).
* The ruined street's clip 2 is −37% to −44% at every setting, attention or not. It is a different shot, not a brightness drift.
* The numbers are in [data/brightness_every_clip.json](data/brightness_every_clip.json).

### Cuts at the end of the context

Each clip opens with 39 frames held from the clip before. A hard cut was counted when one frame-to-frame change in the frames around that handover was at least 1.6 times the changes around it. They are the X marks on the chart above.

| Balance | Cuts in 190 joins |
|---|---|
| 20 | 2 (neon street clip 20, misty moor clip 20) |
| 10 | 0 |
| 5 | 2 (neon street clips 10 and 12) |
| Keystone only | 0 |

* 4 cuts in 760 joins. Hard cuts at the handover are rare at every setting.

### Is the keystone taking over?

Hard cuts miss a clip that gets pulled toward the keystone without a clean cut, so every clip was also compared with the keystone itself (clip 1, frame 0).

* Frames were shrunk to 68×120 grayscale and scored with a correlation, so overall brightness doesn't count: 1 is the same picture, 0 is nothing alike.
* "Likeness" is the average over frames 70, 100, 130, 160 and 190 of the clip.
* A "snap" is a clip whose likeness jumps up by 0.15 or more from just before the end of the context (frames 30, 34) to just after it (frames 46, 50).

![How much each clip looks like the keystone, and the snaps toward it at the end of the context](media/keystone_influence_every_clip.png)

| Balance | Average likeness | Snaps in 190 clips | In the neon street | In the other nine scenes |
|---|---|---|---|---|
| 20 | 0.63 | 7 | 5 of 19 | 2 of 171 |
| 10 | 0.62 | 8 | 6 of 19 | 2 of 171 |
| 5 | 0.61 | 4 | 4 of 19 | 0 of 171 |
| Keystone only | 0.53 | 3 | 0 of 19 | 3 of 171 |

* With attention on, clips look more like the keystone than keystone-only clips in all ten scenes. 20, 10 and 5 are almost level: it is turning attention on that makes the difference, not the balance number.
* Keystone-only chains drift away from the keystone as they go. The desert falls from 0.65 at clip 2 to 0.46 at clip 20; with attention it stays near 0.72.
* Snaps are rare overall (2% to 4% of clips), but they are not spread evenly. 15 of the 22 are in the neon street, where about one clip in four snaps with attention on and none do without it.
* In the other nine scenes attention doesn't raise the count (2, 2 and 0 against 3 for keystone only).
* Lowering the balance from 20 to 10 doesn't reduce the snaps. 5 is the first setting with fewer, and the neon street still snaps four times there.
* The numbers (likeness ×100 before the handover, after it, and late in the clip) are in [data/keystone_likeness_every_clip.json](data/keystone_likeness_every_clip.json).

## What this says about the default

* 20 is more than the brightness hold needs. 10 holds just as well: as flat as 20 on the beach, and level with it on the nine other scenes (−5.8% against −5.6% on average).
* 5 still holds, but it starts to cost something: about a point darker on average, two scenes dip mid-chain (−14.9% and −14.2%) where 10 and 20 stay within a few points, and on the beach it wobbles more from clip to clip. Below 5 the beach slips (3 reaches −17%; 4 still holds at −11.4% at clip 20).
* So on these numbers 10 is a safe new default: half the balance with no measurable loss of the brightness hold, and a margin above the point where it starts to give.
* What the numbers don't show is a gain from going to 10. The keystone's pull is the same at 10 as at 20 (likeness 0.62 against 0.63, 8 snaps against 7), and the neon street snaps just as often. 10 costs nothing, but it doesn't fix that scene either.

### Limits

* Numbers only. Nobody has compared the clips by eye yet for the things 20 was suspected of (stiff hair, the scenery pulling back to clip 1's view), which is the reason for lowering it in the first place.
* Ten scenes with ten seeds, characters and sets of prompts, and every setting of a scene shares its seed. The findings that show up across all ten (attention holds brightness, 10 holds as well as 20, attention keeps clips closer to the keystone) are not seed luck.
* The neon street result is one scene on one seed. 15 of the 22 snaps come from it, so it isn't clear whether it is the scene (dark, self-lit, a hologram character) or that seed. For the same reason the small gaps in the snap counts (7 against 8, 4 against 7) could be luck.
* The likeness score compares small grayscale frames. It can't tell a clip that was pulled back to the keystone from a shot that naturally came back to a similar view, and it only catches sudden snaps at the handover, not a slow pull over a whole clip. The 0.15 line is a choice; moving it changes the counts.
* The whole-frame number moves with what is in the shot (a turn, a different stretch of scenery), so single checkpoints a few points apart don't mean much; the averages and the trend over the chain do.
