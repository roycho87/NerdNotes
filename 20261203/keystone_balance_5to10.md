# Test 27: Keystone Attention balance between 5 and 10

> **Unsupervised.** Claude set this test up, rendered it and measured it automatically. roycho hasn't reviewed the clips or the numbers yet.

Follow-up to [test 24](../20261202/keystone_attention_defaults.md), which found 10 holds brightness about as well as 20, 5 a little worse, and 3 clearly worse on the beach. Before lowering the default, this fills in 6, 7, 8 and 9 on three scenes to see whether there's a lower setting that still holds.

**Status:** done (one 20-clip chain per scene and setting).

**Decision (roycho, Dec 4 2026):** the default balance is now **10** (was 20), in Geiru Keystone Attention and Geiru Hybrid Windows (suite 1.1.27), in all the suite's example workflows, and in H3 Latent 0 Attention on the MultiRef fork.

## Setup

* Same as test 24: keystone front, context noise 1.0 linear, Geiru Keystone Attention on the lighting blocks 31–33, 36–44, 47 from the context slice, Sage attention, 544×960, 192 frames, 39 held frames, suite 1.1.20.
* Three of the test 24 scenes, each with its own character and seed: the beach (Geiru), the snow road (brown hair, blue top) and the cathedral (brunette in a cream dress).
* New chains at balance 6, 7, 8 and 9 (the beach already had 7 from test 24). Balance 20, 10, 5 and keystone only are the test 24 chains.
* The PC crashed twice during the renders. Each chain was picked up from the clip where it stopped, with the same settings.

## What was measured

* Whole-frame brightness of frames 166–178 of every clip, against the same frames of clip 1, as a percentage. Also the four corners (34×60 of a 136×240 frame each).
* All eight settings were measured again here with the same method, so the numbers compare with each other. They differ a little from test 24's, which used a different frame size.

## Results

![Brightness against clip 1 for every clip and every balance from 5 to 20, plus keystone only](media/balance_5to20_chart.png)

| Balance | Average of clips 2–20 | Clip 20 | Beach | Snow | Cathedral |
|---|---|---|---|---|---|
| 20 | −7.3% | −7.5% | −10.7% | −6.4% | −4.9% |
| 10 | −7.7% | −7.7% | −11.4% | −6.6% | −5.2% |
| 9 | −8.0% | −7.5% | −11.3% | −7.1% | −5.6% |
| 8 | −7.7% | −7.2% | −11.4% | −6.1% | −5.5% |
| 7 | −7.9% | −7.5% | −11.9% | −6.5% | −5.2% |
| 6 | −7.7% | −8.4% | −11.9% | −6.1% | −5.3% |
| 5 | −7.7% | −7.5% | −12.2% | −6.7% | −4.2% |
| Keystone only | −9.6% | −11.1% | −17.1% | −8.5% | −3.1% |

(Scene columns are the average of clips 2–20.)

![The keystone and clip 20 at every setting, three scenes](media/balance_5to20_clip20.jpg)

The keystone (clip 1, frame 0, decoded) on the left, then frame 172 of clip 20 at every setting.

* Everything from 20 down to 5 lands within about 0.7 points of each other on the three-scene average (−7.3% to −8.0%). That's inside the clip-to-clip noise; there's no step where the hold gives way.
* The beach is the one scene with a trend: it slips about 1.5 points from 20 to 5 (−10.7% to −12.2%), a little at each step. With keystone only it's −17.1%.
* Snow and cathedral are flat across 5–20.
* The cathedral is the odd one out with keystone only: −3.1%, brighter than with attention. Its candlelit, warm scene doesn't darken the way the others do, so the attention has little to hold there.
* Corners tell the same story (all of 5–20 between −9.8% and −10.9% on average; numbers in the data file).

## What this says about the default

* On these three scenes any value from 5 to 10 holds brightness about as well as 20.
* Together with test 24 (5 a little worse across ten scenes, 3 and 4 clearly worse on the beach), 10 still looks like the safe default with a margin; going lower than about 7 starts to eat into that margin on the scene that drifts the most (the beach).
* Default changed to 10 (see the decision at the top).
* Brightness only. Nobody has compared these by eye for anything else the balance changes.

### Limits

* Unsupervised and unreviewed, as above.
* Three scenes, one seed each. Differences under a point or so between settings are noise.
* Each chain was measured at one point per clip (frames 166–178).
* The numbers are in [data/balance_5to20.json](data/balance_5to20.json).
