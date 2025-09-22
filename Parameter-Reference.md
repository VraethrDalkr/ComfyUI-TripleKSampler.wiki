# Parameter Reference

Parameters unique to TripleKSampler compared to native KSampler:

## Core TripleKSampler Parameters

**sigma_shift**
- Applies ModelSamplingSD3 for sigma shift

**base_steps** (Advanced node only)
- Number of steps for Stage 1 (base high-noise model)
- Use -1 for auto-calculation (see [Advanced Features](Advanced-Features))

**base_quality_threshold** (Advanced node only)
- Minimum total steps constraint for base_steps auto-calculation
- Only visible when base_steps is set to -1 (auto-calculation mode)
- Higher values = more sampling resolution, lower values = faster computation
- Can override config.toml default (20) per-node for fine-tuning
- Ensures sufficient base model sampling quality

**lightning_start**
- Starting step within the lightning schedule
- Set to 0 to skip Stage 1 entirely
- Default is 1 for standard three-stage workflow

**lightning_steps**
- Total steps for the lightning sampling process
- Default is 8 in our nodes
- Controls the resolution of the denoising schedule

**base_cfg**
- CFG scale for Stage 1 only
- Default is 3.5 in our nodes
- Separate from lightning_cfg for per-stage control

**lightning_cfg** (Advanced node only)
- CFG scale for Stage 2 and Stage 3 (Lightning models)
- Allows independent CFG control for Lightning stages
- Simple node automatically uses 1.0 for optimal Lightning LoRA performance
- Advanced node allows custom values for experimentation

## Switching Strategies

**switch_strategy**
- Controls transition point between Lightning high and low models
- Available strategies: "50% of steps", "T2V boundary", "I2V boundary", "Manual switch step", "Manual boundary"
- See [Model Switching Strategies](Model-Switching-Strategies) for detailed explanations

**switch_step** (Advanced node only)
- Manual step number for switching (when using "Manual switch step")
- Use -1 for auto-calculation (see [Advanced Features](Advanced-Features))

**switch_boundary** (Advanced node only)
- Sigma boundary value for switching (when using "Manual boundary")
- Defaults to 0.875
- See [Configuration Guide](Configuration-Guide) for T2V/I2V boundary defaults

## Standard KSampler Parameters

These work the same as native KSampler:
- **model** (3x): base_model, lightning_high_model, lightning_low_model
- **positive/negative**: CONDITIONING inputs
- **latent_image**: LATENT input
- **sampler_name**: Sampling algorithm
- **scheduler**: Noise schedule
- **denoise**: Denoising strength (0.0-1.0)

## Parameter Guidelines

- **sigma_shift**: Adjust based on your specific models and use case
- **base_cfg**: Experiment with different values based on your prompt
- **lightning_steps**: Balance between quality and speed for your needs
- **boundary**: Configure via config.toml (see [Configuration Guide](Configuration-Guide))