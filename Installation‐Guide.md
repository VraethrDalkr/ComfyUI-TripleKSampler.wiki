# Installation Guide

Complete instructions for installing and setting up ComfyUI-TripleKSampler.

## Prerequisites

- **ComfyUI** - Must be installed and working
- **Python** - Version 3.9 or higher
- **PyTorch** - Standard ComfyUI dependencies

## Installation Methods

### Method 1: Git Clone (Recommended)

1. **Navigate to custom nodes directory**
   ```bash
   cd ComfyUI/custom_nodes/
   ```

2. **Clone the repository**
   ```bash
   git clone https://github.com/VraethrDalkr/ComfyUI-TripleKSampler.git
   ```

3. **Install dependencies**
   ```bash
   cd ComfyUI-TripleKSampler
   pip install -r requirements.txt
   ```

4. **Restart ComfyUI**
   - Completely restart ComfyUI server
   - Refresh browser if using web interface

### Method 2: ComfyUI Manager

1. **Open ComfyUI Manager**
2. **Search for "TripleKSampler"**
3. **Install the node**
4. **Restart ComfyUI**

## Verification

After installation and restart:

1. **Check Console Output**
   - Look for successful node registration messages
   - No import errors should appear

2. **Verify Node Availability**
   - Nodes appear under `TripleKSampler/sampling` category
   - Both variants should be available:
     - `TripleKSampler (Wan2.2-Lightning)`
     - `TripleKSampler Advanced (Wan2.2-Lightning)`

3. **Test Basic Functionality**
   - Add a node to your workflow
   - Verify all input/output sockets are available
   - Parameters display correctly

## Configuration Setup

### Automatic Configuration (Recommended)

1. **First Run Initialization**
   - The node automatically creates `config.toml` from template
   - Default values are applied immediately

2. **Verify Configuration**
   - Check that `config.toml` exists in the node directory
   - Default values should be loaded

### Manual Configuration (Optional)

1. **Copy Template**
   ```bash
   cd ComfyUI-TripleKSampler
   cp config.example.toml config.toml
   ```

2. **Edit Configuration**
   ```bash
   # Edit with your preferred editor
   nano config.toml
   ```

3. **Restart ComfyUI**
   - Required for configuration changes to take effect

See [Configuration Guide](Configuration-Guide) for detailed configuration options.

## Troubleshooting Installation

### Common Issues

**Node doesn't appear in browser**
- Ensure ComfyUI was completely restarted
- Check console for import errors
- Verify requirements.txt was installed

**Import errors on startup**
- Check Python version compatibility (3.9+)
- Verify PyTorch installation
- Ensure ComfyUI virtual environment is active

**Configuration not loading**
- Check file permissions on config.toml
- Verify TOML syntax (no syntax errors)
- Restart ComfyUI after configuration changes

### Getting Help

If installation issues persist:

1. **Check existing issues** - [GitHub Issues](https://github.com/VraethrDalkr/ComfyUI-TripleKSampler/issues)
2. **Create new issue** - Include console output and system details
3. **Verify ComfyUI version** - Ensure compatibility

## Next Steps

After successful installation:

1. **Read [Parameter Reference](Parameter-Reference)** - Understand available parameters
2. **Review [Configuration Guide](Configuration-Guide)** - Customize settings
3. **Explore [Model Switching Strategies](Model-Switching-Strategies)** - Choose optimal strategy
4. **Test workflows** - Use example workflows as starting points

---

**Installation complete!** Your TripleKSampler nodes are ready for professional triple-stage sampling workflows.