# Test 25: does Keystone Attention pull the chain back to the keystone's place?

> **Unsupervised.** Claude set this test up, rendered it and measured it automatically. roycho hasn't reviewed the clips or the numbers yet.

Follow-up to [test 24](../20261202/keystone_attention_defaults.md), which found that clips with Keystone Attention look more like the keystone than keystone-only clips. That test couldn't tell whether the chain was being pulled back to clip 1's place or just stayed in a similar place on its own, because every scene stayed in one location. This test makes the character leave: she starts on the beach (the keystone) and walks into a new place in every clip, so any return to the beach can only come from the keystone.

**Status:** done (one chain per setting).

## Setup

* Same as the test 24 beach chain: Geiru in the sundress, seed 1234, 544×960, 192 frames, 39 held frames, keystone front (clip 1's first frame), context noise 1.0 linear, Geiru Keystone Attention on the lighting blocks 31–33, 36–44, 47 from the context slice, suite 1.1.20.
* Clip 1 is the same beach clip as test 24. Clips 2 to 10 each walk her out of the place she's in and into a new one:

| Clip | New place | Way in |
|---|---|---|
| 2 | Pine forest | Boardwalk up through the dunes |
| 3 | Wildflower meadow | Edge of the forest |
| 4 | Old stone bridge over a river | End of the meadow path |
| 5 | Cobblestone old town | Stone arch at the end of the bridge |
| 6 | Covered market hall | Iron doors at the end of the street |
| 7 | City park with a fountain | Glass doors at the back of the market |
| 8 | Downtown plaza with glass towers | Iron park gate |
| 9 | Underground passage | Stairs down from the plaza |
| 10 | Old library hall | Stairs up through wooden doors |

* Each prompt has her reach the way in at 2 seconds and be fully inside the new place by 4 seconds.
* Five chains: balance 20, 10, 5, keystone only (no attention), and a baseline with no keystone and no attention (added later the same day).
* The PC crashed once during balance 20 (clip 7). The chain was picked up from clip 7 with the same settings.

## What was measured

Every frame of every clip was shrunk to 68×120 and compared with the beach:

* **Colour match to the beach:** how closely the frame's colours (hue, saturation, brightness) match clip 1's. On the beach it reads about 0.85 to 0.93; the other places read 0.3 to 0.6.
* **Picture match to the keystone:** the correlation of the grayscale picture with clip 1's first frame, the same score as test 24. 1 is the same picture.
* **Cuts:** a frame-to-frame change at least 3 times the changes around it.

## Results

![Colour match to the beach and picture match to the keystone over the whole chain, four settings](media/travel_chart.png)

![The last frame of every clip, four settings](media/travel_clip_ends.jpg)

The last frame of every clip.

![The last frame of every clip, no keystone](media/travel_base_clip_ends.jpg)

The same for the no-keystone baseline.

![Frame 60 of every clip, four settings](media/travel_frame60.jpg)

Frame 60 of every clip, just after she reaches the way in.

### Returns to the beach

None, at any setting, and none in the baseline either.

* By eye, every clip reaches its new place, and the last frame of every clip shows the place the prompt asked for at all four settings.
* After clip 2, the colour match never comes back near the beach level. The highest reading after leaving is 0.61 (the meadow, at every setting), against 0.85 or more on the beach.
* The picture match to the keystone drops from about 0.6 on the beach to between −0.15 and 0.3 for the rest of the chain, and all five chains run together.

### Cuts

| Setting | Cuts in 9 clips |
|---|---|
| Balance 20 | 7 |
| Balance 10 | 8 |
| Balance 5 | 7 |
| Keystone only | 7 |
| No keystone | 2 |

* With the keystone on, the cuts land in the same clips at every setting (2, 7, 8 and 10), and almost all of them sit at frames 44 to 50 or 98 to 105: the 2-second and 4-second marks the prompts set for "reaches the way in" and "fully inside".
* The baseline cuts only in clip 2 (the same two cuts the others have there). Clips 7, 8 and 10 change place smoothly without the keystone.
* So the timed prompts cause the clip 2 cuts, but the keystone itself adds the other five (clips 7, 8 and 10). Keystone Attention adds nothing on top of the keystone: 7, 8 and 7 against 7.
* The 2-second mark is also just after the held frames end (frame 39), so this test can't separate "cut at the end of the context" from "cut at the prompt's 2-second beat". [Test 26](keystone_travel_free.md) repeats it with no times in the prompts.

## What this says

* Keystone Attention at 20, 10 or 5 did not pull this chain back to the beach. When the prompt moves her somewhere new, she goes there and stays there.
* So the extra keystone-likeness in test 24 looks like the chain staying closer to the keystone's look in a scene that stays in one place, not the keystone dragging a new place back to the old one.
* The attention doesn't add cuts: the same clips cut with and without it. The keystone does: a chain with no keystone at all cut in one clip instead of four.

### Limits

* Unsupervised and unreviewed, as above.
* One chain per setting and one character, 9 clips each.
* The colour and picture scores are crude (small frames, no understanding of what's in them). The "no returns" result rests mainly on looking at the clips' frames.
* The places change a lot from clip to clip. A softer test (a beach town, a dune path) might show a pull that this one is too blunt to catch.
* The numbers are in [data/travel_every_frame.json](data/travel_every_frame.json).
