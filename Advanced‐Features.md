# Advanced Features

Comprehensive guide to advanced TripleKSampler features including edge cases, special modes, dry-run testing, and sophisticated workflows.

## Dry Run Mode (Advanced Node Only)

The Advanced node includes a powerful **Run Dry Run** button for testing configurations without expensive sampling operations.

### Purpose and Benefits

**Testing configurations**:
- Validate parameter combinations instantly
- Check for configuration conflicts
- Verify auto-calculation results
- Debug workflow issues

**Performance**:
- Instant feedback (no sampling delay)
- No GPU/CPU resources consumed
- Safe testing of experimental configurations
- Quick iteration on parameter tuning

**Validation**:
- Complete parameter validation
- Stage overlap detection
- Auto-calculation logging
- Configuration compatibility checks

### How to Use Dry Run

1. **Configure parameters** in the Advanced node
2. **Click "Run Dry Run"** button in the node interface
3. **Check console output** for detailed validation results
4. **Adjust parameters** based on feedback
5. **Repeat** until configuration is optimal

### Dry Run Output

Console output includes:
- Parameter validation results
- Auto-calculated values
- Stage configuration details
- Potential issues and warnings
- Method used for auto-calculations

Example dry run output:
```
TripleKSampler Dry Run Mode
Base steps: 15 (auto-calculated using Simple Math method)
Lightning schedule: steps 1-8
Switch point: step 4 (50% strategy)
Stage 1: steps 0-15 (base model)
Stage 2: steps 1-4 (lightning high)
Stage 3: steps 4-8 (lightning low)
No stage overlaps detected
Configuration valid ✓
```

## Edge Cases and Special Modes

The Advanced node supports sophisticated sampling modes through specific parameter combinations.

### 1. Lightning-Only Mode (Skip Stage 1)

**Purpose**: Pure Lightning LoRA workflow without base model processing

**Configuration**:
- `lightning_start = 0`
- `base_steps` must be `-1` or `0` (validation enforced)

**Behavior**:
- Skips base model entirely
- Starts directly with Lightning High model
- Transitions to Lightning Low based on switching strategy

**Use cases**:
- Lightning LoRA-only workflows
- Speed-focused processing
- Pre-processed inputs that don't need base denoising

**Validation rules**:
- Node enforces compatible parameter combinations
- Prevents invalid configurations
- Clear error messages for misconfigurations

### 2. Base High + Lightning Low Mode (Skip Stage 2)

**Purpose**: Simplified two-stage workflow emphasizing noise transition

**Configuration**:
- Set `lightning_start` equal to the switch point
- **Automatic detection**: Occurs when `lightning_start == switch_step`

**Behavior**:
- Base high-noise processing in Stage 1
- Direct jump to Lightning Low (Stage 3)
- No Lightning High processing

**Use cases**:
- Simplified workflows
- Specific model combinations that work better with this pattern
- Custom workflow requirements

**Auto-detection**:
- Node automatically detects this configuration
- No special setup required beyond parameter alignment
- Console logging confirms mode activation

### 3. Lightning Low Only Mode (Skip Stages 1 & 2)

**Purpose**: Pure refinement workflow for pre-processed latents

**Configuration**:
- `lightning_start = 0`
- `switching_strategy = "Manual switch step"`
- `switch_step = 0`
- `base_steps` must be `-1` or `0` (validation enforced)

**Behavior**:
- Only Lightning Low refinement stage executes
- Maximum refinement focus
- Assumes input latent is already partially processed

**Use cases**:
- Final polish on pre-processed latents
- Multi-pass workflows
- Specialized refinement tasks

**Requirements**:
- Strict parameter validation
- Input latent should be partially denoised
- Understanding of Lightning Low model characteristics

### 4. Validation System

Comprehensive validation prevents invalid configurations:

#### Core Rules
- `lightning_start > 0` requires `base_steps >= 1`
- `base_steps = 0` only allowed when `lightning_start = 0`
- `lightning_start` cannot exceed `switch_step`
- Stage skipping modes require specific parameter combinations

#### Error Prevention
- Clear error messages for invalid combinations
- Suggested corrections for common mistakes
- Prevention of sampling with invalid configurations
- Graceful handling of edge cases

## Auto-Calculation Intelligence

Advanced algorithms for optimal parameter computation.

### Base Steps Auto-Calculation Methods

#### Simple Math Method
**When used**:
- `lightning_start = 1` (default configuration)
- Most common scenario

**Algorithm**:
- Direct mathematical calculation
- Guarantees perfect stage alignment
- Minimal computation required

**Result**:
- Perfect transition alignment between Stage 1 and Stage 2
- Optimal for standard workflows

#### Mathematical Search Method
**When used**:
- `lightning_start > 1` (complex configurations)
- Non-standard lightning starting points

**Algorithm**:
- Intelligent search through possible values
- Respects quality threshold constraints
- Finds optimal alignment within bounds

**Result**:
- Usually achieves perfect alignment
- Handles complex parameter combinations

#### Fallback Method
**When used**:
- Perfect alignment mathematically impossible (very rare)
- Extreme parameter combinations

**Algorithm**:
- Approximation to get closest possible alignment
- Ensures reasonable stage distribution
- Prevents degenerate configurations

**Result**:
- Good alignment when perfect alignment impossible
- Graceful degradation for edge cases

### Auto-Calculation Logging

Console output shows which method was used:
```
Base steps auto-calculation: Simple Math method
Base steps auto-calculation: Mathematical Search method
Base steps auto-calculation: Fallback method
```

This helps users understand:
- Why specific values were calculated
- Performance characteristics of their configuration
- Optimization opportunities

## Advanced Workflow Patterns

### Multi-Pass Workflows

**Pattern**: Use Lightning Low Only mode for second pass
1. **First pass**: Full triple-stage workflow
2. **Second pass**: Lightning Low Only for refinement
3. **Result**: Enhanced detail and quality

**Configuration**:
- Pass 1: Standard TripleKSampler configuration
- Pass 2: Lightning Low Only mode with refined latent input

### Quality vs Speed Optimization

**High Quality Pattern**:
- Higher `base_quality_threshold` (25-30)
- Later switching (higher boundary values)
- More base model processing time

**Speed Pattern**:
- Lower `base_quality_threshold` (15-20)
- Earlier switching (lower boundary values)
- Emphasis on Lightning processing

### Model-Specific Optimizations

**Custom Model Pattern**:
- Use Manual boundary strategy
- Experiment with different sigma thresholds
- Document optimal values for reuse

**Standard Model Pattern**:
- Use T2V/I2V boundary strategies
- Rely on optimized default values
- Minimal configuration required

## Debugging and Development

### Console Logging Analysis

**DEBUG level output includes**:
- Detailed calculation steps
- Internal parameter values
- Stage transition logic
- Performance timing information

**Use for**:
- Understanding node behavior
- Troubleshooting issues
- Optimizing configurations
- Development and testing

### Parameter Experimentation

**Systematic approach**:
1. Start with dry run testing
2. Document baseline configuration
3. Change one parameter at a time
4. Use console logging to understand effects
5. Build library of optimized configurations

### Performance Monitoring

**Watch for**:
- Auto-calculation method changes
- Stage overlap warnings
- Quality threshold impacts
- Switching strategy effects

## Integration with ComfyUI Ecosystem

### Workflow Compatibility

**Works well with**:
- Standard ComfyUI nodes
- Other custom sampling nodes
- VAE encoding/decoding
- LoRA loading nodes

**Integration points**:
- Standard ComfyUI input/output types
- Compatible with existing workflows
- Drop-in replacement patterns
- Extensible for custom workflows

### Memory Management

**Model cloning**:
- Safe cloning prevents mutation
- Memory-efficient implementation
- Automatic cleanup
- No interference with other nodes

**Resource usage**:
- Efficient multi-stage processing
- Optimal memory allocation
- Clean resource management
- Compatible with ComfyUI memory patterns

---

**Advanced features mastered!** You now have complete control over sophisticated triple-stage sampling workflows with TripleKSampler.