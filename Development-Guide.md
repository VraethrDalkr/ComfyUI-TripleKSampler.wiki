## Requirements

- ComfyUI
- PyTorch
- Standard ComfyUI dependencies

## Code Structure

### Entry Points
- `__init__.py`: Package initialization, node registration, and web directory setup
- `ksampler_nodes.py`: TripleKSampler entry point (native KSampler workflows)
- `wvsampler_nodes.py`: TripleWVSampler entry point (WanVideoWrapper workflows)

### Module Organization (v0.10.0+)
The codebase uses a symmetric architecture with three main packages:

**`triple_ksampler/ksampler/`** - Native KSampler nodes
- `base.py`: TripleKSamplerBase - Core sampling logic
- `advanced.py`: TripleKSamplerAdvanced/Alt - Full control variants
- `simple.py`: TripleKSampler - Simplified interface

**`triple_ksampler/wvsampler/`** - WanVideoWrapper integration nodes
- `base.py`: TripleWVSamplerAdvancedAlt - WanVideoWrapper base
- `advanced.py`: TripleWVSamplerAdvanced - Dynamic UI variant
- `simple.py`: TripleWVSampler - Simplified interface
- `utils.py`: WanVideo lazy loader

**`triple_ksampler/shared/`** - Shared utilities
- `strategies.py`: Strategy calculation (5 Simple, 8 Advanced)
- `alignment.py`: Perfect alignment algorithm
- `validation.py`: Parameter validation
- `models.py`: Model cloning, patching, sigma shifts
- `config.py`: Configuration loading hierarchy
- `logging.py`: Structured logging, toast helpers
- `notifications.py`: Toast notification abstraction
- `strategy_nodes.py`: Switch Strategy utility nodes

### Configuration
- `config.example.toml`: Configuration template with default values

### Frontend
- `web/triple_ksampler_ui.js`: JavaScript for dynamic UI and toast notifications

## Testing

### Manual Testing
To test the nodes are properly loaded:
1. Restart ComfyUI
2. Check console for any import errors
3. Verify nodes appear in the node browser:
   - `TripleKSampler/sampling` - Native KSampler nodes
   - `TripleKSampler/wanvideo` - WanVideoWrapper nodes (if installed)
   - `TripleKSampler/utilities` - Switch Strategy utility nodes

### Automated Testing
The project includes comprehensive test coverage with unit, integration, and regression tests.

- **Run tests**: `pytest tests/ -v`
- **Test fixtures**: `tests/conftest.py` provides ComfyUI integration fixtures

## Contributing

When contributing:
- Follow existing code patterns
- Test thoroughly with ComfyUI
- Update documentation as needed
- Check console for warnings or errors

## File Structure

```
ComfyUI-TripleKSampler/
├── __init__.py                     # Node registration
├── ksampler_nodes.py               # TripleKSampler entry point
├── wvsampler_nodes.py              # TripleWVSampler entry point
├── triple_ksampler/                # Main package
│   ├── ksampler/                   # Native KSampler nodes
│   │   ├── base.py                 # Core sampling logic
│   │   ├── advanced.py             # Advanced variants
│   │   └── simple.py               # Simple variant
│   ├── wvsampler/                  # WanVideoWrapper nodes
│   │   ├── base.py                 # WVSampler base
│   │   ├── advanced.py             # Advanced variant
│   │   ├── simple.py               # Simple variant
│   │   └── utils.py                # WanVideo loader
│   └── shared/                     # Shared utilities
│       ├── strategies.py           # Strategy calculation
│       ├── alignment.py            # Perfect alignment
│       ├── validation.py           # Parameter validation
│       ├── models.py               # Model operations
│       ├── config.py               # Config loading
│       ├── logging.py              # Logging utilities
│       ├── notifications.py        # Toast notifications
│       └── strategy_nodes.py       # Strategy utility nodes
├── config.example.toml             # Configuration template
├── web/
│   └── triple_ksampler_ui.js       # UI enhancements
├── example_workflows/              # Example workflows
├── tests/                          # Test suite
└── requirements.txt                # Dependencies
```