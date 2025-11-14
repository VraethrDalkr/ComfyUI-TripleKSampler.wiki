## Installation Issues

### Nodes don't appear after installation
- Ensure ComfyUI was completely restarted
- Check console for import errors
- Verify `pip install -r requirements.txt` was run successfully

### Import errors on startup
- Check Python version (requires 3.9+)
- Ensure ComfyUI dependencies are installed
- Verify TOML support: `pip install tomli>=1.2.0`

## Runtime Issues

### Node flickering or resizing during execution
- **Solution**: Use **TripleKSampler (Advanced Alt)** instead of Advanced
- The Advanced Alt node has identical functionality with static UI (all parameters always visible)
- Static UI is immune to dynamic UI resize issues

### Parameter validation errors
- Check parameter combinations (see [Advanced Features](Advanced-Features))
- Ensure `lightning_start <= switch_step`
- Use dry run mode (Advanced node) to test configurations

### Configuration not loading
- Verify `config.toml` exists in node directory
- Check TOML syntax for errors
- Restart ComfyUI after configuration changes

### Stage overlap warnings
- Use auto-calculation (set parameters to -1)
- Check `lightning_start` and switching strategy settings
- Review console logs for specific issues

## WanVideoWrapper-Related Issues

### TripleWVSampler nodes not appearing
- **Solution**: Install [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper)
- TripleWVSampler nodes require WanVideoWrapper installation
- Nodes automatically appear/disappear based on WanVideoWrapper availability
- Restart ComfyUI after installing WanVideoWrapper

### WanVideoWrapper import errors
- Check ComfyUI console for specific error messages
- Verify WanVideoWrapper is properly installed in `custom_nodes/` directory
- Ensure WanVideoWrapper dependencies are installed
- See [WanVideoWrapper installation guide](https://github.com/kijai/ComfyUI-WanVideoWrapper)

### TripleWVSampler feature compatibility issues

**IMPORTANT**: ComfyUI-WanVideoWrapper is explicitly a work-in-progress project (perpetually) that receives frequent updates and integrates new features regularly.

**Known Limitations**:
- TripleWVSampler nodes cannot be comprehensively tested with all WanVideoWrapper features
- Some advanced features may not behave correctly with cascaded sampling
- Some features may conflict with Lightning LoRA workflows
- Some features may require specific denoising schedules incompatible with triple-stage sampling
- TripleWVSampler may break with WanVideoWrapper updates that change the sampler interface

**Before reporting TripleWVSampler issues**:
1. Test with the original **WanVideoSampler** node first (not TripleWVSampler)
2. If the issue occurs with WanVideoSampler, report it to [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper/issues)
3. If the issue only occurs with TripleWVSampler, then report it here with:
   - Clear description of the feature being used
   - Confirmation that WanVideoSampler works correctly
   - Console output showing the error

## Model Issues

### Poor quality results
- Verify models are Wan2.2 split models with Lightning LoRA
- Adjust `sigma_shift` parameter (try 3.0-10.0 range)
- Check CFG values (`base_cfg` and `lightning_cfg`)

### Memory errors
- Reduce latent resolution or length
- Use quantized models - see [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) for GGUF quantized Wan 2.2 models
- Close other applications to free memory

## Getting Help

For additional support:
- Check [GitHub Issues](https://github.com/VraethrDalkr/ComfyUI-TripleKSampler/issues)
- Include console output and node configuration when reporting issues
- Verify you're using compatible model types