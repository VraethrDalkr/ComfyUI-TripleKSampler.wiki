# Model Switching Strategies

Comprehensive guide to the 5 switching strategies available in the Advanced node, with examples and recommendations.

## Overview

The Advanced node offers sophisticated control over when to transition from Lightning High to Lightning Low models. The strategy you choose affects the balance between detail refinement and processing efficiency.

## Dynamic UI Behavior

The Advanced node features **dynamic UI** that shows only relevant parameters based on your selected strategy, keeping the interface clean and focused.

## Strategy Details

### 1. "50% of steps" (Auto-Midpoint)

**Best for**: General use, reliable results, beginners

**How it works**:
- Automatically switches at 50% of lightning steps (rounded up)
- Example: With 8 lightning steps, switches at step 4
- Simple and straightforward approach

**Parameters shown**: None additional

**Advantages**:
- Reliable and predictable
- No configuration needed
- Balanced processing between high and low models

**Use when**:
- Starting with TripleKSampler
- Want consistent, predictable results
- Don't need specialized timing

### 2. "Manual switch step"

**Best for**: Precise control, experimentation, specific workflows

**How it works**:
- You specify exact step number for switching
- Full control over transition timing
- Can use -1 for auto-calculation (50% midpoint)

**Parameters shown**:
- `switch_step`: Step number or -1 for auto

**Advantages**:
- Precise control over switching point
- Can experiment with different timings
- Auto-calculation option available

**Examples**:
- `switch_step = 3`: Switch at step 3 of lightning schedule
- `switch_step = -1`: Auto-calculate (same as 50% strategy)
- `switch_step = 6`: Late switching for more high-model processing

**Use when**:
- Need specific switching timing
- Experimenting with different transition points
- Following specific workflow requirements

### 3. "T2V boundary" (Auto-Boundary)

**Best for**: Text-to-video models, optimized workflows

**How it works**:
- Uses sigma boundary value optimized for text-to-video models
- Automatically reads boundary from config.toml
- Switches when sigma schedule reaches the boundary

**Parameters shown**: None additional

**Configuration** (in config.toml):
```toml
[boundaries]
default_t2v = 0.875
```

**Advantages**:
- Optimized for T2V model characteristics
- Sigma-based switching (more sophisticated than step-based)
- Consistent across different step counts

**Use when**:
- Working primarily with text-to-video models
- Want sigma-based optimization
- Following T2V best practices

### 4. "I2V boundary" (Auto-Boundary)

**Best for**: Image-to-video models, optimized workflows

**How it works**:
- Uses sigma boundary value optimized for image-to-video models
- Automatically reads boundary from config.toml
- Different boundary value than T2V (typically higher)

**Parameters shown**: None additional

**Configuration** (in config.toml):
```toml
[boundaries]
default_i2v = 0.900
```

**Advantages**:
- Optimized for I2V model characteristics
- Accounts for different noise requirements in I2V
- Sigma-based precision

**Use when**:
- Working primarily with image-to-video models
- Want I2V-optimized timing
- Processing sequences with existing image input

### 5. "Manual boundary"

**Best for**: Advanced users, custom models, experimentation

**How it works**:
- You specify exact sigma boundary value
- Maximum flexibility for custom requirements
- Direct control over sigma-based switching

**Parameters shown**:
- `switch_boundary`: Sigma value (e.g., 0.875)

**Advantages**:
- Complete control over boundary selection
- Can optimize for specific models
- Experiment with different sigma thresholds

**Examples**:
- `switch_boundary = 0.850`: Earlier switching
- `switch_boundary = 0.900`: Later switching
- `switch_boundary = 0.925`: Very late switching

**Use when**:
- Working with custom or unusual models
- Need boundary values not covered by T2V/I2V presets
- Experimenting with sigma-based optimization

## Strategy Selection Guide

### By Use Case

| Use Case | Recommended Strategy | Reason |
|----------|---------------------|---------|
| General workflows | 50% of steps | Reliable, balanced |
| Text-to-video | T2V boundary | Optimized for T2V models |
| Image-to-video | I2V boundary | Optimized for I2V models |
| Experimentation | Manual switch step | Precise control |
| Custom models | Manual boundary | Full flexibility |

### By Experience Level

| Experience | Recommended Strategies |
|------------|----------------------|
| Beginner | 50% of steps |
| Intermediate | T2V/I2V boundary |
| Advanced | Manual switch step, Manual boundary |

## Configuration Integration

### Boundary Values in config.toml

```toml
[boundaries]
default_t2v = 0.875  # Text-to-video optimized
default_i2v = 0.900  # Image-to-video optimized
```

**Customizing boundaries**:
1. Edit `config.toml` in the node directory
2. Adjust values based on your models and preferences
3. Restart ComfyUI to apply changes

### Per-Node Overrides

The Manual boundary strategy allows per-node override of config values:
- Use different boundaries for different workflows
- Test variations without changing global config
- Workflow-specific optimization

## Performance Considerations

### Step-Based vs Sigma-Based

**Step-based** (50%, Manual step):
- Predictable step counts
- Easier to reason about
- Consistent across different schedulers

**Sigma-based** (T2V, I2V, Manual boundary):
- More sophisticated noise-aware switching
- Adapts to different scheduler characteristics
- Better model-specific optimization

### Switching Timing Effects

**Early switching** (lower steps/sigma):
- More Lightning Low processing
- Better detail refinement
- Potentially slower overall

**Late switching** (higher steps/sigma):
- More Lightning High processing
- Faster overall processing
- May sacrifice some detail refinement

## Troubleshooting Strategies

### Common Issues

**Switching too early**:
- Try higher step numbers or sigma values
- Consider I2V boundary if using T2V boundary

**Switching too late**:
- Try lower step numbers or sigma values
- Consider T2V boundary if using I2V boundary

**Inconsistent results**:
- Use boundary-based strategies for consistency
- Check config.toml values
- Verify model compatibility

### Experimentation Tips

1. **Start simple**: Begin with 50% strategy
2. **Try presets**: Test T2V/I2V boundaries for your models
3. **Fine-tune**: Use manual strategies for optimization
4. **Document results**: Track which strategies work best for your workflows

## Advanced Techniques

### Workflow-Specific Strategies

- **High detail workflows**: Earlier switching (more Low processing)
- **Speed-focused workflows**: Later switching (more High processing)
- **Balanced workflows**: 50% or boundary strategies

### Model-Specific Optimization

- **Standard models**: T2V/I2V boundaries
- **Custom trained models**: Manual boundary experimentation
- **LoRA variations**: May need different switching points

---

**Strategy mastery achieved!** Choose the right switching strategy for optimal triple-stage sampling results.