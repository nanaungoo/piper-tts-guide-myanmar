# Module 9: Source Code မှ Build ခြင်း

> Piper TTS ကို source code မှ build လုပ်ပုံကို ရှင်းလင်းထားပါသည်။

## Prerequisites

### System Dependencies

```bash
sudo apt-get install build-essential cmake ninja-build python3-dev
```

### Python Dependencies

```bash
pip install build scikit-build-core
```

## Build Steps

### Step 1: Clone Repository

```bash
git clone https://github.com/OHF-Voice/piper1-gpl.git
cd piper1-gpl
```

### Step 2: Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3: Install Dependencies

```bash
# Development install
pip install -e .[dev]

# Training dependencies
pip install -e '.[train]'
```

### Step 4: Build Extension

```bash
# Dev build
python3 setup.py build_ext --inplace

# Or use script
./script/dev_build
```

### Step 5: Verify

```bash
python3 -m piper --help
```

## Build System

Piper သည် [scikit-build-core](https://github.com/scikit-build/scikit-build-core) နှင့် [CMake](https://cmake.org/) ကို အသုံးပြုပါသည်။

### Architecture

```
piper1-gpl/
├── src/
│   ├── piper/              # Python package
│   │   ├── __init__.py
│   │   ├── tts.py          # Core TTS logic
│   │   ├── http_server.py  # HTTP API
│   │   └── train/          # Training code
│   ├── espeakbridge.c      # espeak-ng C bridge
│   └── CMakeLists.txt
├── CMakeLists.txt          # Top-level CMake
├── pyproject.toml          # Python build config
└── setup.py                # Setup script
```

### espeak-ng Integration

Piper သည် espeak-ng ကို Python bridge ဖြင့် embed လုပ်ပါသည်:

- **espeakbridge.c** - C extension ဖြင့် espeak-ng ချိတ်ဆက်ခြင်း
- **Limited API** - Python stable ABI အသုံးပြုခြင်း
- **`espeak_TextToPhonemesWithTerminator`** - Phonemization function

### Why Embed espeak-ng？

- **Punctuation Handling** - Punctuation marks ကို phonemes အဖြစ် pass လုပ်ခြင်း
- **Terminator Detection** - Sentence endings (`.`, `?`, `!`) detect လုပ်ခြင်း
- **Stable ABI** - Python version အလိုက် build မလိုအပ်ခြင်း

## Building Wheels

```bash
# Wheel build
python3 -m build

# Output
ls dist/
# piper_tts-1.0.0-cp310-cp310-linux_x86_64.whl
```

## Manual CMake Build

```bash
# CMake configure
cmake -Bbuild -DCMAKE_INSTALL_PREFIX=/usr

# Build
cmake --build build

# Install
sudo cmake --install build
```

## Development Workflow

### Code Changes

```bash
# Edit source
vim src/piper/tts.py

# Rebuild extension
python3 setup.py build_ext --inplace

# Test
python3 -m piper --help
```

### Testing

```bash
# Run tests
pytest

# With coverage
pytest --cov=piper
```

## Dependencies

### Core Dependencies

| Package | ရှင်းလင်းချက် |
|---------|-------------|
| `onnxruntime` | Model inference engine |
| `espeak-ng` | Phonemization |
| `numpy` | Audio processing |

### Optional Dependencies

| Package | ရှင်းလင်းချက် |
|---------|-------------|
| `onnxruntime-gpu` | GPU acceleration |
| `flask` / `starlette` | HTTP server |
| `pytorch-lightning` | Training |

## Platform-Specific Notes

### Linux

```bash
# Dependencies
sudo apt-get install build-essential cmake ninja-build python3-dev espeak-ng

# Build
pip install -e .[dev]
```

### macOS

```bash
# Dependencies (Homebrew)
brew install cmake ninja espeak-ng

# Build
pip install -e .[dev]
```

### Windows

```powershell
# Visual Studio Build Tools required
# CMake and Ninja required

pip install -e .[dev]
```

## Cross Compilation

```bash
# ARM64 cross compile
cmake -Bbuild \
    -DCMAKE_TOOLCHAIN_FILE=cmake/aarch64-linux-gnu.cmake \
    -DNativeBuild_DIR=build-native/src
cmake --build build
```

## Debugging

### Debug Build

```bash
cmake -Bbuild -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

### Logging

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

## CI/CD

### GitHub Actions

```yaml
name: Build
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      - run: pip install -e .[dev]
      - run: pytest
```

## Troubleshooting

### Build Errors

```bash
# CMake version check
cmake --version

# Ninja version check
ninja --version

# Python version check
python3 --version
```

### espeak-ng Not Found

```bash
# Install espeak-ng
sudo apt-get install espeak-ng

# Check installation
espeak-ng --version
```

### Extension Build Fails

```bash
# Clean build
rm -rf build/
python3 setup.py build_ext --inplace
```

---

**နောက်တစ်ဆင့်**: [Module 10: Voice Training](10-training.md)
