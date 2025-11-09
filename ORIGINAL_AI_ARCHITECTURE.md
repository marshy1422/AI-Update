# Original Pwnagotchi AI Architecture Analysis

## Overview
The original Pwnagotchi uses **A2C (Advantage Actor-Critic)** reinforcement learning with an **LSTM + MLP** neural network architecture implemented in TensorFlow via the `stable_baselines` library.

## Key Components

### 1. Algorithm: A2C (Advantage Actor-Critic)
- **Library**: `stable_baselines` (deprecated, TensorFlow 1.x based)
- **Policy**: `MlpLstmPolicy`
  - MLP (Multi-Layer Perceptron): Processes raw WiFi data into features
  - LSTM (Long Short-Term Memory): Maintains memory of past observations
- **Environment**: Custom OpenAI Gym environment

### 2. State Representation (Observation Space)

The AI observes the WiFi environment through **3 main histogram features**:

```python
# From featurizer.py
observation = [
    # 1. APs (Access Points) per channel - histogram
    state['aps_histogram'],          # Distribution of APs across WiFi channels

    # 2. Stations (Clients) per channel - histogram
    state['sta_histogram'],          # Distribution of clients across channels

    # 3. Peers (other Pwnagotchis) per channel - histogram
    state['peers_histogram'],        # Distribution of peer units

    # Additional normalized features:
    duration_secs / MAX_EPOCH_DURATION,
    inactive_for_epochs / total_epochs,
    active_for_epochs / total_epochs,
    missed_interactions / total_interactions,
    num_hops / total_channels,
    num_deauths / total_interactions,
    num_associations / total_interactions,
    num_handshakes / total_interactions
]
```

**Histogram Size**:
- Standard: 14 channels (2.4 GHz)
- Extended: 196 channels (includes 5 GHz spectrum)

**Total Observation Vector Size**:
- Standard: 14 + 14 + 14 + 8 scalar features = 50 features
- Extended: 196 + 196 + 196 + 8 = 596 features

### 3. Action Space (Policy Parameters)

The AI tunes **WiFi scanning parameters**:

```python
# From gym.py - Environment.params
parameters = [
    'min_rssi',                    # Min signal strength (-200 to -50 dBm)
    'ap_ttl',                      # AP time-to-live (30-600s)
    'sta_ttl',                     # Station time-to-live (60-300s)
    'recon_time',                  # Reconnaissance time (5-60s)
    'max_inactive_scale',          # Inactivity scaling (3-10)
    'recon_inactive_multiplier',   # Recon multiplier (1-3)
    'hop_recon_time',              # Channel hop recon time (5-60s)
    'min_recon_time',              # Min recon time (1-30s)
    'max_interactions',            # Max interactions (1-25)
    'max_misses_for_recon',        # Max misses before recon (3-10)
    'excited_num_epochs',          # Epochs to stay excited (5-30)
    'bored_num_epochs',            # Epochs to stay bored (5-30)
    'sad_num_epochs',              # Epochs to stay sad (5-30)
    '_channel_X'                   # One per supported channel (0 or 1)
]
```

**Action Space**: `MultiDiscrete` - each parameter has its own discrete range

### 4. Reward Function

Primary goal: **Maximize WPA handshake captures**

```python
# From reward.py
reward = h + a + c + b + i + m + s + l

Where:
h = handshakes / total_interactions              # +1.0 max (MAIN REWARD)
a = 0.2 * (active_epochs / total_epochs)         # +0.2 bonus
c = 0.1 * (channel_hops / total_channels)        # +0.1 bonus

b = -0.3 * (blind_epochs / total_epochs)         # -0.3 penalty
m = -0.3 * (missed_interactions / total)         # -0.3 penalty
i = -0.2 * (inactive_epochs / total_epochs)      # -0.2 penalty
s = -0.2 * (sad_epochs / total_epochs)           # -0.2 penalty (if >= 5)
l = -0.1 * (bored_epochs / total_epochs)         # -0.1 penalty (if >= 5)
```

**Reward Range**: (-0.7, 1.02)

### 5. Training Process

```python
# From train.py - AsyncTrainer
class AsyncTrainer:
    def _ai_worker(self):
        # Runs in separate thread
        epochs_per_episode = config['ai']['epochs_per_episode']  # Default: 50

        while True:
            # Random training vs inference based on "laziness" factor
            if random.random() > config['ai']['laziness']:
                # TRAINING MODE
                model.learn(total_timesteps=epochs_per_episode)
                save_model()
            else:
                # INFERENCE MODE (just observe and act)
                action, _ = model.predict(observation)
                observation, reward, done, _ = env.step(action)
```

**Key Training Parameters** (from config):
- `epochs_per_episode`: 50 (treat 50 epochs as 1 training episode)
- `laziness`: 0.95 (5% chance to train each cycle)
- Episode = 50 epochs of real-world WiFi scanning
- Each epoch = few seconds to several minutes

### 6. Storage

**Neural Network**:
- Path: `/root/brain.nn` (TensorFlow model file)
- Saved after each training session

**Metadata**:
- Path: `/root/brain.json`
- Contains:
  ```json
  {
    "born_at": timestamp,
    "epochs_lived": total_epochs,
    "epochs_trained": training_epochs,
    "rewards": {
      "best": float,
      "worst": float
    }
  }
  ```

### 7. Multi-Agent Cooperation

**Innovation**: Two or more Pwnagotchis can learn together
- Detect each other via `peers_histogram`
- Automatically divide channels for optimal coverage
- Share state space but train independently
- Emergence of cooperative behavior

## Technical Challenges

### 1. Loading Time
- **Problem**: TensorFlow takes 10-15 minutes to load on Raspberry Pi Zero W
- **Cause**:
  - Single 1GHz ARM core
  - No hardware floating-point initially in Kali
  - Heavy TensorFlow dependencies
- **Impact**: Major user complaint, led to AI removal in v2.9.x

### 2. Stability Issues
- AI destabilized WiFi firmware
- Dependency conflicts common
- WiFi power saving had to be disabled
- Updates broke existing neural networks

### 3. Resource Constraints
- Pi Zero W: 512MB RAM, 1GHz single-core
- Battery life significantly reduced
- Can't run other intensive tasks simultaneously

### 4. Real-Time Learning Challenge
- Can't replay environment (unlike games/simulations)
- Must learn from single-pass real-world feedback
- Epoch timescale = human timescale (seconds to minutes)
- Solved via episodic training with "laziness factor"

## Plugin System Integration

**Callbacks available**:
```python
on('ai_ready', trainer)
on('ai_training_start', trainer, epochs)
on('ai_training_end', trainer)
on('ai_training_step', trainer, locals, globals)
on('ai_policy', trainer, new_params)
on('ai_best_reward', trainer, reward)
on('ai_worst_reward', trainer, reward)
```

## Dependencies

```python
# From __init__.py
from stable_baselines import A2C
from stable_baselines.common.policies import MlpLstmPolicy
from stable_baselines.common.vec_env import DummyVecEnv
```

**Issues**:
- `stable_baselines` is deprecated (last update 2019)
- Based on TensorFlow 1.x (obsolete)
- No Python 3.9+ support
- Not maintained

## Why AI Was Removed (v2.9.2+)

From `jayofelony/pwnagotchi` maintainer:
1. **Stability** > AI optimization
2. **Battery life** > learning capability
3. **Uptime** > parameter tuning
4. AUTO mode (basic algorithm) works fine without AI
5. User feedback: AI didn't load reliably

## Modernization Opportunities

### Replace stable_baselines → stable-baselines3
- PyTorch-based (faster, better mobile support)
- Actively maintained
- Python 3.8+ support
- Same algorithms (A2C, PPO, SAC)

### Replace TensorFlow → PyTorch
- Faster cold start
- Better Raspberry Pi support
- `torch.compile` optimization
- Smaller memory footprint

### Upgrade Algorithm
- Keep A2C or upgrade to PPO/SAC
- Better sample efficiency
- More stable training

### Offline Training + Deployment
- Train on powerful machine
- Deploy lightweight inference model
- Periodic model updates via sync
- Eliminates on-device training overhead

### Hardware Acceleration
- Raspberry Pi 5 (recommended for AI projects 2024+)
- Google Coral USB Accelerator (Edge TPU)
- Raspberry Pi AI Kit

### Plugin-Based Architecture
- Keep core stable
- AI as optional plugin
- Separate WiFi operations from learning
- Easier maintenance and debugging
