## Dry Run Mode (Advanced Node Only)

The Advanced node includes a **Run Dry Run** button for testing configurations:

- **Purpose**: Test parameter combinations without expensive sampling operations
- **Validation**: Performs complete parameter validation and logging
- **Performance**: Instant feedback for workflow testing and debugging
- **Usage**: Click the "Run Dry Run" button in the Advanced node interface
- **Availability**: Works identically in both TripleKSampler and TripleWVSampler Advanced nodes

## Auto-Calculation Methods

The nodes provide intelligent auto-calculation for optimal parameter values:

### Base Steps Auto-Calculation
When you set `base_steps=-1` (Advanced node only), the node automatically calculates optimal Stage 1 steps using one of three methods:

**Simple Math**
- **When**: `lightning_start=1` (default value)
- **Behavior**: Direct mathematical calculation that guarantees perfect alignment between Stage 1 and Stage 2 transition points
- **Result**: Achieves stage alignment with minimal computation

**Mathematical Search**
- **When**: `lightning_start>1` (complex configurations)
- **Behavior**: Searches through possible values within constraints to find perfect alignment
- **Result**: Usually achieves stage alignment, efficient search algorithm

**Fallback**
- **When**: No perfect alignment can be found within search constraints
- **Behavior**: Uses approximation to get as close as possible to optimal alignment
- **Result**: Good alignment when exact alignment is mathematically impossible

**Quality Threshold**: Uses `base_quality_threshold` parameter (Advanced node) or config value (Simple node) to ensure sufficient base sampling resolution.

### Switch Step Auto-Calculation
When you select `switch_strategy="Manual switch step"` and set `switch_step=-1` (Advanced node only), the node automatically calculates the switching point:
- Calculates 50% midpoint of lightning steps (rounded up)
- Common switching point, but may require experimentation based on your scheduler
- Provides balanced processing between lightning high and low models

**Log Messages**: You'll see method names in the console output when using auto-calculation, helping you understand which approach was used for your specific configuration.

## Sigma Shift Refinement (v0.10.1+)

Refined strategy variants automatically adjust sigma_shift to match the target SNR boundary value perfectly.

**What it does:**
- Automatically finds optimal sigma_shift for perfect boundary alignment
- Available with refined strategy variants: "T2V boundary (refined)", "I2V boundary (refined)", "Manual boundary (refined)"
- Inspired by [ComfyUI-WanMoEScheduler](https://github.com/cmeka/ComfyUI-WanMoEScheduler)

**When to use:**
- **Theoretical optimization** - may not produce perceptible quality differences in most workflows
- Most beneficial with very few lightning steps (<10) where each step matters more
- Typical misalignments of 4-5% are often within normal sampling variance

**How to see refinement:**
- Dry-run mode: Toast notification shows `(σ-shift: 5.00→7.00)`
- Console logs provide detailed refinement information
- Works identically in both TripleKSampler and TripleWVSampler nodes

**Usage:**
- Simply select a refined strategy variant from the dropdown
- Refinement happens automatically - no additional configuration needed
- Original sigma_shift value is used as starting point for refinement

## Edge Cases and Special Modes (Advanced Node Only)

The Advanced node supports several special sampling modes by configuring specific parameter combinations. Each mode has strict validation requirements:

### 1. Lightning-Only Mode (Skip Stage 1)
- **Configuration**: `lightning_start=0`
- **Requirements**: `base_steps` must be `-1` or `0` (validation enforced)
- **Behavior**: Skips base model entirely, starts with Lightning High
- **Use case**: Pure Lightning LoRA workflow

### 2. Base High + Lightning Low Mode (Skip Stage 2)
- **Configuration**: Set `lightning_start` equal to the switch point
- **Automatic**: Occurs when `lightning_start == switch_step`
- **Behavior**: Base high-noise processing → direct jump to Lightning Low
- **Use case**: Base model for high noise (better prompt adherence/motion), Lightning LoRA for low noise refinement

### 3. Lightning Low Only Mode (Skip Stages 1 & 2)
- **Configuration**:
  - `lightning_start=0`
  - `switching_strategy="Manual switch step"`
  - `switch_step=0`
- **Requirements**: `base_steps` must be `-1` or `0` (validation enforced)
- **Behavior**: Only Lightning Low refinement stage executes
- **Use case**: Final polish on pre-processed latents

### 4. Validation Rules
- `lightning_start > 0` requires `base_steps >= 1`
- `base_steps = 0` only allowed when `lightning_start = 0`
- When both stages 1&2 are skipped, `base_steps` must be `-1` or `0`
- `lightning_start` cannot exceed `switch_step`