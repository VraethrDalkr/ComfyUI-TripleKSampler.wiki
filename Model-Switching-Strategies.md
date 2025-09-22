The Advanced node offers 5 switching strategies with dynamic UI that shows only relevant parameters:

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

## Dynamic UI

Only relevant parameters are shown based on the selected strategy, keeping the interface clean and focused.

## Usage Guidelines

- **50% of steps**: Good default for most users
- **Manual switch step** (Advanced only): For precise control and experimentation
- **T2V boundary**: Use with text-to-video models
- **I2V boundary**: Use with image-to-video models
- **Manual boundary** (Advanced only): For custom boundary values

## Configuration

T2V and I2V boundaries can be configured in config.toml. See [Configuration Guide](Configuration-Guide) for details.

For parameter details, see [Parameter Reference](Parameter-Reference).