# Test 29: Realita's blocks as LoRAs on H3

> Claude is running the downloads and measurements, with roycho supervising.

[SenseNova-Realita](https://huggingface.co/sensenova/SenseNova-Realita-V1.0) is a fine-tune of MiniMax H3 Ref2VA that makes video in small chunks while looking back at what it already made, so it can keep going without context windows. The question: does any of that look-back skill live in particular blocks, and can those blocks be carried over to plain H3 as LoRAs to cut degradation in long chains?

The method is S1LV3RC01N's (silveroxides). He showed that the "hybrid" H3 models only swap one small layer, and that the same thing works as a small LoRA holding the exact difference in that layer. This test does the same with Realita, block by block.

**Status:** in progress. The map, the LoRAs and the first chain tests are done. Next is the attention side (see [Where this goes next](#where-this-goes-next)).

## Plan

1. **Map.** Pull each of the 50 blocks from Realita and from H3 Ref2VA (bf16), one block at a time, and measure how much each part of each block changed (adaln_proj, attention, MLP, norms). Also measure how much of each difference a LoRA of rank 8 to 128 can hold.
2. **LoRAs.** One LoRA per block holding every layer, plus a loader that applies only the blocks and layer types you pick.
3. **Test.** First all 50 blocks at strength 1 on plain H3 Ref2VA against plain H3, on the 20-clip beach chain with no other protection, measuring drift only (brightness against clip 1, by eye). If that drifts less, narrow it down by block ranges and layer types. If it doesn't, try running it closer to how Realita runs (one-way attention on the held frames, or chunked sampling) before giving up.

## Notes so far

* Realita's weights are almost identical to Ref2VA's, and much further from FL2VA's, so Ref2VA is the base it was trained from. All differences here are against Ref2VA.
* Realita stores each block's MLP input weights with the two halves in the opposite order from ComfyUI's H3 files. Once they're swapped back, block 0 changed by about 0.5% (MLP) and 0.7% (attention).

## The map

![How much Realita changed each block](media/realita_block_map.png)

Change against Ref2VA for each layer, as a percentage of the Ref2VA weight (shaded: the lighting blocks Keystone Attention works on). Full numbers in [data/realita_block_map.json](data/realita_block_map.json).

* Realita changed every block a little, not a few blocks a lot. No block stands out.
* **Attention:** about 0.5% almost everywhere, highest in the first blocks (0.7–0.8% in blocks 0–1), lowest around block 44 (0.41%).
* **MLP:** about 0.3–0.4% throughout, with one jump in the last block's output (0.59% in block 49).
* **adaln_proj** (the only layer the hybrid models swap) changed the least, and less with depth: from 0.21% in block 0 to about 0.05% in the 40s.
* **norm2** (the scale on the MLP's input) is the one layer whose change grows in the late blocks: it roughly doubles from block 30 on, right where the lighting blocks are.
* For comparison, FL2VA is about 3% away from Ref2VA in the same layers (checked in blocks 5 and 30), so Realita moved H3 5 to 10 times less than FL2VA differs from it.
* The change isn't rounding noise: a rank 64 LoRA holds 55–75% of each block's difference, which only happens when the difference has structure.

## The LoRAs and the loader

* 50 files, `nina_block_00` to `nina_block_49`, about 50 MB each (2.4 GB in all). Attention, MLP and adaln_proj are rank 128; norms and biases are stored exactly.
* **Geiru Nina Loader Experimental** (experimental pack): picks blocks as ranges (`0-49`, `31-33, 36-44, 47`), turns attention, MLP, adaln and norms on or off, and applies the rest as one LoRA at a set strength.
* All 50 at strength 1 is roughly Realita's weights running H3's way (the whole clip at once), not Realita itself: the rank 128 LoRAs hold most but not all of each difference, and nothing about the chunked sampling comes with them.

## Chain tests

**The question:** can specific blocks be isolated that let H3 look at its own context without darkening, the way Realita does?

**Setup:** the beach run: H3 Ref2VA (pruned, bf16), seed 1234, the [beach_lora50](../20261105/prompts/beach_lora50) prompts, the clown sundress reference, 8 steps (er_sde, beta) with the 8-step Turbo LoRA, Geiru Context with 39 held frames, drop last 17. One other LoRA was on in every run. **No protection:** keystone, Keystone Attention and context noise were all off. Every chain continues from the same clip 1. Most chains are 10 clips; plain H3 and the two best MLP-only ranges went to 20.

**Measured:** brightness, color (saturation) and contrast of frames 166–178 of each clip, against the same frames of clip 1.

![Brightness and color against clip 1, by block range](media/realita_chain_chart.png)

At clip 10, with every layer of the blocks applied:

| Blocks | Brightness | Color |
|---|---|---|
| None (plain H3) | −25.7% | +50.5% |
| 0–16 | −30.9% | +22.8% |
| 17–33 | −21.1% | +30.6% |
| **34–49** | **+2.1%** | **−36.2%** |
| All 50 | −1.5% | −55.0% |

![Plain H3, blocks 0-16, 17-33, 34-49 and all 50, clips 2 to 10](media/realita_blocks_grid.jpg)

* **The effect is in the late blocks.** Blocks 34–49 do about what all 50 do. Blocks 0–16 and 17–33 still darken.
* **It lightens instead of darkening.** With blocks 34–49 the chain ends slightly brighter than clip 1, but the color washes out: plain H3 burns, Nina fades.
* **By layer type** (all 50 blocks, clip 10): MLP only −6.0% brightness, attention only −20.8%, norms only −26.4% (same as plain H3). Most of the effect is in the MLP.

The two best MLP-only ranges, taken to 20 clips:

| | Brightness, clip 20 | Color, clip 20 |
|---|---|---|
| Plain H3 | −26.8% | +56.4% |
| MLP, blocks 38–49 | −9.7% | −20.4% |
| MLP, blocks 42–49 | −13.4% | −28.6% |

![Plain H3, MLP 38-49 and MLP 42-49, clips 4 to 20](media/realita_20clip_grid.jpg)

They hold brightness much better than plain H3, but by eye they get soft, with a grid pattern over the picture, and it's clear by clip 20.

All the runs and numbers are in [data/realita_chain_tests.json](data/realita_chain_tests.json).

## What this says

**roycho's conclusion:** isolating blocks doesn't look like a promising way to let H3 look at its own context without darkening. It does lighten the chain instead of darkening it, which is an interesting result.

## Where this goes next

The likely way to make this work is to get the attention on the context frames to behave more like the way Realita was trained. The hope is that a hybrid Ref2VA model could then make longer videos while looking at its own context frames.

## Limits

* Realita looks back with a cache, one way, in small chunks. H3 makes a whole clip at once. The skill may not carry over.
* LoRAs below full rank only hold part of each difference; the map says how much.
* Chain tests: one scene and one seed, measured at one point per clip. Claude ran and measured them.
* The block-range chains are 10 clips; only plain H3 and the two MLP-only ranges went to 20.
