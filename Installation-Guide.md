# Installation Guide

## Prerequisites

- ComfyUI installed and working
- Python 3.9 or higher

## Installation Steps

1. **Clone this repository** to your ComfyUI custom_nodes directory:
   ```bash
   cd ComfyUI/custom_nodes/
   git clone https://github.com/VraethrDalkr/ComfyUI-TripleKSampler.git
   ```

2. **Install requirements** (for TOML configuration support):
   ```bash
   cd ComfyUI-TripleKSampler
   pip install -r requirements.txt
   ```

3. **Restart ComfyUI**

4. **Verify installation**: The nodes will appear under `TripleKSampler/sampling` category

## Verification

After restart, you should see:
- `TripleKSampler (Wan2.2-Lightning)` - Simple node with smart defaults
- `TripleKSampler Advanced (Wan2.2-Lightning)` - Advanced node with full control

## Next Steps

- Read [Configuration Guide](Configuration-Guide) to set up TOML configuration
- Check [Parameter Reference](Parameter-Reference) for parameter details
- See example workflows in the `example_workflows/` directory

## Troubleshooting Installation

If nodes don't appear:
- Ensure ComfyUI was completely restarted
- Check console for import errors
- Verify requirements.txt was installed correctly

For more issues, see [Troubleshooting](Troubleshooting).