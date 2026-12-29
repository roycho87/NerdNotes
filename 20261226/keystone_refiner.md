# Test 30: refining each clip's own frame 0 as the keystone

> **Run by Claude with roycho directing it.** Refining the keystone works on a single frame. Over a chain it doesn't replace clip 1's frame: with no anchor the clips keep getting darker, 32% darker than clip 1 by clip 16. Matching it to clip 1 didn't fix that.

## Conclusion (roycho)

Refining the keystone seems possible. But without an anchor to keep the brightness at a steady level, refined keystones don't seem able to prevent the darkening. Matching the refined keystone to clip 1 didn't work either. Matching the colour and brightness made the picture fall apart, and matching just the brightness wasn't enough to stop the darkening.

We need to find some way to keep an anchor while refining the keystone, and we haven't figured that out yet.

## The question

Geiru Keystone puts clip 1's first frame into frame 0 of every later clip while it samples, then puts the real frame back. That slows degradation, but it's a frame from another clip, so a clip can get pulled toward clip 1's framing and background.

roycho's idea: skip clip 1. Take the frame 0 each clip already carries over from the clip before it, refine it with the MiniMax H3 image model, and use that as the keystone. It would match the shot it's in, and it would be refreshed every clip, so the point is to prevent the wear rather than repair it. As with the normal keystone, the real frame 0 goes back in after sampling, so the refined one never ends up in the video.

## How it was tested

1. Make clip 1.
2. For each clip after that, take its context frame 0 and refine it, using the prompt of the clip that frame came from and the same reference picture.
3. Put the refined latent into Geiru Keystone in place of clip 1's. The node itself doesn't change.
4. Sample the clip as normal, with Keystone Attention at 10 and context noise at 1.
5. Do that for up to 20 clips at denoise 0.2, and see how it looks before trying anything higher.

The comparison is the same chain with the normal clip 1 keystone: same seed and prompts. One setting is different: its context noise was 0.8, not 1.

## Setup for the frame tests

- **Frame:** the context frame 0 of clip 2 on the beach chain (frame 153 of clip 1), 544 × 960.
- **Model:** MiniMax H3 Image (pruned, int8), with its own VAE.
- **Sampler:** Alex240z's [Self-Refining Sampler+](https://github.com/Alex240z/ComfyUI-SelfRefiningSamplerPlus) on its default curves, over er_sde / beta57, 6 steps, seed 1234.
- **Denoise:** 0.2, 0.4 and 0.6.

## Single-frame results

### At the clip's own size (544 × 960)

![Refined at 544 x 960](media/refine_native_size.jpg)

It distorts at every strength: the mouth and teeth get mangled, the hair gets ghost edges, and the flowers on the dress smear. It gets worse as the denoise goes up. The image model is tuned for about 2048 × 2048, so half a megapixel is far below what it's made for.

### Scaled up first (1360 × 2400), then back down

The frame was scaled up 2.5×, which is the largest size under 4 MP that keeps the exact shape in steps the latent allows. It was refined there and brought back to 544 × 960 in two ways.

![Refined at 1360 x 2400, then shrunk two ways](media/refine_4mp_side_by_side.jpg)

![The face up close](media/refine_4mp_face_closeup.jpg)

- **At full size the refine is clean.** The face, hair and dress hold together at all three strengths. 0.2 stays closest to the original. 0.6 redraws the most, and changes the rocks and the waves.
- **Shrinking the latent doesn't work.** Scaling the latent to 0.4 (area) turns the picture into blocks. An H3 latent can't be resized like a picture.
- **Shrinking the picture and encoding it again mostly works.** The body, dress and background come through, but small specks show up around the mouth, even at 0.2, where the full-size picture is clean. So that damage comes from the shrink and re-encode, not from the refine.
- **1360 wide leaves a faint stripe down the right edge.** That size gives an odd number of latent columns (85), and H3 works in pairs.

### At an even size (1504 × 2656)

1504 × 2656 is 3.99 MP with an even number of latent columns and rows (94 × 166). The shape is off by less than half a pixel at clip size.

![Refined at 1504 x 2656, full size on top, shrunk below](media/refine_1504x2656_side_by_side.jpg)

![The face up close](media/refine_1504x2656_face_closeup.jpg)

- **The stripe is gone.**
- **0.2 looks like the one to use.** It cleans the frame and leaves the picture where it was. 0.4 adds detail and keeps the background nearly the same. 0.6 has the most detail, but it redraws the waves and the dress pattern and adds a cloud. A keystone that redraws the background could pull the clip toward the wrong thing.
- The specks around the mouth in the close-up are still there after the shrink. They're small at normal size.

## Chain results

Each number is the average brightness of the whole clip, as a percent change from clip 1. Clip 1 is the same clip in every chain.

| Keystone | Clip 2 | Clip 5 | Clip 10 | Last clip run |
|---|---|---|---|---|
| Clip 1's frame (normal keystone) | -3% | -8% | -7% | -8% (clip 20) |
| Refined, denoise 0.2 | -2% | -13% | -24% | -32% (clip 16) |
| Refined 0.2 + WAS's brightness match | -4% | -12% | -15% | -15% (clip 10) |
| Refined 0.2 + measured brightness match | -12% | -13% | -9% | -9% (clip 10) |
| Refined 0.6 + colour match | -6% | -11% | -7% | -11% (clip 12) |

![Brightness of each clip against clip 1](media/refiner_chain_brightness.png)

![The same frame of clips 1, 2, 5, 10 and 15 in every chain](media/refiner_chain_frames.jpg)

- **Clip 1's frame:** it gets darker by clip 3, then stays 6 to 10% darker all the way to clip 20. It keeps the most natural look of the five.
- **Refined at 0.2, nothing else:** it never levels off. The colours get harsher, the sky breaks into blocks, and coloured streaks show up on the sand. The 20-clip run was stopped early.
- **With WAS's brightness match:** this shifts the refined keystone's brightness toward clip 1's inside the latent, using an estimate of how bright the latent is. It slows the slide but doesn't stop it. The estimate said the brightness matched while the decoded keystone was still darker.
- **With a measured match:** same idea, but the keystone is decoded just to measure how bright it really is. It still didn't work: every clip is 9 to 15% darker than clip 1, darker than the normal keystone, and the colours and sky still break down. Clip 2 drops right away because its frame has more white foam than clip 1's, so matching the average made it too dark.
- **0.6 with a colour match:** the refined latent's colour and light are matched to clip 1 (AdaIN, the LTX method). It didn't work either: it runs 7 to 12% darker than clip 1 from clip 3 on, no better than the normal keystone, and by clip 10 the sky and rocks look painted, and her hair and face pick up yellow on the way.

So none of the matching worked. All three matched chains are still darker than clip 1, none beats the normal keystone, and the picture breaks down in every one.

Every number is in [keystone_refiner_chains.json](data/keystone_refiner_chains.json).

## The open problem: getting back down to size

The image model needs a big frame and the clip needs a small one, and a plain resize of the latent doesn't work. So every clip's keystone has to be decoded, shrunk as a picture and encoded again. That's one more trip through the VAE for the frame everything else leans on.

A small network that turns a big H3 latent into a small one would skip that. We couldn't find one for H3: the H3 latent resizers we found only go up. It has been done for other models:

- **Wan 2.1 / 2.2:** LBH-123-AI's [Wan latent resizer](https://github.com/LBH-123-AI/Comfyui-Wan-latent-Resizer) goes up and down.
- **SDXL:** Chris Wendler's [latent downscaler](https://github.com/wendlerc/latent_downscaling), with training code (MIT).

roycho's idea for training one is simple. Take pictures of 4 MP or more, encode each one at full size and again at the small size, and train the network to turn the first latent into the second. Single pictures are enough, because the keystone is a single frame. One thing to watch: the small latents it learns from come from the same shrink and encode used now, so it may save the decode without looking any cleaner.

## Limits

- One scene and one seed. The single-frame results and the picture quality are judged by eye.
- The chains have different lengths, and the normal one used context noise 0.8 instead of 1.
- In the chains, the shrunk keystone was encoded with the video VAE. The single frames above used the image model's own VAE.
- 0.6 without a colour match wasn't run as a chain.
- Alex240z's sampler hasn't been compared with a plain sampler here, so its part in any of this isn't known.

## Next

- Find a way to keep clip 1 as the anchor while the keystone is refined.
- Look into training an H3 latent downscaler.

## Credits

- **Alex240z**: the Self-Refining Sampler+, and advice on refining a single frame.
- **WAS (WASasquatch)**: the brightness match (MIT).
- **ethanfel (Lumifel)**: context noise.
- **MiniMax**: the H3 video and image models.
