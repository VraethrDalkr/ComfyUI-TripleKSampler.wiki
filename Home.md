# ComfyUI-TripleKSampler Wiki

Triple-stage sampling nodes for ComfyUI, specifically designed for Wan2.2 split models with Lightning LoRA integration.

## Quick Navigation

### 🚀 Getting Started
- **[Installation Guide](Installation-Guide)** - Setup instructions
- **[Configuration Guide](Configuration-Guide)** - TOML configuration

### 📖 Documentation
- **[Parameter Reference](Parameter-Reference)** - Complete parameter guide
- **[Model Switching Strategies](Model-Switching-Strategies)** - Switching strategies explained (5 for Simple, 8 for Advanced)

### 🔧 Advanced
- **[Advanced Features](Advanced-Features)** - Edge cases and special modes
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### 👨‍💻 Development
- **[Development Guide](Development-Guide)** - Code structure and testing

## Overview

This package provides triple-stage sampling workflow that implements:

1. **Base Denoising** - High-noise model processing with configurable CFG
2. **Lightning High Model** - Lightning LoRA high-model processing
3. **Lightning Low Model** - Lightning LoRA low-model refinement

The nodes clone and patch models with sigma shift for optimal sampling without mutating the original models.

**Node Variants**: Available in both native KSampler and WanVideoWrapper integration versions. WanVideoWrapper nodes (TripleWVSampler) require [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) installation.

> **⚠️ WanVideoWrapper Limitations**: ComfyUI-WanVideoWrapper is a work-in-progress project that receives frequent updates. TripleWVSampler nodes cannot be comprehensively tested with all WanVideoWrapper features. Some advanced features may not behave correctly with cascaded sampling, may conflict with Lightning LoRA workflows, or may require specific denoising schedules incompatible with triple-stage sampling. Before reporting issues with TripleWVSampler nodes, always test with the original WanVideoSampler node first to confirm the issue is specific to TripleWVSampler. See [Troubleshooting](Troubleshooting) for details.

## Node Types

### TripleKSampler (Simple)
- **Streamlined Interface**: Essential parameters with smart defaults
- **Auto-computed base_steps**: Uses quality threshold-based calculation
- **Same Functionality**: Uses the same algorithm as the Advanced node

### TripleKSampler (Advanced)
- **Full Parameter Control**: Every aspect configurable
- **8 Switching Strategies**: Includes refined variants for perfect boundary alignment
- **Dynamic UI**: Parameters show/hide based on selected strategy
- **Dry Run Button**: Test configurations without sampling

### TripleKSampler (Advanced Alt)
- **Full Parameter Control**: Same features as Advanced node
- **8 Switching Strategies**: All switching strategies available
- **Static UI**: All parameters always visible (no dynamic show/hide)
- **Use When**: Dynamic UI causes flickering or resize issues

### TripleWVSampler (Simple)
- **WanVideoWrapper Integration**: For WanVideoWrapper workflows
- **Streamlined Interface**: Essential parameters with smart defaults
- **Same Core Features**: All TripleKSampler features with WanVideoWrapper compatibility

### TripleWVSampler (Advanced)
- **WanVideoWrapper Integration**: For WanVideoWrapper workflows
- **Full Parameter Control**: Every aspect configurable
- **8 Switching Strategies**: Includes refined variants
- **Dynamic UI**: Parameters show/hide based on selected strategy

### TripleWVSampler (Advanced Alt)
- **WanVideoWrapper Integration**: For WanVideoWrapper workflows
- **Full Parameter Control**: Same features as WVSampler Advanced
- **Static UI**: All parameters always visible
- **Use When**: Dynamic UI causes flickering or resize issues

## Why TripleKSampler vs Multiple KSamplers?

TripleKSampler separates step resolution from denoising percentage. The base model receives higher step resolution while Lightning stages use their native low steps schedule. This approach considers that base models were designed for longer step sequences, while Lightning LoRAs are optimized for fewer steps.

---

*Navigate to the sections above for detailed documentation on installation, configuration, and usage.*