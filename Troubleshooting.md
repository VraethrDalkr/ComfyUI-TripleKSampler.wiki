# Troubleshooting

Comprehensive troubleshooting guide for common TripleKSampler issues, with solutions and preventive measures.

## Installation Issues

### Node Doesn't Appear in Browser

**Symptoms**:
- TripleKSampler nodes not visible in node browser
- No "TripleKSampler/sampling" category

**Causes & Solutions**:

**ComfyUI not restarted**:
- **Solution**: Completely restart ComfyUI server
- **Prevention**: Always restart after installing new nodes

**Import errors on startup**:
- **Check**: ComfyUI console for error messages
- **Solution**: Address specific import errors (see below)
- **Prevention**: Verify requirements before installation

**Requirements not installed**:
- **Solution**: Run `pip install -r requirements.txt` in node directory
- **Check**: Ensure using correct Python environment
- **Prevention**: Follow installation guide exactly

### Import Errors on Startup

**Python version incompatibility**:
```
ImportError: ... requires Python 3.9+
```
- **Solution**: Upgrade Python to 3.9 or higher
- **Check**: `python --version` in ComfyUI environment

**Missing TOML support**:
```
ModuleNotFoundError: No module named 'tomli'
```
- **Solution**: `pip install tomli>=1.2.0`
- **Note**: Auto-installed with requirements.txt

**ComfyUI path issues**:
```
ImportError: cannot import name 'KSamplerAdvanced' from 'nodes'
```
- **Solution**: Verify ComfyUI installation is complete
- **Check**: ComfyUI runs normally without TripleKSampler

### Configuration Loading Issues

**Configuration file not found**:
- **Expected**: Auto-creation from template on first run
- **Manual fix**: `cp config.example.toml config.toml`
- **Verify**: File exists in node directory

**TOML syntax errors**:
```
TOMLDecodeError: Invalid TOML syntax
```
- **Solution**: Validate TOML syntax in config.toml
- **Tools**: Online TOML validators
- **Reset**: Copy from config.example.toml if corrupted

## Runtime Issues

### Node Execution Errors

**Model input errors**:
```
TypeError: expected model input
```
- **Solution**: Verify all three models are connected
- **Check**: Base, Lightning High, and Lightning Low model inputs
- **Requirements**: All models must be compatible Wan2.2 split models

**Conditioning input errors**:
```
TypeError: expected conditioning input
```
- **Solution**: Connect positive and negative conditioning
- **Check**: Conditioning outputs from CLIP Text Encode nodes
- **Verify**: Conditioning compatibility with models

**Latent input errors**:
```
TypeError: expected latent input
```
- **Solution**: Connect latent input from VAE Encode or other source
- **Check**: Latent dimensions match model requirements
- **Verify**: Latent format compatibility

### Parameter Validation Errors

**Invalid lightning_start configuration**:
```
ValidationError: lightning_start > 0 requires base_steps >= 1
```
- **Solution**: Set base_steps to positive value or lightning_start to 0
- **Understanding**: Lightning-only mode requires base_steps = 0 or -1

**Invalid switch configuration**:
```
ValidationError: lightning_start cannot exceed switch_step
```
- **Solution**: Ensure switch_step > lightning_start
- **Check**: Auto-calculation results in console
- **Fix**: Adjust parameters or use different switching strategy

**Quality threshold violations**:
```
Warning: Base steps below quality threshold
```
- **Understanding**: Not an error, but quality warning
- **Solution**: Increase base_quality_threshold if needed
- **Options**: Override per-node in Advanced node

### Stage Overlap Warnings

**Stage overlap detected**:
```
Warning: Stage overlap detected between stages
```
- **Understanding**: Stages have overlapping step ranges
- **Impact**: May indicate suboptimal configuration
- **Solutions**:
  - Adjust switching strategy
  - Use auto-calculation (set to -1)
  - Check lightning_start and switch_step values

**Gap between stages**:
```
Warning: Gap detected between stages
```
- **Understanding**: Stages don't cover full denoising range
- **Impact**: Potential quality loss
- **Solutions**:
  - Verify parameter combinations
  - Use dry run to test configurations
  - Check auto-calculation results

## Performance Issues

### Slow Execution

**Large base_steps values**:
- **Cause**: Auto-calculation producing very high base_steps
- **Solution**: Lower base_quality_threshold
- **Alternative**: Set base_steps manually to reasonable value

**Inefficient switching strategy**:
- **Symptom**: Longer execution than expected
- **Check**: Switch timing in console logs
- **Solution**: Experiment with different strategies
- **Optimization**: Use boundary-based strategies

**Memory pressure**:
- **Symptom**: System slowdown during execution
- **Cause**: Multiple large models in memory
- **Solution**: Close other applications or use smaller models
- **Monitoring**: Check system memory usage

### Memory Issues

**Out of memory errors**:
```
RuntimeError: CUDA out of memory
```
- **Solution**: Reduce batch size or model size
- **Alternative**: Use CPU execution if necessary
- **Prevention**: Monitor VRAM usage

**Model loading failures**:
```
MemoryError: Unable to load model
```
- **Solution**: Free memory by closing other applications
- **Check**: Model file integrity
- **Alternative**: Use smaller model variants

## Configuration Issues

### Settings Not Taking Effect

**Configuration not reloaded**:
- **Solution**: Restart ComfyUI after config.toml changes
- **Alternative**: Remove and re-add nodes in workflow
- **Verification**: Check console for configuration loading messages

**Override not working**:
- **Check**: Parameter visibility in Advanced node UI
- **Verify**: Correct parameter is being overridden
- **Solution**: Ensure auto-calculation mode is enabled for overrideable parameters

**Boundary values ignored**:
- **Check**: Using correct switching strategy (T2V/I2V boundary)
- **Verify**: config.toml contains correct boundary values
- **Solution**: Restart ComfyUI after boundary changes

### Logging Issues

**No console output**:
- **Check**: Log level in config.toml
- **Solution**: Set level to "INFO" or "DEBUG"
- **Restart**: ComfyUI after configuration changes

**Too much console output**:
- **Solution**: Set log level to "WARNING" or "ERROR"
- **Alternative**: Use "INFO" for balanced output

## Model Compatibility Issues

### Incorrect Model Types

**Non-Wan2.2 models**:
- **Symptom**: Poor quality or errors
- **Solution**: Use proper Wan2.2 split models
- **Verification**: Check model descriptions and sources

**Incompatible Lightning LoRA**:
- **Symptom**: Unexpected results or errors
- **Solution**: Verify Lightning LoRA compatibility with base models
- **Check**: LoRA loading and application in workflow

**Model version mismatches**:
- **Symptom**: Inconsistent results
- **Solution**: Use matched sets of base and Lightning models
- **Verification**: Check model training bases and versions

### Sigma Shift Issues

**Incorrect sigma_shift values**:
- **Symptom**: Poor quality or oversaturation
- **Solution**: Adjust sigma_shift parameter (try 3.0-7.0 range)
- **Testing**: Use dry run to test different values

**ModelSamplingSD3 compatibility**:
- **Symptom**: Errors related to sigma application
- **Solution**: Verify ComfyUI version supports ModelSamplingSD3
- **Update**: Update ComfyUI if necessary

## Workflow Integration Issues

### Connection Problems

**Socket type mismatches**:
- **Symptom**: Cannot connect nodes
- **Solution**: Verify input/output types match
- **Check**: TripleKSampler uses standard ComfyUI types

**Missing connections**:
- **Symptom**: Execution fails with missing input errors
- **Solution**: Connect all required inputs
- **Reference**: See parameter reference for required connections

### Workflow Compatibility

**Existing workflow conflicts**:
- **Symptom**: Unexpected behavior when adding TripleKSampler
- **Solution**: Verify workflow logic and connections
- **Testing**: Test TripleKSampler in isolation first

**Output format issues**:
- **Symptom**: Downstream nodes fail
- **Check**: TripleKSampler outputs standard LATENT type
- **Solution**: Verify downstream node compatibility

## Debugging Strategies

### Systematic Approach

1. **Isolate the issue**:
   - Test with minimal workflow
   - Remove unnecessary nodes
   - Use known-good inputs

2. **Check console output**:
   - Enable DEBUG logging
   - Look for error messages
   - Note warning messages

3. **Use dry run mode**:
   - Test configurations without sampling
   - Verify parameter validation
   - Check auto-calculation results

4. **Test incrementally**:
   - Start with simple configuration
   - Add complexity gradually
   - Document working configurations

### Diagnostic Information

**When reporting issues, include**:
- ComfyUI version
- TripleKSampler version
- Console error messages
- Node configuration (screenshot)
- Workflow file (if possible)
- System specifications

### Getting Help

**Before asking for help**:
1. Check this troubleshooting guide
2. Search existing issues on GitHub
3. Try basic solutions (restart, reinstall)
4. Gather diagnostic information

**Where to get help**:
- **GitHub Issues**: [Repository Issues](https://github.com/VraethrDalkr/ComfyUI-TripleKSampler/issues)
- **Documentation**: This wiki
- **Community**: ComfyUI Discord/Reddit (tag appropriately)

## Prevention Best Practices

### Installation
- Always follow installation guide exactly
- Verify requirements before installing
- Test with simple workflow first
- Keep ComfyUI updated

### Configuration
- Backup working configurations
- Test changes incrementally
- Use dry run for validation
- Document successful settings

### Usage
- Start with simple configurations
- Understand parameter interactions
- Monitor console output
- Keep model sets organized

### Maintenance
- Regularly update the node
- Clean up old configurations
- Monitor system resources
- Keep documentation bookmarked

---

**Troubleshooting mastery achieved!** You now have the tools to diagnose and resolve any TripleKSampler issues quickly and effectively.