# Test 29: Realita's blocks as LoRAs on H3

> Claude is running the downloads and measurements, with roycho supervising.

[SenseNova-Realita](https://huggingface.co/sensenova/SenseNova-Realita-V1.0) is a fine-tune of MiniMax H3 Ref2VA that makes video in small chunks while looking back at what it already made, so it can keep going without context windows. The question: does any of that look-back skill live in particular blocks, and can those blocks be carried over to plain H3 as LoRAs to cut degradation in long chains?

The method is S1LV3RC01N's (silveroxides). He showed that the "hybrid" H3 models only swap one small layer, and that the same thing works as a small LoRA holding the exact difference in that layer. This test does the same with Realita, block by block.

**Status:** in progress. Step 1 (the map) is running.

## Plan

1. **Map.** Pull each of the 50 blocks from Realita and from H3 Ref2VA (bf16), one block at a time, and measure how much each part of each block changed (adaln_proj, attention, MLP, norms). Also measure how much of each difference a LoRA of rank 8 to 128 can hold.
2. **LoRAs.** Make one LoRA per block, so any set of blocks can be stacked. The blocks that carry brightness (31–33, 36–44, 47, the ones Keystone Attention works on) stay plain H3 unless a test says otherwise.
3. **Test.** Chains with the LoRAs on H3 Ref2VA against plain H3, measured the usual way (brightness against clip 1, by eye).

## Notes so far

* Realita's weights are almost identical to Ref2VA's, and much further from FL2VA's, so Ref2VA is the base it was trained from. All differences here are against Ref2VA.
* Realita stores each block's MLP input weights with the two halves in the opposite order from ComfyUI's H3 files. Once they're swapped back, block 0 changed by about 0.5% (MLP) and 0.7% (attention).

## Limits

* Realita looks back with a cache, one way, in small chunks. H3 makes a whole clip at once. The skill may not carry over.
* LoRAs below full rank only hold part of each difference; the map says how much.
