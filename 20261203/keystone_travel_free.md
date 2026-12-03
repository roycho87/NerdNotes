# Test 26: the travel test with no timing in the prompts

> **Unsupervised.** Claude set this test up, rendered it and measured it automatically. roycho hasn't reviewed the clips or the numbers yet.

Repeat of [test 25](keystone_travel.md) with the timestamps taken out of the prompts. In test 25 the prompts said when she reaches the way in (2 s) and when she's inside the new place (4 s), and the cuts landed on those marks. Here the model picks when she changes place.

**Status:** done (one chain per setting).

## Setup

* Same as test 25: the same beach clip 1 as keystone, seed 1234, same nine places in the same order, same settings (suite 1.1.20, keystone front, context noise 1.0 linear, Keystone Attention on blocks 31–33, 36–44, 47 from the context slice).
* Each prompt keeps the same words for where she's coming from, the way through, the new place and what she does there, with no times: she heads toward the new place, follows the way in and comes out into it.
* Five chains: balance 20, 10, 5, keystone only, and no keystone (no keystone and no attention).

## Results

![Colour match to the beach and picture match to the keystone over the whole chain, five settings](media/travel_free_chart.png)

![The keystone and the last frame of every clip, five settings](media/travel_free_clip_ends.jpg)

The keystone (clip 1, frame 0, decoded) on the left, then the last frame of every clip.

![The keystone and frame 60 of every clip, five settings](media/travel_free_frame60.jpg)

The keystone, then frame 60 of every clip.

### Returns to the beach

None, at any setting. Every clip ends in the place the prompt asked for, in all five chains.

* In clip 2 she now leaves the beach smoothly around frame 50 at every setting, where the timed prompt cut there.
* After clip 2 the colour match stays at 0.62 or below, against 0.85 or more on the beach.
* One difference: in the plaza (clip 8) the colour match runs higher with more attention (about 0.55 at 20, 0.5 at 10, 0.45 at 5, 0.4 for keystone only and no keystone). It's still the plaza by eye, so this reads as the attention holding the keystone's colour and light, which is its job, not as the beach coming back.

### Cuts

| Setting | Cuts in 9 clips | Where |
|---|---|---|
| Balance 20 | 3 | clips 5, 7, 8 |
| Balance 10 | 3 | clips 4, 7, 8 |
| Balance 5 | 3 | clips 5, 7, 8 |
| Keystone only | 4 | clips 5, 7, 8, 10 |
| No keystone | 1 | clip 7 |

* Fewer cuts than with timed prompts at every setting (3 to 4 against 7 to 8 with the keystone, 1 against 2 without).
* The keystone still adds cuts: 3 or 4 with it, 1 without.
* Keystone Attention doesn't add any on top of the keystone (3, 3 and 3 against 4).
* Most cuts sit at frames 39 to 53, just after the held frames end. Two sit at frame 22, inside the held frames (clip 7 at 20 and 5, clip 10 with keystone only). Context noise lets the model redraw the later held frames, so a cut can come before the held frames end:

![Clip 6's last frames, then clip 7's frames 20 to 23 at balance 20](media/travel_free_cut_in_held_frames.jpg)

The last frames of clip 6, then frames 20 to 23 of clip 7 at balance 20: the held market view jumps to the other end of the hall at frame 22.

## What this says

* No return to the beach in either travel test, at any setting. When the prompt moves her somewhere new, the keystone doesn't drag her back.
* Taking the times out of the prompts halves the cuts.
* The keystone itself (keystone front) is what adds cuts when she changes place, with or without times in the prompt. Keystone Attention doesn't add cuts beyond what the keystone already does.
* So for a chain that moves through places, the keystone is the thing to look at for cuts, not the attention balance.

### Limits

* Unsupervised and unreviewed, as above.
* One chain per setting, one character, one seed, 9 clips each. 1 cut against 3 or 4 is a small count.
* The colour and picture scores are crude. The "no returns" result rests mainly on the frames.
* The numbers are in [data/travel_free_every_frame.json](data/travel_free_every_frame.json).
