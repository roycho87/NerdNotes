# Test 30: refining each clip's own frame 0 as the keystone

> **In progress, run by Claude with roycho directing it.** Only single-frame tests so far. No chain has been measured yet, so nothing here says whether this slows degradation.

## The question

Geiru Keystone puts clip 1's first frame into frame 0 of every later clip while it samples, then puts the real frame back. That slows degradation, but it's a frame from another clip, so a clip can get pulled toward clip 1's framing and background.

roycho's idea: skip clip 1. Take the frame 0 each clip already carries over from the clip before it, refine it with the MiniMax H3 image model, and use that as the keystone. It would match the shot it's in, and it would be refreshed every clip, so the point is to prevent the wear rather than repair it. As with the normal keystone, the real frame 0 goes back in after sampling, so the refined one never ends up in the video.

## How it will be tested

1. Make clip 1.
2. For each clip after that, take its context frame 0 and refine it, using the prompt of the clip that frame came from and the same reference picture.
3. Put the refined latent into Geiru Keystone in place of clip 1's. The node itself doesn't change.
4. Sample the clip as normal, with Keystone Attention at 10 and context noise at 1.
5. Do that for 10 clips, then again at a higher denoise.

The comparison is the same chain with the normal clip 1 keystone: same seed, prompts and settings. The chains are on hold until the refined frame looks right.

## Setup for the frame tests

- **Frame:** the context frame 0 of clip 2 on the beach chain (frame 153 of clip 1), 544 × 960.
- **Model:** MiniMax H3 Image (pruned, int8), with its own VAE.
- **Sampler:** Alex240z's [Self-Refining Sampler+](https://github.com/Alex240z/ComfyUI-SelfRefiningSamplerPlus) on its default curves, over er_sde / beta57, 6 steps, seed 1234.
- **Denoise:** 0.2, 0.4 and 0.6.

## Results so far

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
- **1360 wide leaves a faint stripe down the right edge.** A run at 3× (1632 × 2880) doesn't have it. The likely cause is that 1360 gives an odd number of latent columns (85), and H3 works in pairs.

## Limits

- One frame, one scene, one seed, judged by eye.
- Alex240z's sampler hasn't been compared with a plain sampler here, so its part in any of this isn't known.

## Next

- Get the frame back to clip size without damaging the mouth.
- Then run the 10-clip chains against the normal keystone.
- Possible later addition: matching the refined frame's colour to clip 1.

## Credits

- **Alex240z**: the Self-Refining Sampler+, and advice on refining a single frame.
- **ethanfel (Lumifel)**: context noise.
- **MiniMax**: the H3 video and image models.
