# Development Guide

## Requirements

- ComfyUI
- PyTorch
- Standard ComfyUI dependencies

## Code Structure

- `__init__.py`: Package initialization, node registration, and web directory setup
- `nodes.py`: Main implementation with clean inheritance hierarchy:
  - `TripleKSamplerWan22Base`: Shared functionality and core sampling logic
  - `TripleKSamplerWan22LightningAdvanced`: Advanced node with full parameter control
  - `TripleKSamplerWan22Lightning`: Simple node with streamlined interface
- `config.example.toml`: Configuration template with default values
- `web/triple_ksampler_ui.js`: JavaScript for dynamic UI parameter visibility

## Testing

To test the nodes are properly loaded:
1. Restart ComfyUI
2. Check console for any import errors
3. Verify nodes appear in the node browser under `TripleKSampler/sampling`

## Contributing

When contributing:
- Follow existing code patterns
- Test thoroughly with ComfyUI
- Update documentation as needed
- Check console for warnings or errors

## File Structure

```
ComfyUI-TripleKSampler/
├── __init__.py              # Node registration
├── nodes.py                 # Main implementation
├── config.example.toml      # Configuration template
├── web/
│   └── triple_ksampler_ui.js # UI enhancements
├── example_workflows/       # Example workflows
└── requirements.txt         # Dependencies
```