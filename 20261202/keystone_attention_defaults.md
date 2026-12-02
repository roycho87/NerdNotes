# Test 24: how low can Keystone Attention go?

Follow-up to [test 19](../20261113/attention_sweep.md) and [test 20](../20261115/keystone_attention_motion_and_hybrid.md). Geiru Keystone Attention ships with balance 20 on the 13 lighting blocks. That looks stronger than it needs to be, and it has a cost (stiffer hair in test 20, and the keystone pulling the scenery back to clip 1's view in test 19). This test looks for the lowest balance that still holds brightness over 20 clips, on 10 scenes with 10 different characters.

**Status:** running. Beach at balance 20 and 10 is done; 5, 3 and keystone only (no attention) are rendering.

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
3. Run the lowest value that held, and 20 for comparison, on the nine other scenes.

### Scenes and characters

All reference pictures are AI-generated. Eight are character sheets (full body turnarounds plus head views); two are single photos, marked below.

| # | Scene | Character | Seed |
|---|---|---|---|
| 1 | Beach (the benchmark) | Geiru: pink-haired clown in a sundress | 1234 |
| 2 | Desert road | Woman with a long blue ponytail, red leather jacket and trousers | 2101 |
| 3 | Snowy street at night | Brunette in a blue top and white shorts | 2102 |
| 4 | Marina | Blonde in a floral dress | 2103 |
| 5 | Supermarket aisle | Man in a black pinstriped suit and fedora, with a moustache | 2104 |
| 6 | Torch-lit cathedral | Woman with wavy auburn hair in a long cream dress | 2105 |
| 7 | Neon street | Woman with long straight black hair in a grey cardigan (a single photo, not a sheet) | 2106 |
| 8 | Misty moor | Undead woman in an olive and purple dress | 2107 |
| 9 | Ruins | Horned monster in a pink dress | 2108 |
| 10 | Subway platform | Old man with a long white beard and a grey flat cap (a single photo, not a sheet) | 2109 |

* Scenes 2 to 10 use the same 20 beats (walk, glance, look up, look back, turn, speed up, slow down, and so on) rewritten for each place, so the motion is comparable between scenes.
* The lighting differs on purpose: daylight, night, snow, firelight, neon and flat white indoor light.

## Results

### Beach

Corner brightness against clip 1, frames 166–178.

| Balance | Clip 5 | Clip 10 | Clip 15 | Clip 20 | Worst clip | Average, clips 11–20 |
|---|---|---|---|---|---|---|
| 20 | −10.3% | −10.1% | −10.7% | −9.3% | −12.0% | −10.4% |
| 10 | −11.6% | −10.4% | −11.2% | −10.1% | −12.6% | −11.1% |
| 5 | | | | | | |
| 3 | | | | | | |
| Keystone only | | | | | | |

* Balance 20 lands where it did in test 19 (about −10%, flat from clip 4 on).
* Balance 10 holds just as flat, under a point darker on average. Halving the balance costs almost nothing here, which fits the attention share levelling off.

### All ten scenes

To come.
