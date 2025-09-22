# Configuration Guide

Complete guide to TOML-based configuration system that powers TripleKSampler's intelligent defaults and customization options.

## Configuration Overview

TripleKSampler uses a sophisticated TOML-based configuration system designed to:
- Avoid git conflicts when updating the node
- Provide intelligent defaults
- Allow per-user customization
- Support workflow-specific overrides

## Configuration Priority

Settings are loaded in this priority order:

1. **`config.toml`** (user's custom settings, gitignored)
2. **`config.example.toml`** (template with defaults, tracked in git)
3. **Hardcoded defaults** (final fallback in code)

This ensures your customizations are preserved during node updates.

## Setup Methods

### Automatic Setup (Recommended)

The node automatically handles configuration setup:

1. **First Run Detection**
   - Node checks for existing `config.toml`
   - If not found, automatically copies from `config.example.toml`

2. **Immediate Availability**
   - Default values are applied instantly
   - No manual configuration required

3. **Update Safety**
   - Your `config.toml` is never overwritten
   - Updates preserve your customizations

### Manual Setup (Optional)

For users who prefer manual control:

```bash
cd ComfyUI-TripleKSampler
cp config.example.toml config.toml
```

Then edit `config.toml` with your preferred values.

## Configuration Sections

### [sampling] Section

Controls auto-calculation behavior and quality constraints:

```toml
[sampling]
base_quality_threshold = 20
```

#### base_quality_threshold
- **Purpose**: Minimum total steps constraint for base_steps auto-calculation
- **Default**: 20
- **Impact**: Higher values = more sampling resolution, lower values = faster computation
- **Usage**: Ensures sufficient base model sampling quality
- **Override**: Can be overridden per-node in Advanced node UI

**Examples**:
- `base_quality_threshold = 15`: Faster computation, lower resolution
- `base_quality_threshold = 25`: Higher resolution, more computation
- `base_quality_threshold = 30`: Maximum quality emphasis

### [boundaries] Section

Defines sigma boundary values for auto-boundary switching strategies:

```toml
[boundaries]
default_t2v = 0.875
default_i2v = 0.900
```

#### default_t2v
- **Purpose**: Default sigma boundary for text-to-video models
- **Default**: 0.875
- **Strategy**: Used by "T2V boundary" switching strategy
- **Optimization**: Tuned for text-to-video model characteristics

#### default_i2v
- **Purpose**: Default sigma boundary for image-to-video models
- **Default**: 0.900
- **Strategy**: Used by "I2V boundary" switching strategy
- **Optimization**: Tuned for image-to-video model characteristics (typically higher than T2V)

**Boundary Selection Guidelines**:
- **Lower values** (0.850): Earlier switching to Lightning Low
- **Higher values** (0.925): Later switching, more Lightning High processing
- **T2V vs I2V**: I2V typically needs higher boundaries due to existing image content

### [logging] Section

Controls console output verbosity and debugging information:

```toml
[logging]
level = "INFO"
```

#### level
- **Options**: "DEBUG", "INFO", "WARNING", "ERROR"
- **Default**: "INFO"
- **Purpose**: Controls console logging verbosity

**Log Levels Explained**:

**DEBUG**:
- Detailed internal calculations
- Auto-calculation method selection
- Step-by-step parameter computation
- Boundary calculation details
- Use for troubleshooting and development

**INFO** (Default):
- Essential workflow information
- Stage execution summaries
- Auto-computed parameter values
- Model switching notifications
- Recommended for normal use

**WARNING**:
- Stage overlap warnings
- Parameter validation issues
- Configuration problems
- Always shown regardless of level

**ERROR**:
- Critical failures only
- Minimal output
- Use only if console output is problematic

## Configuration Examples

### Speed-Optimized Configuration
```toml
[sampling]
base_quality_threshold = 15

[boundaries]
default_t2v = 0.850
default_i2v = 0.875

[logging]
level = "WARNING"
```

### Quality-Optimized Configuration
```toml
[sampling]
base_quality_threshold = 30

[boundaries]
default_t2v = 0.900
default_i2v = 0.925

[logging]
level = "INFO"
```

### Development/Debugging Configuration
```toml
[sampling]
base_quality_threshold = 20

[boundaries]
default_t2v = 0.875
default_i2v = 0.900

[logging]
level = "DEBUG"
```

## Applying Configuration Changes

### Method 1: ComfyUI Restart (Recommended)
1. Edit `config.toml`
2. Save the file
3. Completely restart ComfyUI server
4. Changes take effect immediately

### Method 2: Node Reload (Alternative)
1. Edit `config.toml`
2. Remove and re-add TripleKSampler nodes in your workflow
3. New nodes use updated configuration

## Per-Node Overrides

### Advanced Node Override Capability

The Advanced node allows per-node override of certain config values:

#### base_quality_threshold Override
- **When**: `base_steps` is set to -1 (auto-calculation)
- **UI**: Shows `base_quality_threshold` parameter
- **Purpose**: Fine-tune quality per workflow without changing global config
- **Scope**: Applies only to that specific node instance

**Use cases**:
- Different quality requirements for different workflows
- Testing quality variations without global config changes
- Workflow-specific optimization

### Manual Strategy Overrides

Manual switching strategies effectively override config boundaries:

#### Manual boundary Strategy
- **Parameter**: `switch_boundary`
- **Purpose**: Per-node boundary specification
- **Scope**: Overrides both T2V and I2V config boundaries for that node

## Troubleshooting Configuration

### Common Issues

**Configuration not loading**:
- Check file permissions on `config.toml`
- Verify TOML syntax (use TOML validator)
- Ensure file is in correct directory
- Restart ComfyUI after changes

**Syntax errors in TOML**:
- Use quotes around string values
- Check bracket matching `[section]`
- Verify assignment syntax `key = value`
- No trailing commas

**Changes not taking effect**:
- Verify ComfyUI was fully restarted
- Check console for configuration loading messages
- Ensure editing correct config.toml file
- Verify no syntax errors preventing loading

### Configuration Validation

The node includes built-in configuration validation:

**At startup**:
- Validates TOML syntax
- Checks for required sections
- Warns about invalid values
- Falls back to defaults for invalid settings

**Console messages**:
- Configuration loading success/failure
- Invalid value warnings
- Fallback notifications

## Advanced Configuration

### Environment-Specific Configs

For different development environments:

```bash
# Development
cp config.example.toml config.dev.toml
# Edit for development settings

# Production
cp config.example.toml config.prod.toml
# Edit for production settings

# Swap as needed
cp config.dev.toml config.toml
```

### Backup and Restore

**Backup your configuration**:
```bash
cp config.toml config.backup.toml
```

**Restore from backup**:
```bash
cp config.backup.toml config.toml
```

### Version Control Integration

Your `config.toml` is automatically gitignored:
- Safe to customize without affecting git
- Updates won't overwrite your settings
- Can be backed up separately if needed

## Best Practices

### Initial Setup
1. Start with automatic configuration
2. Use default values initially
3. Adjust gradually based on results
4. Document changes for future reference

### Customization Approach
1. **Identify needs**: What settings need adjustment?
2. **Test incrementally**: Change one setting at a time
3. **Document results**: Track what works for your workflows
4. **Backup working configs**: Save successful configurations

### Workflow Integration
1. **Global defaults**: Set in config.toml for most workflows
2. **Specific needs**: Use per-node overrides in Advanced node
3. **Testing**: Use DEBUG logging for troubleshooting
4. **Production**: Use INFO or WARNING for clean console output

---

**Configuration mastery achieved!** Your TripleKSampler is now optimized for your specific workflows and preferences.