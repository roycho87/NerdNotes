# NerdNotes

**roycho's lab notebook for MiniMax H3 long-video experiments.**

Why do long H3 videos fall apart, and how do you stop it? These are the dated notes from working that out: the setup, prompts, settings and results for every test, side-by-sides, and the experiments that didn't work alongside the ones that did. The nodes that came out of it are in the **[Geiru Context Suite](https://github.com/roycho87/geiru_context_suite)**.

![The 50-clip beach test with degradation protection: clips 1, 10, 20, 30, 40 and 50](20261105/media/beach50_nolora_clips_1-50.png)

*50 clips (about 5 minutes 20 seconds stitched) of one continuous beach scene with degradation protection on: clips 1, 10, 20, 30, 40 and 50.*

The pink-haired clown is the test subject. She's in almost every test on purpose: the same face, hair and dress in every clip makes drift easy to spot.

## Start here

**[Frame 0 conclusions](20261101/frame0_conclusions.md)** is the summary of what's been found so far. In short:

1. **Frame 0 matters most.** H3 leans hardest on a clip's first frame. In a chain, each clip's frame 0 comes from partway through the clip before, so it carries all the drift so far and passes it forward.
2. **The keystone fixes that.** Locking clip 1's clean first frame into every shot pulls each one back toward the start, so the drift can't stack up.
3. **The capstone helps more, but only late.** Adding clip 1's last frame to the back cuts drift further, but locked from the start it drags her pose. Late Lock brings it in for just the last steps.
4. **Context noise works best at linear, strength 1** (ethanfel's idea).
5. **Scene changes reset drift on their own,** so protection is a switch: on for long single-scene stretches, off around cuts.
6. **It holds over long chains.** 50 clips stay clean where a plain chain falls apart. What's left is a small, steady darkening that stops a little below clip 1.
7. **The Anti-Burn LoRA** (Imagineer13) has a positive impact on colour on its own, but on top of degradation protection it made no visible difference, on a still scene or over 50 clips of a moving one. The earlier colour gain couldn't be replicated (suspected cause: double compression of one of the initial side-by-sides). Geiru Protection LoRA is now [experimental](https://github.com/roycho87/Geiru-Protection-LoRa-Experimental).
8. **Hybrid Windows held for two minutes** in one render, with no visible degradation. At full steps it's not as good as the continuation nodes at preventing degradation ([test 15](20261106/talking_clown_hybrid_16win.md): no visible change, but a slow measured darkening), and that isn't its purpose: it's for fast, seamless motion.
9. **Your speed (turbo) LoRA matters:** protection that works with one turbo may not with another.

## All the notes

| Date | Page | What's in it |
|---|---|---|
| 2026-10-31 | [Long-video experiments](20261031/h3_long_video_experiments.md) | What worked and what didn't for long H3 videos, before the frame 0 work. |
| 2026-11-01 | [Frame 0 conclusions](20261101/frame0_conclusions.md) | The running summary, sections 1–11: frame 0, keystone, capstone, context noise, the 50-clip beach benchmark and the context noise sweep. |
| 2026-11-01 | [Frame 0 influence test](20261101/frame0_influence_test.md) | The test plan: the frame 0 grid, chains and the later held-frame tests. |
| 2026-11-02 | [How latents work, and where degradation comes from](20261102/h3_latents_and_degradation.md) | What an H3 latent is, and why chaining clips makes quality drift. |
| 2026-11-04 | [Anti-Burn LoRA results](20261104/antiburn_results.md) | Burn and colour with and without the LoRA (tests 11 and 12). |
| 2026-11-04 | [Hybrid Windows: 2 minutes in one render](20261104/hybrid_windows_2min.md) | A 16-window, 2-minute roller coaster ride, and the prompt fixes that made the joins hold. |
| 2026-11-04 | [Test 13: LoRA strength on a still scene](20261104/static_chair_lora_test.md) | No LoRA, 0.2, 0.4 and 0.6 over 30 clips. |
| 2026-11-05 | [Test 14: LoRA strength on a moving scene](20261105/beach_lora_strength_test.md) | The same four strengths over 50 clips of the beach: no visible difference. |
| 2026-11-06 | [Test 15: a talking clown in 16 Hybrid Windows](20261106/talking_clown_hybrid_16win.md) | 2 minutes of talking at full steps: no visible degradation, a slow measured darkening, and the prompting fixes. |
| 2026-11-07 | [Test 16: every combination of the three protections](20261107/beach30_protection_combos.md) | Eight 30-clip beach chains, every combination of keystone + capstone, the protection LoRA and context noise. Keystone + capstone does almost all the work: it halves the colour drift and darkening; the others only trim fine grain. |
| 2026-11-07 | [Test 17: the protections again on a forest trail](20261107/forest30_protection_combos.md) | Context only and the four keystone runs, new scene and seed. Same result as test 16: keystone + capstone stops the drift; context noise and the LoRA add little or nothing visible on top. |
| 2026-11-08 | [Related research: matlowai's h3-long-video-research](community_cc_by_sa/matlowai_h3_long_video_research.md) | Dylan (matlowai) measured the suite on 2-minute chains: keystone + capstone holds (even every 3rd clip), the LoRA, context noise and Late Lock add nothing, and the audio drone comes from the audio carry. |
| 2026-11-08 | [Test 18: making the audio hold up down a chain](20261108/audio_hold_diagnostic.md) | Audio tests with the held audio on. Clip lengths that aren't multiples of 3 make the sound build up; re-encoding the held audio stops the build-up, but speech still degrades. |
| 2026-11-08 | [Split unsample for continuations (TrentHunter82)](20261108/community/TrentHunter82_split_unsample.md) | Trent re-develops the held overlap from a half-unsampled copy of it. In a 4-clip plain chain it roughly halved the saturation drift and kept the edge detail; context noise gave no gain there. One seed, not yet tested with keystone + capstone. |
| 2026-11-13 | [Carry Attention: read the carried frames less (ckinpdx)](20261113/community/ckinpdx_carry_attention.md) | ckinpdx turns down H3's attention on the carried frames and up on the reference pictures. In his 32 s test a bias of -2 held the joins with a slight bake; -3 broke them. Geiru Attention Balance brings it to noise-mask chains (see test 19). |
| 2026-11-13 | [Test 19: attention on the carried frames and the keystone](20261113/attention_sweep.md) | Turning the carry down alone didn't slow the darkening. Geiru Keystone Balance, which moves attention from the carry to the keystone without touching the prompt or audio, did: clip 10 at −6.9% with balance 20, against −28.0% with nothing and −21.8% for keystone alone. Black and white test keystones did nothing (the balance only multiplies attention a frame already gets); a brightened copy of clip 1's frame lifts clip 2 by +18%, and the block sweep with it found brightness in 13 blocks (31–33, 36–44, 47). Balance 20 on just those holds about −9% for all 30 clips (average −8.8% over clips 11–30, against −16.7% for keystone + capstone), so keystone + balance replaces keystone + capstone as the default. Context noise smooths the joins; balance + context noise is next. |
| 2026-11-15 | [Colour hold and dance chain tests (TrentHunter82 / Flipping Sigmas)](community_cc_by_sa/TrentHunter82_colour_hold_and_dance_chain.md) | Trent's 16 full-length runs took a 10-clip chain's colour creep from +50 to +3.5: Reference-to-Video, the Clip Refiner, a first-frame pin (keystone), no timestamps inside a shot, "at the same distance" in the camera sentence, and a colour match at each join. Flip sigmas (noise worked out backwards) and context noise gave no clear gain. Plus a dance chain driven frame by frame by a skeleton video through Guide Latents. |
| 2026-11-15 | [Test 20: Keystone Attention's cost to motion, and Hybrid Windows](20261115/keystone_attention_motion_and_hybrid.md) | Keystone Balance is now Geiru Keystone Attention, released in the suite. With it on, hair moves less; no single block causes it, the stiffness tracks the brightness hold. On a jumping jacks chain the motion cost was small (about 10% less hair motion for −8.7% instead of −12.8% by clip 5). Taking from the whole pie and the attention on the motion blocks (0-19) made no difference. Hybrid Windows now uses about half the GPU memory with identical output, and has Keystone Attention built in. |
| 2026-11-16 | [How fblissjr adapted NerdNotes and the suite (ComfyUI-h3-explorations)](20261116/community/fblissjr_h3_explorations_adaptations.md) | fblissjr's clean-room adaptations: a context noise taper that locks the VAE's chunk overlap at the seam, audio attention kept to blocks 0–29 (30–49 collapsed his picture; his brightness telemetry matches blocks 38–43), a frame 0 anchor released after a third of the steps so moving cameras aren't pulled back, and a 5.9× faster attention balance. He skipped carried audio (+17.6 dB runaway in his pipeline). |
| 2026-11-19 | [Test 21: which blocks carry each picture property](20261119/block_map.md) | The block map: brightness, saturation, warmth, contrast, sharpness and blur, each with its own test keystone and a same-block control. 0–29 does nothing for any of them, 30–39 carries most, 40–49 less; blocks only work together, and 37 and 44 are in every finished set. Some blocks work against sharpness (dropping 48, 49, 38 and 31 gives 139%). Also corrects test 19's numbers, which read 3 to 4 points high. |
| 2026-11-23 | [Test 22: Block Step Echo](20261123/block_step_echo.md) | Blocks 0–29 see the clean held frames, blocks 30–49 see the "echo" (what those frames looked like inside the model at the same step when the clip before was made), with their noise label switched to match and the same noise on the overlap. First moving run: it cuts at the seam right after the held frames. Shelved for now. |
| 2026-11-23 | [Test 23: Context Attention](20261123/context_attention.md) | Turns the attention on the held frames up (or down, no limit) on only the degradation blocks from the block map: brightness, contrast and sharpness. Starting at double on 31–42, 44, 47. No results yet. |
| 2026-11-26 | [A 30-clip chain with one long pass 2 in context windows (TrentHunter82 / Flipping Sigmas)](community_cc_by_sa/TrentHunter82_long_pass2_context_windows.md) | Trent runs pass 1 clip by clip, then one long pass 2 at 1920×1088 over the whole joined video in kijai's H3 context windows (141 / 39, sigma 0.75, 2 steps), with the pass 1 sound pinned under a mask of 0. Each clip join lands inside a window overlap and gets blended: joins over 1.6× went from 23 of 29 to 0, colour unchanged, and the audio pin keeps the lip sync. kijai's sequential windows alone ran from day to night with no anchor. |
| 2026-12-02 | [Test 24: how low can Keystone Attention go?](20261202/keystone_attention_defaults.md) | 20-clip chains on 10 scenes with 10 characters. Balance 20 is more than the brightness hold needs. 10 holds just as well: as flat as 20 on the beach and level with it on the nine other scenes (−5.8% against −5.6% on average; −9.7% with keystone only). 5 still holds but is about a point darker and dips mid-chain in two scenes; 3 slips on the beach. 10 looks like a safe new default, but it doesn't reduce the keystone's pull: clips snap toward the keystone at the end of the context about as often at 10 as at 20, nearly all of it in one scene (the neon street). Numbers only so far, not judged by eye. |
| 2026-12-03 | [Test 25: does Keystone Attention pull the chain back to the keystone's place?](20261203/keystone_travel.md) | **Unsupervised, not yet reviewed by roycho.** She starts on the beach and walks into a new place every clip (forest, meadow, bridge, old town, market, park, plaza, passage, library), with the scene change timed in the prompts, at balance 20, 10, 5, keystone only and no keystone. No returns to the beach in any chain. Cuts: 7, 8, 7 and 7 with the keystone, 2 without it; the prompts' 2 s beat causes the clip 2 cuts and the keystone adds the rest. The attention adds none. |
| 2026-12-03 | [Test 26: the travel test with no timing in the prompts](20261203/keystone_travel_free.md) | **Unsupervised, not yet reviewed by roycho.** Same as test 25 with no times in the prompts. Still no returns to the beach. Cuts halve: 3, 3, 3 and 4 with the keystone, 1 without. The keystone adds cuts when she changes place; the attention doesn't. |
| | [Next tests](20261104/next_tests.md) | What's coming up. |

**From the community:** [Imagineer13 on how the Anti-Burn LoRA was made](community_cc_by_sa/Imagineer13_H3_antiburn_notes.md) · [NikoDemon80's drift notes](community_cc_by_sa/NikoDemon80_H3_drift_notes.md) · [Dylan (matlowai)'s long-video research](community_cc_by_sa/matlowai_h3_long_video_research.md) · [TrentHunter82's split unsample test](20261108/community/TrentHunter82_split_unsample.md) · [ckinpdx's Carry Attention](20261113/community/ckinpdx_carry_attention.md) · [TrentHunter82's colour hold and dance chain tests](community_cc_by_sa/TrentHunter82_colour_hold_and_dance_chain.md) · [fblissjr's adaptations](20261116/community/fblissjr_h3_explorations_adaptations.md) · [TrentHunter82's long pass 2 in context windows](community_cc_by_sa/TrentHunter82_long_pass2_context_windows.md)

## Credits

This builds on a lot of other people's work: seitanism and NikoDemon80 (H3 Motion Context), ethanfel / Lumifel (context noise), drozbay (masked extension), kijai (H3 support and context windows), JalenBrunson (HybridWindows), TrentHunter82 (the degrade node), ckinpdx (Carry Attention), Imagineer13 (the Anti-Burn LoRA), and everyone on the Banodoco Discord and r/StableDiffusion who tested and argued. Full credits are in the [Geiru Context Suite README](https://github.com/roycho87/geiru_context_suite#credits).

## Contributing

Found something, ran a test, or wrote up your own results? Open an [issue](https://github.com/roycho87/NerdNotes/issues).

**If you want your contribution protected by the CC BY-SA 4.0 license, to keep it open source, you must say so in your issue,** and I'll add it to the protected folder, [`community_cc_by_sa/`](community_cc_by_sa/). Anyone who reuses a protected contribution must credit its contributor as well as NerdNotes. Otherwise it goes into a community folder that isn't covered by the license (like [`20261102/community/`](20261102/community/)). The protection applies once the contribution is filed as a file in `community_cc_by_sa/`.

## License

NerdNotes is licensed under [CC BY-SA 4.0](LICENSE): share and adapt anything here, as long as you credit roycho / NerdNotes with a link back and share what you make under the same license. Contributions in `community_cc_by_sa/` are under the same license, and reusing them requires crediting their contributor too. The other community folders aren't covered. Details in [NOTICE.md](NOTICE.md).

**Projects that credit NerdNotes:**

* [fblissjr/ComfyUI-h3-explorations](https://github.com/fblissjr/ComfyUI-h3-explorations/commit/4040e4dc50d1f7104a475d3f2a04a201b2981669) credits NerdNotes (CC BY-SA 4.0) in `docs/wiki/upstream/periphery.md`. What he took and how he adapted it: [summary](20261116/community/fblissjr_h3_explorations_adaptations.md).
