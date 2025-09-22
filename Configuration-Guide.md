# Configuration Guide

The package uses a TOML-based configuration system that avoids git conflicts when updating. Configuration priority:

1. **`config.toml`** (user's custom settings, gitignored)
2. **`config.example.toml`** (template with defaults, tracked in git)
3. **Hardcoded defaults** (final fallback)

## Setup

### Automatic Setup (Recommended)
1. Install the node and restart ComfyUI
2. The node automatically creates `config.toml` from the template on first run
3. Edit `config.toml` with your preferred values
4. Restart ComfyUI to apply changes

### Manual Setup (Optional)
1. Copy the template: `cp config.example.toml config.toml`
2. Edit `config.toml` with your preferred values
3. Restart ComfyUI to apply changes

## Configuration Options

```toml
[sampling]
base_quality_threshold = 20

[boundaries]
default_t2v = 0.875
default_i2v = 0.900

[logging]
level = "INFO"
```

## Parameters

- **`base_quality_threshold`**: Minimum total steps constraint for base_steps auto-calculation
- **`default_t2v`**: Default sigma boundary for text-to-video models (0.875)
- **`default_i2v`**: Default sigma boundary for image-to-video models (0.900)
- **`level`**: Logging level (`"DEBUG"` shows detailed calculations, `"INFO"` shows essential workflow info)

## Applying Changes

After editing `config.toml`, restart ComfyUI for changes to take effect.

For more details on parameters, see [Parameter Reference](Parameter-Reference).