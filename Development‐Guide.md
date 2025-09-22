# Development Guide

Comprehensive guide for developers working on TripleKSampler, including code structure, testing procedures, and contribution guidelines.

## Project Architecture

### Code Organization

```
ComfyUI-TripleKSampler/
├── __init__.py              # Package initialization and node registration
├── nodes.py                 # Main implementation with inheritance hierarchy
├── config.example.toml      # Configuration template with defaults
├── web/                     # Frontend JavaScript extension
│   └── triple_ksampler_ui.js
├── tests/                   # Comprehensive test suite
├── example_workflows/       # Example JSON workflows
└── requirements.txt         # Python dependencies
```

### Class Hierarchy

**Base Class**: `TripleKSamplerWan22Base`
- Core algorithm implementation
- Model patching and cloning logic
- Parameter validation system
- Configuration management
- Stage execution coordination

**Advanced Node**: `TripleKSamplerWan22LightningAdvanced`
- Inherits from base class
- Complete parameter control
- 5 switching strategies
- Dynamic UI integration
- Dry-run mode support

**Simple Node**: `TripleKSamplerWan22Lightning`
- Inherits from base class
- Smart defaults implementation
- Streamlined interface
- Auto-calculation emphasis

### Key Design Patterns

**Strategy Pattern**: Model switching strategies
**Template Method**: Base class defines algorithm structure
**Factory Pattern**: Configuration loading and validation
**Observer Pattern**: Logging and monitoring

## Core Components

### Model Management

**Model Cloning**:
```python
# Safe cloning prevents mutation
base_model_clone = base_model.clone()
# Apply patches without affecting original
base_model_clone.add_object_patch(...)
```

**Sigma Shift Application**:
```python
# Uses ModelSamplingSD3 for sigma shift
sampling_sd3 = ModelSamplingSD3()
sampling_sd3.set_parameters(shift=sigma_shift)
model_clone.add_object_patch("model_sampling", sampling_sd3)
```

### Parameter Validation

**Validation Rules**:
- `lightning_start > 0` requires `base_steps >= 1`
- `base_steps = 0` only allowed when `lightning_start = 0`
- `lightning_start` cannot exceed `switch_step`
- Special mode validation for edge cases

**Error Handling**:
- Clear error messages for invalid combinations
- Suggested corrections for common mistakes
- Graceful degradation for edge cases

### Auto-Calculation Algorithms

**Simple Math Method**:
- Direct calculation for standard configurations
- Guarantees perfect stage alignment
- Optimal for `lightning_start = 1`

**Mathematical Search Method**:
- Intelligent search for complex configurations
- Respects quality threshold constraints
- Handles non-standard lightning starting points

**Fallback Method**:
- Approximation when perfect alignment impossible
- Ensures reasonable stage distribution
- Graceful handling of extreme parameters

## Development Environment

### Prerequisites

- **Python**: 3.9 or higher
- **ComfyUI**: Latest version
- **PyTorch**: ComfyUI-compatible version
- **Development tools**: pytest, pyright (optional)

### Setup

1. **Clone repository**:
   ```bash
   cd ComfyUI/custom_nodes/
   git clone https://github.com/VraethrDalkr/ComfyUI-TripleKSampler.git
   cd ComfyUI-TripleKSampler
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Development configuration**:
   ```bash
   cp config.example.toml config.toml
   # Edit config.toml for development settings
   ```

## Testing Framework

### Test Structure

**Comprehensive test coverage**:
- `test_validation.py`: Parameter validation and dry-run modes
- `test_integration_focused.py`: Real ComfyUI component integration (primary)
- `test_calculations.py`: Auto-calculation algorithms
- `test_strategies.py`: Switching strategy logic
- `test_config.py`: Configuration loading and management
- `test_integration.py`: Legacy integration tests (reference)

### Testing Philosophy

**Primary Approach**: Real ComfyUI integration testing
- Use actual ComfyUI components (`ModelSamplingDiscrete`, `ModelSamplingSD3`)
- Test real sigma calculations and boundary logic
- Validate actual model patching interfaces
- Set `COMFYUI_TESTING=1` for conditional server imports

**Avoid elaborate mocks**:
- Tests must validate real ComfyUI integration
- Over-relying on `dry_run=True` bypasses actual sampling
- Mocking core logic validates assumptions, not reality
- Use real ComfyUI objects instead of simplified mocks

### Running Tests

**All tests**:
```bash
../../.venv/bin/python -W ignore::DeprecationWarning -m pytest tests/ -v --tb=short
```

**Focused integration tests**:
```bash
../../.venv/bin/python -W ignore::DeprecationWarning -m pytest tests/test_integration_focused.py -v --tb=short
```

**Individual test modules**:
```bash
../../.venv/bin/python -W ignore::DeprecationWarning -m pytest tests/test_validation.py -v --tb=short
```

**Pre-commit validation** (required):
```bash
python3 -m py_compile nodes.py && ../../.venv/bin/python -W ignore::DeprecationWarning -m pytest tests/test_validation.py::TestDryRunMode::test_dry_run_all_strategies tests/test_integration_focused.py::TestCoreIntegration -v --tb=short
```

### Test Categories

**Unit Tests**: Logic validation without ComfyUI dependencies
**Integration Tests**: Real ComfyUI component testing
**Validation Tests**: Parameter validation and error handling
**Manual Tests**: Full ComfyUI workflow testing

## Code Style and Standards

### Python Standards

**Code formatting**:
- Follow PEP 8 guidelines
- Use descriptive variable names
- Comment complex algorithms
- Document public methods

**Type hints**:
- Use type hints for public interfaces
- Optional for internal methods
- Focus on clarity and maintainability

### ComfyUI Integration

**Node registration**:
```python
NODE_CLASS_MAPPINGS = {
    "TripleKSamplerWan22LightningAdvanced": TripleKSamplerWan22LightningAdvanced,
    "TripleKSamplerWan22Lightning": TripleKSamplerWan22Lightning,
}

NODE_DISPLAY_NAME_MAPPINGS = {
    "TripleKSamplerWan22LightningAdvanced": "TripleKSampler Advanced (Wan2.2-Lightning)",
    "TripleKSamplerWan22Lightning": "TripleKSampler (Wan2.2-Lightning)",
}
```

**Input/Output types**:
- Use standard ComfyUI types
- Maintain compatibility with existing workflows
- Follow ComfyUI naming conventions

### Configuration Management

**TOML configuration**:
```python
# Priority: config.toml -> config.example.toml -> hardcoded defaults
def load_config():
    config_path = Path(__file__).parent / "config.toml"
    example_path = Path(__file__).parent / "config.example.toml"
    # Implementation handles fallback chain
```

**Validation**:
- Validate configuration on load
- Provide clear error messages
- Graceful fallback to defaults

## Frontend Development

### JavaScript UI Extension

**Dynamic parameter visibility**:
```javascript
// Show/hide parameters based on strategy selection
function updateParameterVisibility(strategy) {
    // Implementation in web/triple_ksampler_ui.js
}
```

**Integration points**:
- ComfyUI widget system
- Node parameter updates
- UI state management

## Debugging and Development

### Console Logging

**Log levels**:
- `DEBUG`: Detailed internal calculations
- `INFO`: Essential workflow information
- `WARNING`: Issues and suggestions
- `ERROR`: Critical failures

**Development logging**:
```python
# Use DEBUG level for development
config.toml:
[logging]
level = "DEBUG"
```

### Dry Run Development

**Testing configurations**:
- Use dry run mode for rapid iteration
- Test parameter combinations without sampling
- Validate auto-calculation algorithms

**Debug output**:
- Detailed calculation steps
- Parameter validation results
- Stage configuration analysis

## Contribution Guidelines

### Before Contributing

1. **Read existing code** to understand patterns
2. **Run tests** to ensure nothing is broken
3. **Test manually** in ComfyUI environment
4. **Follow code style** guidelines

### Pull Request Process

1. **Fork repository** and create feature branch
2. **Implement changes** following existing patterns
3. **Add tests** for new functionality
4. **Run full test suite** and ensure all tests pass
5. **Test manually** in ComfyUI environment
6. **Submit pull request** with detailed description

### Code Review Criteria

**Functionality**:
- Does the code work as intended?
- Are edge cases handled properly?
- Is error handling appropriate?

**Quality**:
- Is the code readable and maintainable?
- Are tests comprehensive and realistic?
- Does it follow existing patterns?

**Integration**:
- Is ComfyUI compatibility maintained?
- Do existing workflows continue to work?
- Are performance implications considered?

## Release Process

### Version Management

**Semantic versioning**: MAJOR.MINOR.PATCH
- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

**Version files to update**:
- `pyproject.toml`
- `__init__.py`
- `CHANGELOG.md`

### Testing Before Release

**Comprehensive testing**:
1. Full test suite passes
2. Manual ComfyUI testing
3. Example workflows work
4. No console errors

**Pre-commit validation**:
- Always run pre-commit checks
- Ensure type checking passes
- Validate all functionality

### Git Workflow

**Development branch**: `dev`
- All development work
- Comprehensive test suite
- Development artifacts

**Main branch**: `main`
- Clean, release-only
- Follows ComfyUI custom node standards
- Professional presentation

**Release process**:
1. Complete development on `dev` branch
2. Squash merge to `main` for release
3. Tag release version
4. GitHub Actions handles publishing

## Advanced Development Topics

### Model Compatibility

**Testing with different models**:
- Wan2.2 base models
- Lightning LoRA variants
- Custom trained models

**Sigma shift variations**:
- Different sigma_shift values
- Model-specific optimizations
- Boundary tuning

### Performance Optimization

**Memory management**:
- Efficient model cloning
- Resource cleanup
- Memory leak prevention

**Computation optimization**:
- Auto-calculation efficiency
- Stage transition optimization
- Minimal overhead design

### Extension Points

**Adding new strategies**:
1. Implement strategy logic
2. Add UI integration
3. Update documentation
4. Add comprehensive tests

**Configuration extensions**:
1. Define new config sections
2. Update validation logic
3. Maintain backward compatibility
4. Document new options

---

**Development mastery achieved!** You now have complete understanding of TripleKSampler's architecture and can contribute effectively to its continued evolution.