# Parameter Reference

Complete documentation for all TripleKSampler parameters, organized by category and node type.

## Core TripleKSampler Parameters

These parameters are unique to TripleKSampler compared to native KSampler:

### sigma_shift
- **Type**: Float
- **Default**: 5.0
- **Purpose**: Applies ModelSamplingSD3 for sigma shift
- **Usage**: Adjust based on your specific models and use case
- **Both Nodes**: Available in both Simple and Advanced variants

### base_steps
- **Type**: Integer or -1 (auto)
- **Default**: Auto-calculated in Simple, configurable in Advanced
- **Purpose**: Number of steps for Stage 1 (base high-noise model)
- **Auto-calculation**: Use -1 for intelligent computation
- **Advanced Only**: Only configurable in Advanced node
- **See**: [Auto-Calculation Methods](#auto-calculation-methods)

### base_quality_threshold
- **Type**: Integer
- **Default**: 20 (from config.toml)
- **Purpose**: Minimum total steps constraint for base_steps auto-calculation
- **Visibility**: Only visible when base_steps is set to -1 (auto-calculation mode)
- **Usage**: Higher values = more sampling resolution, lower values = faster computation
- **Override**: Can override config.toml default per-node for fine-tuning
- **Advanced Only**: Only available in Advanced node

### lightning_start
- **Type**: Integer
- **Default**: 1
- **Purpose**: Starting step within the lightning schedule
- **Special Values**:
  - `0`: Skip Stage 1 entirely (Lightning-only mode)
  - `1`: Standard three-stage workflow
- **Both Nodes**: Available in both variants

### lightning_steps
- **Type**: Integer
- **Default**: 8
- **Purpose**: Total steps for the lightning sampling process
- **Usage**: Controls the resolution of the denoising schedule
- **Balance**: Quality vs speed for your needs
- **Both Nodes**: Available in both variants

### base_cfg
- **Type**: Float
- **Default**: 3.5
- **Purpose**: CFG scale for Stage 1 only
- **Usage**: Separate from lightning_cfg for per-stage control
- **Experimentation**: Adjust based on your prompt
- **Both Nodes**: Available in both variants

### lightning_cfg
- **Type**: Float
- **Default**: 1.0 (Simple), configurable (Advanced)
- **Purpose**: CFG scale for Stage 2 and Stage 3 (Lightning models)
- **Simple Node**: Automatically uses 1.0 for optimal Lightning LoRA performance
- **Advanced Node**: Allows custom values for experimentation
- **Advanced Only**: Only configurable in Advanced node

## Switching Strategy Parameters

These parameters control the transition between Lightning high and low models:

### switch_strategy
- **Type**: Dropdown selection
- **Options**:
  - "50% of steps" (Auto-Midpoint)
  - "Manual switch step"
  - "T2V boundary" (Auto-Boundary)
  - "I2V boundary" (Auto-Boundary)
  - "Manual boundary"
- **Purpose**: Controls transition point between Lightning high and low models
- **UI**: Dynamic UI shows only relevant parameters
- **Advanced Only**: Only available in Advanced node
- **See**: [Model Switching Strategies](Model-Switching-Strategies)

### switch_step
- **Type**: Integer or -1 (auto)
- **Default**: Auto-calculated
- **Purpose**: Manual step number for switching (when using "Manual switch step")
- **Auto-calculation**: Use -1 for 50% midpoint calculation
- **Visibility**: Only shown when "Manual switch step" strategy is selected
- **Advanced Only**: Only available in Advanced node

### switch_boundary
- **Type**: Float
- **Default**: 0.875
- **Purpose**: Sigma boundary value for switching (when using "Manual boundary")
- **Visibility**: Only shown when "Manual boundary" strategy is selected
- **Advanced Only**: Only available in Advanced node
- **See**: [Configuration Guide](Configuration-Guide) for T2V/I2V boundary defaults

## Standard KSampler Parameters

These parameters work the same as native KSampler:

### model (3x)
- **base_model**: Base high-noise model
- **lightning_high_model**: Lightning high-noise model
- **lightning_low_model**: Lightning low-noise model
- **Purpose**: The three models for triple-stage workflow

### positive / negative
- **Type**: CONDITIONING
- **Purpose**: Positive and negative conditioning inputs
- **Usage**: Connect your prompt conditioning

### latent_image
- **Type**: LATENT
- **Purpose**: Input latent for denoising
- **Usage**: From VAE encode or previous processing

### sampler_name
- **Type**: Dropdown
- **Purpose**: Sampling algorithm selection
- **Options**: Standard ComfyUI samplers

### scheduler
- **Type**: Dropdown
- **Purpose**: Noise schedule selection
- **Options**: Standard ComfyUI schedulers

### denoise
- **Type**: Float (0.0 - 1.0)
- **Default**: 1.0
- **Purpose**: Denoising strength
- **Usage**: Same as native KSampler

## Auto-Calculation Methods

When parameters are set to -1, the nodes use intelligent algorithms:

### Base Steps Auto-Calculation

#### Simple Math Method
- **When**: `lightning_start=1` (default value)
- **Behavior**: Direct mathematical calculation
- **Result**: Perfect alignment between Stage 1 and Stage 2 transition points

#### Mathematical Search Method
- **When**: `lightning_start>1` (complex configurations)
- **Behavior**: Searches through possible values within constraints
- **Result**: Usually achieves perfect stage alignment

#### Fallback Method
- **When**: No perfect alignment can be found (very rare)
- **Behavior**: Uses approximation to get as close as possible
- **Result**: Good alignment when exact alignment is mathematically impossible

### Switch Step Auto-Calculation
- **Method**: Calculates 50% midpoint of lightning steps (rounded up)
- **Usage**: Common switching point for balanced processing
- **Note**: May require experimentation based on your scheduler

## Parameter Guidelines

### Essential Settings
- **sigma_shift**: Start with 5.0, adjust based on results
- **base_cfg**: Experiment with values based on your prompt (try 3.0-4.0)
- **lightning_steps**: Balance quality vs speed (8 is good default)

### Auto-Calculation Usage
- **Use -1 values**: Let the node calculate optimal parameters
- **Monitor logs**: Check console for calculation method used
- **Fine-tune**: Override auto values if needed for specific workflows

### Boundary Configuration
- **T2V models**: Use T2V boundary strategy or configure in config.toml
- **I2V models**: Use I2V boundary strategy or configure in config.toml
- **Custom**: Use manual boundary for specific requirements

## Parameter Validation

The nodes include comprehensive validation:

### Stage Configuration Rules
- `lightning_start > 0` requires `base_steps >= 1`
- `base_steps = 0` only allowed when `lightning_start = 0`
- `lightning_start` cannot exceed `switch_step`

### Special Mode Requirements
- **Lightning-only mode**: `lightning_start=0` and `base_steps` must be -1 or 0
- **Skip Stage 2**: Automatically detected when `lightning_start == switch_step`
- **Lightning Low only**: Requires specific parameter combination

### Quality Constraints
- Auto-calculated `base_steps` respects `base_quality_threshold`
- Ensures sufficient base model sampling resolution
- Prevents excessively low step counts

---

**Parameter mastery unlocked!** Use this reference to optimize your triple-stage sampling workflows.