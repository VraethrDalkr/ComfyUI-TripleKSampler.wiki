The Advanced node offers 8 switching strategies (including 3 refined variants) with dynamic UI that shows only relevant parameters. The Simple node offers 5 strategies (including 2 refined variants).

## Available Strategies

### 1. "50% of steps" (Auto-Midpoint)
Simple approach that switches at 50% of lightning steps (rounded up). Reliable and straightforward.

### 2. "Manual switch step" (Advanced Node Only)
Allows precise control over the switching step. Shows switch_step parameter for manual configuration.

### 3. "T2V boundary" (Auto-Boundary)
Configured for text-to-video models, automatically uses boundary value from config.toml for sigma-based switching.

### 4. "I2V boundary" (Auto-Boundary)
Configured for image-to-video models, automatically uses boundary value from config.toml for sigma-based switching.

### 5. "Manual boundary" (Advanced Node Only)
Full control over sigma boundary value. Shows switch_boundary parameter for manual configuration.

### 6. "T2V boundary (refined)" (Auto-Boundary with Refinement)
Similar to "T2V boundary" but automatically refines sigma_shift to match the target boundary value perfectly. This is a theoretical optimization that may not produce perceptible quality differences in most workflows. Most useful with very few lightning steps (<10).

### 7. "I2V boundary (refined)" (Auto-Boundary with Refinement)
Similar to "I2V boundary" but automatically refines sigma_shift to match the target boundary value perfectly. This is a theoretical optimization that may not produce perceptible quality differences in most workflows. Most useful with very few lightning steps (<10).

### 8. "Manual boundary (refined)" (Advanced Node Only, with Refinement)
Similar to "Manual boundary" but automatically refines sigma_shift to match the target boundary value perfectly. Shows switch_boundary parameter for manual configuration. This is a theoretical optimization that may not produce perceptible quality differences in most workflows. Most useful with very few lightning steps (<10).

## Sigma Shift Refinement

Refined strategy variants (v0.10.1+) automatically adjust the sigma_shift parameter to match the target SNR boundary value perfectly.

**Inspiration**: This feature is inspired by [ComfyUI-WanMoEScheduler](https://github.com/cmeka/ComfyUI-WanMoEScheduler).

**How it works:**
- Automatically finds optimal sigma_shift for perfect boundary alignment
- Matches the target SNR boundary value precisely

**When to use:**
- **Theoretical optimization** - may not produce perceptible quality differences in most workflows
- Most beneficial with very few lightning steps (<10) where each step matters more
- Typical misalignments of 4-5% are often within normal sampling variance

**Feedback:**
- Dry-run mode shows refinement in toast notification: `(σ-shift: 5.00→7.00)`
- Console logs show detailed refinement information
- Works identically in both TripleKSampler and TripleWVSampler nodes

## Dynamic UI

The Advanced node automatically shows/hides relevant parameters based on the selected strategy, keeping the interface clean and focused.

### Dynamic UI with External Connections

When using the **Switch Strategy (Advanced)** utility node with the Advanced node, the dynamic UI automatically updates in real-time:

- **Connection Detection**: When you connect a Switch Strategy node to the `switch_strategy` input, the UI immediately updates to show the relevant parameters
- **Value Changes**: When you change the strategy in the connected node, the sampler node's UI updates automatically
- **Disconnection**: When you disconnect the external node, the UI reverts to showing parameters based on the widget value

This provides a seamless workflow when building modular node chains with external strategy control.

## Usage Guidelines

- **50% of steps**: Good default for most users
- **Manual switch step** (Advanced only): For precise control and experimentation
- **T2V boundary**: Use with text-to-video models
- **I2V boundary**: Use with image-to-video models
- **Manual boundary** (Advanced only): For custom boundary values

## Using External Strategy Nodes

Two utility nodes (found under `TripleKSampler/utilities`) provide external strategy control. These are useful when you need to control switch strategies externally, such as in hybrid T2V/I2V workflows where different branches require different strategies.

### Switch Strategy (Simple)

For use with **TripleKSampler (Simple)**:
- Outputs one of 5 strategies: "50% of steps", "T2V boundary", "I2V boundary", "T2V boundary (refined)", "I2V boundary (refined)"
- Compatible only with the simple node's `switch_strategy` input
- Provides modular strategy selection for simple workflows

### Switch Strategy (Advanced)

For use with **TripleKSampler (Advanced)**:
- Outputs one of 8 strategies including "Manual switch step", "Manual boundary", and 3 refined variants
- Compatible only with the advanced node's `switch_strategy` input
- Provides modular strategy selection with full control options
- Triggers dynamic UI updates when connected

### Usage Pattern

1. Add the appropriate **Switch Strategy** node to your workflow (Simple or Advanced)
2. Select your desired strategy from the dropdown
3. Connect its output to the `switch_strategy` input of the matching TripleKSampler node
4. For Advanced node: UI will automatically show/hide relevant parameters (switch_step, switch_boundary)

### Important: Node Compatibility

- **Switch Strategy (Simple)** → **TripleKSampler (Simple)** only
- **Switch Strategy (Advanced)** → **TripleKSampler (Advanced)** only

Connecting a selector to the wrong sampler type will result in validation errors.

### Example Workflow

See `example_workflows/hybrid_workflow.json` for a practical example of using Switch Strategy nodes in a hybrid T2V/I2V workflow with different strategies per branch.

**Note**: The example workflow requires [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) custom nodes.

## Using Third-Party ANY-Type Switch Nodes

When using third-party switch nodes that output ANY type (like rgthree's "Any Switch") connected to the `switch_strategy` parameter, ComfyUI will display **all** optional parameters (`switch_step` and `switch_boundary`) regardless of the selected strategy.

### Important Behavior Notes

- **switch_step** is **only used** when `switch_strategy` is set to "Manual switch step"
  - Ignored for all other strategies
  - Will appear in the UI but has no effect unless "Manual switch step" is selected

- **switch_boundary** is **only used** when `switch_strategy` is set to "Manual boundary"
  - Ignored for all other strategies
  - Will appear in the UI but has no effect unless "Manual boundary" is selected

### Why This Happens

ComfyUI's type system treats ANY-type connections as potentially any value, so it shows all optional parameters as a safety measure. This is normal behavior and does not affect functionality - the node will correctly ignore parameters that don't apply to the selected strategy.

### Best Practice

When using third-party switch nodes:
1. Set the `switch_strategy` to your desired strategy
2. Ignore the optional parameters (`switch_step`, `switch_boundary`) unless you're using their corresponding strategies
3. The node will automatically use the correct switching logic based on the selected strategy

## Configuration

T2V and I2V boundaries can be configured in config.toml. See [Configuration Guide](Configuration-Guide) for details.

For parameter details, see [Parameter Reference](Parameter-Reference).