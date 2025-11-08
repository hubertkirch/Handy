# GPU Setup for Handy on Ubuntu with NVIDIA

## Changes Made
The Parakeet model initialization has been updated to automatically use CUDA on Linux/Windows systems when available. The application will now:

1. **Automatically detect and use CUDA** on Linux/Windows systems
2. **Use Metal acceleration** on macOS systems
3. **Fall back to CPU** if GPU is not available or fails to initialize

## Prerequisites for GPU Acceleration on Ubuntu

### 1. Install NVIDIA Drivers
```bash
# Check if NVIDIA GPU is detected
lspci | grep -i nvidia

# Install NVIDIA drivers
sudo apt update
sudo apt install nvidia-driver-545  # Or latest version

# Reboot after installation
sudo reboot
```

### 2. Install CUDA Toolkit
```bash
# Install CUDA (version 12.x recommended)
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.0-1_all.deb
sudo dpkg -i cuda-keyring_1.0-1_all.deb
sudo apt-get update
sudo apt-get -y install cuda

# Add to PATH
echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
```

### 3. Verify CUDA Installation
```bash
# Check CUDA version
nvcc --version

# Check GPU status
nvidia-smi
```

## Building and Running Handy

### 1. Clean Build
```bash
cd /path/to/Handy
cargo clean
cargo build --release
```

### 2. Environment Variables

You can control GPU usage with the `HANDY_USE_GPU` environment variable:

```bash
# Use GPU (default behavior)
HANDY_USE_GPU=auto cargo tauri dev

# Or explicitly enable GPU
HANDY_USE_GPU=true cargo tauri dev

# Force CPU-only mode
HANDY_USE_GPU=false cargo tauri dev
```

### 3. Running in Production
```bash
# For development
RUST_LOG=debug cargo tauri dev

# For production build
cargo tauri build

# Run the built application with GPU
HANDY_USE_GPU=auto ./src-tauri/target/release/handy
```

## Verifying GPU Usage

### 1. Monitor GPU Usage
While running Handy with the Parakeet model, open a terminal and run:
```bash
watch -n 1 nvidia-smi
```

You should see:
- GPU memory usage increase when the model is loaded
- GPU utilization spike during transcription

### 2. Check Debug Logs
Run with debug logging enabled:
```bash
RUST_LOG=debug HANDY_USE_GPU=auto cargo tauri dev
```

Look for this message in the logs:
```
Attempting to use CUDA execution provider for Parakeet model
```

### 3. Performance Comparison

To verify GPU acceleration is working:

1. **CPU-only benchmark:**
   ```bash
   HANDY_USE_GPU=false cargo tauri dev
   # Transcribe a sample audio and note the time
   ```

2. **GPU-enabled benchmark:**
   ```bash
   HANDY_USE_GPU=auto cargo tauri dev
   # Transcribe the same audio and compare the time
   ```

You should see 2-3x faster transcription with GPU enabled.

## Troubleshooting

### Issue: Model Falls Back to CPU
If the model falls back to CPU despite having CUDA installed:

1. **Check ONNX Runtime CUDA support:**
   ```bash
   ldd src-tauri/target/release/handy | grep cuda
   ```

2. **Ensure CUDA libraries are in LD_LIBRARY_PATH:**
   ```bash
   echo $LD_LIBRARY_PATH
   # Should include /usr/local/cuda/lib64
   ```

3. **Check for CUDA/cuDNN version compatibility:**
   - ONNX Runtime requires specific CUDA versions
   - Check compatibility at: https://onnxruntime.ai/docs/execution-providers/CUDA-ExecutionProvider.html

### Issue: Slower Performance on GPU
This might happen if:
- GPU memory is insufficient (monitor with `nvidia-smi`)
- PCIe bandwidth is limited
- The GPU is older and less optimized for inference

### Issue: Application Crashes
If the application crashes when using GPU:
1. Try updating NVIDIA drivers
2. Ensure CUDA toolkit version matches driver version
3. Check system logs: `journalctl -xe | grep handy`

## Additional Notes

- The int8 quantized Parakeet model is optimized for both CPU and GPU inference
- On systems with limited GPU memory (<4GB), CPU might actually be faster due to memory transfer overhead
- The application will automatically fall back to CPU if GPU initialization fails