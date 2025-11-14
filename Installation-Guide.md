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

4. **Verify installation**: The nodes will appear under `TripleKSampler` category

## Optional Dependencies

### WanVideoWrapper Integration (TripleWVSampler nodes)

To enable TripleWVSampler nodes for WanVideoWrapper workflows:

1. **Install [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper)** - Follow installation instructions at their repository

2. **Restart ComfyUI**

3. **Verify**: If WanVideoWrapper is properly installed, you'll see:
   - Console message: `[TripleKSampler] ✓ WanVideo wrapper available - TripleWVSampler nodes registered`
   - Additional nodes appear under `TripleKSampler/wanvideo` category

**Note**: TripleWVSampler nodes automatically appear/disappear based on WanVideoWrapper availability. No manual configuration needed.

## Verification

After restart, you should see:
- `TripleKSampler (Simple)` - Simple node with smart defaults
- `TripleKSampler (Advanced)` - Advanced node with full control
- `TripleKSampler (Advanced Alt)` - Advanced node with static UI
- `Switch Strategy (Simple)` and `Switch Strategy (Advanced)` - Strategy utility nodes

If WanVideoWrapper is installed, you'll also see:
- `TripleWVSampler (Simple)`, `TripleWVSampler (Advanced)`, `TripleWVSampler (Advanced Alt)`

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