# OmniGen2 Official EmoArt And Artemis Generations

This public repository contains the official-default OmniGen2 generations produced in `/root/autodl-tmp` for:

- `omnigen2_showo_emoart_legacy_val_t2i_official50_1024`
- `omnigen2_artemis_val_t2i_official50_1024`

These runs use the upstream-style official configuration that was used in the local evaluation workflow:

- 50 inference steps
- 1024x1024 resolution
- `text_guidance_scale=4.0`
- `image_guidance_scale=2.0`
- `scheduler=euler`
- `dtype=bf16`
- upstream negative prompt restored

## Layout

- `experiments/showo_official50_1024/`
- `experiments/artemis_official50_1024/`

Each experiment directory includes:

- `t2i_images/`: generated PNG images
- `t2i_results.json`: per-sample prompt and output metadata
- `eval_config.json`: generation config snapshot
- `metrics_summary.json`: final evaluation summary
- `reference_metrics.json`: FID / IS / CLIP summary

## Notes

- PNG files are tracked with Git LFS because the repository is several gigabytes in size.
- The final CLIP score in the included summaries uses `torchmetrics` with `openai/clip-vit-large-patch14-336`.
