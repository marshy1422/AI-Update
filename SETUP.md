# Development Environment Setup

## System Information
- **OS**: Kali Linux 6.16.8+kali-amd64
- **Python**: 3.13.9
- **pip**: 25.2
- **Target Hardware**: Raspberry Pi Zero 2W (ARM64)

## Development Machine Setup

### 1. Create Virtual Environment

```bash
cd ~/pwnagotchi-ai-project/modern-ai
python3 -m venv venv
source venv/bin/activate
```

### 2. Upgrade pip

```bash
pip install --upgrade pip setuptools wheel
```

### 3. Install Dependencies

**For x86_64 development machine:**
```bash
pip install -r requirements.txt
```

**Note**: Some packages may need platform-specific installation for ARM.

## Raspberry Pi Zero 2W Setup

### System Requirements
- **OS**: Raspberry Pi OS 64-bit (Bookworm recommended)
- **Python**: 3.9+ (3.11+ preferred)
- **RAM**: 512MB (close unnecessary services)
- **Storage**: 2GB+ free space

### PyTorch Installation (ARM64)

PyTorch wheels for ARM are available:

```bash
# On Pi Zero 2W
pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

### Stable-Baselines3 Installation

```bash
pip3 install stable-baselines3
```

### Performance Optimization

```bash
# Reduce memory usage
export PYTORCH_JIT=0  # Disable JIT if memory constrained
export OMP_NUM_THREADS=4  # Use all 4 cores

# Swap space (if needed)
sudo dphys-swapfile swapoff
sudo nano /etc/dphys-swapfile  # Set CONF_SWAPSIZE=1024
sudo dphys-swapfile setup
sudo dphys-swapfile swapon
```

## Testing Environment

### Quick Test

```bash
python3 << EOF
import torch
print(f"PyTorch version: {torch.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"CPU threads: {torch.get_num_threads()}")

import gymnasium as gym
print(f"Gymnasium version: {gym.__version__}")

from stable_baselines3 import A2C
print("Stable-Baselines3 imported successfully")
EOF
```

Expected output:
```
PyTorch version: 2.x.x
CUDA available: False
CPU threads: 4
Gymnasium version: 0.x.x
Stable-Baselines3 imported successfully
```

## Next Steps

1. Implement core AI components
2. Create Gymnasium environment
3. Build neural network
4. Test on development machine
5. Cross-compile/test on Pi Zero 2W

## Troubleshooting

### PyTorch Install Fails
- Try CPU-only version: `--index-url https://download.pytorch.org/whl/cpu`
- Check Python version compatibility

### Out of Memory on Pi
- Close unnecessary services
- Increase swap space
- Use model quantization
- Consider Pi 4/5 instead

### Import Errors
- Ensure virtual environment is activated
- Check package versions: `pip list`
- Reinstall dependencies: `pip install -r requirements.txt --force-reinstall`
