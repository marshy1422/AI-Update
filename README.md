# Modern Pwnagotchi AI

Cutting-edge reinforcement learning AI for Pwnagotchi using PyTorch and Stable-Baselines3.

## Project Goal

Restore and modernize the AI component removed from Pwnagotchi v2.9.2+, using state-of-the-art deep learning frameworks optimized for Raspberry Pi Zero 2W.

## Key Features

- **PyTorch-based**: Faster loading than TensorFlow
- **Stable-Baselines3**: Modern, maintained RL library
- **Plugin Architecture**: Non-invasive, optional integration
- **Offline Training**: Train on powerful machines, deploy to Pi
- **Hardware Acceleration**: Support for Coral TPU, Pi 5
- **Compatible**: Works with jayofelony/pwnagotchi v2.9.5+

## Architecture

```
modern-ai/
├── src/
│   ├── ai/              # Core AI implementation
│   │   ├── environment.py   # Gymnasium environment
│   │   ├── featurizer.py    # State processing
│   │   ├── reward.py        # Reward function
│   │   ├── trainer.py       # Training loop
│   │   └── model.py         # Neural network
│   ├── plugin/          # Pwnagotchi plugin interface
│   │   └── modern_ai.py     # Plugin entry point
│   └── tests/           # Unit tests
├── requirements.txt     # Python dependencies
└── README.md
```

## Hardware Target

- **Primary**: Raspberry Pi Zero 2W (64-bit, quad-core)
- **Alternative**: Pi 4, Pi 5 (better performance)
- **Storage**: SD card with 8GB+ free space
- **Optional**: Google Coral USB Accelerator

## Improvements Over Original

| Original (TensorFlow) | Modern (PyTorch) |
|----------------------|------------------|
| stable_baselines (deprecated) | Stable-Baselines3 (active) |
| TensorFlow 1.x | PyTorch 2.0+ |
| 10-15min cold start | <5min target |
| Core integration | Plugin-based |
| On-device training only | Offline + online training |
| WiFi instability | Isolated execution |

## Installation (Coming Soon)

```bash
# On your development machine
git clone https://github.com/YOUR_USERNAME/pwnagotchi-modern-ai
cd pwnagotchi-modern-ai
pip install -r requirements.txt

# Train model
python -m src.ai.trainer --mode train

# Deploy to Pwnagotchi
scp model.pth pi@pwnagotchi.local:~/
```

## Development Status

- [x] Research original architecture
- [x] Analyze AI removal reasons
- [x] Design modern architecture
- [ ] Implement Gymnasium environment
- [ ] Build PyTorch neural network
- [ ] Create SB3 trainer
- [ ] Develop plugin interface
- [ ] Test on Pi Zero 2W
- [ ] Optimize performance
- [ ] Documentation

## Technical Details

### Algorithm
- **Primary**: A2C (Advantage Actor-Critic) - maintains compatibility
- **Alternative**: PPO (better sample efficiency), SAC (continuous actions)

### Neural Network
- **Policy**: LSTM + MLP (same as original)
- **Framework**: PyTorch 2.0+
- **Optimization**: torch.compile for speed

### State Space (Observation)
- APs per channel histogram
- Stations per channel histogram
- Peers per channel histogram
- Temporal features (activity, duration, etc.)

### Action Space (Policy)
- WiFi scanning parameters (RSSI, TTLs, recon times)
- Channel selection
- Emotion thresholds

### Reward Function
- Primary: Handshake capture rate
- Bonuses: Activity, channel coverage
- Penalties: Inactivity, missed interactions, negative emotions

## Contributing

This project is under active development. Contributions welcome!

## License

GPL-3.0 (matching Pwnagotchi)

## Credits

- Original Pwnagotchi: evilsocket
- Current firmware: jayofelony
- AI research: aluminum-ice fork
- Modern implementation: gotya (marshy1422)
