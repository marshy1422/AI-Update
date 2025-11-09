# AI Removal Analysis - jayofelony/pwnagotchi

## What Was Removed

### Files Deleted from `/pwnagotchi/ai/`:
1. **`__init__.py`** - AI loader and dependency bootstrap
2. **`train.py`** - AsyncTrainer class, training loop, model saving
3. **`gym.py`** - OpenAI Gym environment, state/action spaces
4. **`featurizer.py`** - State observation processing
5. **`parameter.py`** - Parameter definitions and ranges
6. **`utils.py`** - AI utility functions

### Files Kept:
1. **`epoch.py`** - Epoch tracking (needed for AUTO mode)
2. **`reward.py`** - Reward function (for statistics/monitoring)

## What This Means

**Removed Capabilities:**
- ❌ TensorFlow/stable_baselines integration
- ❌ A2C algorithm training
- ❌ Neural network (LSTM + MLP)
- ❌ Dynamic parameter tuning
- ❌ Policy learning
- ❌ Model saving/loading

**Retained Capabilities:**
- ✅ Epoch state tracking
- ✅ Reward calculation (for stats)
- ✅ AUTO mode (hardcoded algorithm)
- ✅ Handshake capture
- ✅ Channel hopping
- ✅ Emotion states (sad, bored, excited)

## Branch: `noai`

The current firmware works on a dedicated `noai` branch, indicating this is a permanent architectural decision, not a temporary removal.

## Key Changes

### Type Hints Added
The reward.py was modernized with Python type hints:
```python
# Old (original):
def __call__(self, epoch_n, state):

# New (current):
def __call__(self, epoch_n: float, state: dict[str, float]) -> float:
```

This suggests ongoing active development and modernization.

## Impact on Our Project

### Good News:
1. **Clean separation**: AI was modular, easy to add back
2. **Reward function preserved**: We can reuse the same reward logic
3. **Epoch tracking intact**: State collection still works
4. **Type hints**: Modern Python practices being adopted

### What We Need to Recreate:
1. **Environment** (`gym.py`):
   - OpenAI Gym wrapper
   - State observation space
   - Action space (parameters)
   - Step/reset logic

2. **Featurizer** (`featurizer.py`):
   - Convert raw epoch data → neural network input
   - Histogram processing
   - Feature normalization

3. **Parameter System** (`parameter.py`):
   - Define tunable parameters
   - Value ranges and discretization
   - Policy → parameter conversion

4. **Trainer** (`train.py`):
   - Training loop
   - Model save/load
   - Statistics tracking
   - Plugin callbacks

5. **Loader** (`__init__.py`):
   - Modern dependencies (PyTorch, SB3)
   - Fast loading
   - Error handling

## Architecture Decision

The firmware now uses **AUTO mode only**:
- Hardcoded WiFi parameters
- No dynamic optimization
- Simpler, more stable
- Better battery life
- Faster startup

## Our Modern AI Approach

We'll build a **plugin-based AI system** that:

### Advantages Over Original:
1. **Non-invasive**: Doesn't modify core firmware
2. **Optional**: Can be disabled without breaking anything
3. **Isolated**: AI crashes don't crash Pwnagotchi
4. **Upgradeable**: Easy to swap AI models
5. **Compatible**: Works with latest jayofelony firmware

### Modern Stack:
- **PyTorch** instead of TensorFlow (faster loading)
- **Stable-Baselines3** instead of stable_baselines (maintained)
- **Plugin architecture** instead of core integration
- **Offline training** option (train on PC, deploy to Pi)
- **Hardware acceleration** support (Coral TPU, Pi 5)

## Next Steps

1. ✅ Understand what was removed
2. ⏭️ Set up modern Python environment
3. ⏭️ Recreate gym environment with PyTorch
4. ⏭️ Implement featurizer
5. ⏭️ Build SB3-based trainer
6. ⏭️ Create plugin interface
7. ⏭️ Test on Pi Zero 2W
