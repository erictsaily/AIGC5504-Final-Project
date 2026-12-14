# AIGC5504-Final-Project

Generating new Pokémon with a GAN and with Stable Diffusion + LoRA (AIGC 5504, Group 2).

**New here? Start with `Gan_simple_v4.ipynb` and `comparison.ipynb`.** Each is a short proof of concept, under 100 lines of code.

| File | What it is |
|---|---|
| `dataset/` | Pokémon artwork and types |
| `diffusion.ipynb` | Stable Diffusion v1.5 fine-tuned with LoRA; weights in `pokemon_lora/` |
| `Gan_simple_v4.ipynb` | **Start here for the GAN.** The same recipe as `gan.ipynb` in 92 lines, trained for 60 minutes (FID 48.3) |
| `gan.ipynb` | Full conditional GAN (Projected GAN, "GAN v3"), trained for 120 minutes (best FID 44.3); produced the GAN results in our deck and report. Weights in `pokemon_gan/` |
| `comparison.ipynb` | The comparison, in 77 lines: both GANs and Stable Diffusion with and without the LoRA draw the same 180 type cards, scored on FID, KID, variety, near-copies and type match |

The GAN and comparison notebooks run on Kaggle with a T4 GPU and Internet on; the first cell of each says how to run it.
