# ComfyUI-TripleKSampler Wiki

Welcome to the comprehensive documentation for ComfyUI-TripleKSampler - professional triple-stage sampling nodes for Wan2.2 split models with Lightning LoRA integration.

*📁 Wiki workspace now located in project root for better development workflow*

## Quick Navigation

### 🚀 Getting Started
- **[Installation Guide](Installation-Guide)** - Complete setup instructions
- **[Configuration Guide](Configuration-Guide)** - TOML configuration setup

### 📖 Core Documentation
- **[Parameter Reference](Parameter-Reference)** - Complete parameter documentation
- **[Model Switching Strategies](Model-Switching-Strategies)** - Strategy explanations and examples

### 🔧 Advanced Usage
- **[Advanced Features](Advanced-Features)** - Edge cases, dry-run mode, special configurations
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### 👨‍💻 Development
- **[Development Guide](Development-Guide)** - Code structure and testing

## Overview

TripleKSampler provides two powerful node variants for sophisticated multi-stage sampling workflows:

### TripleKSampler (Simple)
- **Best for**: Most users
- **Features**: Smart defaults, auto-calculation, streamlined interface
- **Philosophy**: Professional results with minimal configuration

### TripleKSampler Advanced
- **Best for**: Power users and experimenters
- **Features**: Full parameter control, 5 switching strategies, dry-run testing
- **Philosophy**: Complete flexibility and testing capabilities

## Key Concepts

### Triple-Stage Architecture
1. **Base Denoising** - High-noise model processing with configurable CFG
2. **Lightning High Model** - Lightning LoRA high-model processing
3. **Lightning Low Model** - Lightning LoRA low-model refinement

### Design Philosophy
TripleKSampler separates step resolution from denoising percentage. The base model receives higher step resolution while Lightning stages use their native low steps schedule, optimized for their respective training approaches.

## Quick Links

- **[Repository](https://github.com/VraethrDalkr/ComfyUI-TripleKSampler)** - Main GitHub repository
- **[Issues](https://github.com/VraethrDalkr/ComfyUI-TripleKSampler/issues)** - Bug reports and feature requests
- **[License](https://github.com/VraethrDalkr/ComfyUI-TripleKSampler/blob/main/LICENSE)** - Apache 2.0 License

---

*This wiki is your comprehensive guide to mastering TripleKSampler. Use the navigation above to find exactly what you need.*