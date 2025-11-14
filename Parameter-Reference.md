Parameters unique to TripleKSampler compared to native KSampler:

> **Note**: Parameters marked "Advanced node only" are available in both **TripleKSampler (Advanced)** and **TripleKSampler (Advanced Alt)**. The only difference is that Advanced Alt displays all parameters statically (always visible), while Advanced uses dynamic UI (parameters show/hide based on context).

## Core TripleKSampler Parameters

**sigma_shift**
- Applies ModelSamplingSD3 for sigma shift
- Can be automatically refined when using refined strategy variants (see Switching Strategies below)
- Refinement is a theoretical optimization that may not produce perceptible quality differences in most workflows

**base_quality_threshold** (Advanced node only)
- Minimum total steps constraint for base_steps auto-calculation
- Only visible when base_steps is set to -1 (auto-calculation mode)
- Higher values = more sampling resolution, lower values = faster computation
- Can override config.toml default (20) per-node for fine-tuning
- Ensures sufficient base model sampling quality

**base_steps** (Advanced node only)
- Number of steps for Stage 1 (base high-noise model)
- Use -1 for auto-calculation (see [Advanced Features](Advanced-Features))

**lightning_start**
- Starting step within the lightning schedule
- Set to 0 to skip Stage 1 entirely
- Default is 1

**lightning_steps**
- Total steps for the lightning stages
- Default is 8 in our nodes
- Controls the resolution of the lightning denoising schedule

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
- **Simple node**: 5 strategies (includes 2 refined variants)
- **Advanced node**: 8 strategies (includes 3 refined variants)
- See [Model Switching Strategies](Model-Switching-Strategies) for detailed explanations

**Refined Strategy Variants** (v0.10.1+):
- Strategies ending with "(refined)" automatically adjust sigma_shift for perfect boundary alignment
- Examples: "T2V boundary (refined)", "I2V boundary (refined)", "Manual boundary (refined)"
- **Note**: This is a theoretical optimization that may not produce perceptible quality differences in most workflows
- Most useful with very few lightning steps (<10) where each step matters more
- Dry-run toast notifications show refined shift value: `(σ-shift: 5.00→7.00)`

**switch_step** (Advanced node only, optional)
- Manual step number for switching between lightning high and low models
- **Only used when switch_strategy is "Manual switch step"**
- **Ignored for all other strategies**
- Use -1 for auto-calculation at 50% of lightning steps
- Note: When third-party switch nodes (e.g., rgthree "Any Switch") are connected to the switch_strategy parameter, this parameter will appear even when not in use

**switch_boundary** (Advanced node only, optional)
- Sigma boundary value for switching between lightning high and low models
- **Only used when switch_strategy is "Manual boundary"**
- **Ignored for all other strategies** (T2V/I2V use preset values, step-based strategies don't use boundaries)
- Defaults to 0.875
- Note: When third-party switch nodes (e.g., rgthree "Any Switch") are connected to the switch_strategy parameter, this parameter will appear even when not in use
- See [Configuration Guide](Configuration-Guide) for T2V/I2V boundary defaults

## Sampler and Scheduler Parameters

### Simple Node
- **sampler_name**: Sampling algorithm used for all 3 stages
- **scheduler**: Noise schedule used for all 3 stages

### Advanced Node
- **base_sampler**: Sampling algorithm for Stage 1 (base model)
- **base_scheduler**: Noise schedule for Stage 1 (base model)
- **lightning_sampler**: Sampling algorithm for Stage 2 & 3 (lightning models)
- **lightning_scheduler**: Noise schedule for Stage 2 & 3 (lightning models)

**Note**: Separate sampler/scheduler control allows different sampling strategies for base high-noise denoising vs Lightning acceleration stages.

## Standard KSampler Parameters

These work the same as native KSampler:
- **model** (3x): base_high, lightning_high, lightning_low
- **positive/negative**: CONDITIONING inputs
- **latent_image**: LATENT input
- **seed**: Random seed for noise generation

## TripleWVSampler-Specific Parameters

TripleWVSampler nodes integrate with [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) and expose WanVideoWrapper-specific parameters. See the [ComfyUI-WanVideoWrapper repository](https://github.com/kijai/ComfyUI-WanVideoWrapper) for documentation of these parameters.

**Note**: All core TripleKSampler parameters (sigma_shift, switching strategies, base_quality_threshold, etc.) work identically in both TripleKSampler and TripleWVSampler nodes.