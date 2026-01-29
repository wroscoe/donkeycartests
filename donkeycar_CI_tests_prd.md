# Product Requirements Document
## Donkeycar CI/CD Docker Image for Raspberry Pi Hardware Testing

| Field | Value |
|-------|-------|
| Version | 1.0 |
| Date | 2025-01-24 |
| Status | Draft |
| Author | Will |

---

## 1. Executive Summary

This document outlines the requirements for a Docker image designed to run automated tests for the Donkeycar project on Raspberry Pi hardware. The primary goal is to enable continuous integration testing that validates both functional correctness and performance characteristics (FPS, processing latency) after each commit to the repository.

---

## 2. Problem Statement

Currently, the Donkeycar project lacks:

- Automated hardware-in-the-loop testing on actual Raspberry Pi devices
- Performance regression detection for camera FPS and inference speed
- Containerized test environment ensuring reproducibility across Pi hardware
- CI pipeline integration for hardware validation post-commit

---

## 3. Goals & Objectives

### 3.1 Primary Goals

1. Create a reproducible Docker image for Donkeycar testing on Raspberry Pi
2. Enable automated test execution triggered by repository commits
3. Measure and report performance metrics (FPS, latency, throughput)
4. Detect performance regressions between commits

### 3.2 Success Metrics

| Metric | Target | Priority |
|--------|--------|----------|
| Test suite execution time | < 15 minutes | High |
| Camera FPS measurement accuracy | ± 1 FPS | High |
| Inference latency measurement | ± 5ms | High |
| Hardware detection reliability | > 99% | Critical |
| Docker image size | < 4GB | Medium |

---

## 4. Target Hardware & Environment

### 4.1 Supported Raspberry Pi Models

| Model | RAM | Support Level | Notes |
|-------|-----|---------------|-------|
| Raspberry Pi 5 | 4GB / 8GB | Primary | Recommended |
| Raspberry Pi 4B | 4GB / 8GB | Primary | Most common |
| Raspberry Pi 4B | 2GB | Secondary | Limited tests |

### 4.2 Required Hardware Interfaces

| Interface | Device Path(s) | Purpose |
|-----------|----------------|---------|
| CSI Camera | `/dev/video0`, `/dev/media*` | Camera capture testing |
| I2C Bus | `/dev/i2c-1` | PCA9685 servo controller |
| GPIO | `/dev/gpiomem` | Direct pin control |
| DMA Heap | `/dev/dma_heap/*` | Camera buffer allocation |
| SPI (optional) | `/dev/spidev0.*` | Additional sensors |

### 4.3 Host OS Requirements

- Raspberry Pi OS Bookworm (64-bit) or newer
- Docker Engine 24.0+ installed
- I2C enabled via raspi-config
- Legacy camera disabled (libcamera stack active)

---

## 5. Functional Requirements

### 5.1 Docker Image Requirements

**R1. Base Image:** Use Raspberry Pi OS Bookworm-based image for maximum hardware compatibility

**R2. Python Environment:** Python 3.11+ with virtual environment, matching Donkeycar 5.x requirements

**R3. Camera Stack:** Include libcamera, picamera2, and all required dependencies

**R4. ML Frameworks:** TensorFlow Lite and/or PyTorch for inference testing

**R5. Hardware Libraries:** RPi.GPIO, pigpio, smbus2, adafruit-circuitpython-pca9685

**R6. Test Framework:** pytest with hardware-specific fixtures and markers

**R7. Donkeycar Installation:** Install donkeycar from the repository being tested (mounted volume or cloned)

### 5.2 Test Categories

#### 5.2.1 Unit Tests
- All existing donkeycar unit tests
- Hardware abstraction layer tests (mocked and real)
- Configuration parsing and validation

#### 5.2.2 Hardware Integration Tests
- Camera initialization and frame capture
- I2C device detection (PCA9685 at 0x40)
- PWM signal generation verification
- GPIO read/write operations

#### 5.2.3 Performance Tests

| Test | Baseline Target | Measurement Method |
|------|-----------------|-------------------|
| Camera FPS (640x480) | >= 20 FPS | Frame timestamp analysis |
| Camera FPS (320x240) | >= 30 FPS | Frame timestamp analysis |
| Model inference (Linear) | < 50ms | Time per prediction |
| Model inference (CNN) | < 100ms | Time per prediction |
| Full pipeline latency | < 150ms | Input to output timing |
| Memory usage (idle) | < 500MB | RSS measurement |
| Memory usage (driving) | < 1.5GB | Peak RSS measurement |

### 5.3 CI Pipeline Integration

**R8. Trigger:** Tests run on push to main/dev branches and on pull requests

**R9. Self-hosted Runner:** GitHub Actions self-hosted runner on dedicated Pi hardware

**R10. Artifact Collection:** Store test results, performance metrics, and logs as workflow artifacts

**R11. Regression Detection:** Compare performance metrics against baseline; fail if degradation > 10%

**R12. Reporting:** Generate JUnit XML for test results, JSON for performance metrics

---

## 6. Technical Design

### 6.1 Docker Configuration

The container must be run with specific flags to enable hardware access:

```bash
docker run --privileged --network=host \
  -v /dev:/dev \
  -v /run/udev:/run/udev:ro \
  -v /usr/lib:/usr/lib:ro \
  --tmpfs /dev/shm:exec \
  donkeycar-ci:latest
```

### 6.2 Directory Structure

```
donkeycar-ci/
├── Dockerfile
├── docker-compose.yml
├── scripts/
│   ├── run-tests.sh
│   ├── benchmark.py
│   └── hardware-check.py
├── tests/
│   ├── conftest.py
│   ├── test_camera.py
│   ├── test_actuators.py
│   └── test_performance.py
└── .github/workflows/pi-hardware-tests.yml
```

### 6.3 Dockerfile Outline

```dockerfile
# Base image - Raspberry Pi OS Bookworm
FROM debian:bookworm-slim

# Install system dependencies
RUN apt-get update && apt-get install -y \
    python3 python3-pip python3-venv \
    python3-libcamera python3-picamera2 \
    python3-numpy python3-opencv \
    i2c-tools git \
    libatlas-base-dev libhdf5-dev \
    && rm -rf /var/lib/apt/lists/*

# Add Raspberry Pi repository for camera support
RUN echo "deb http://archive.raspberrypi.org/debian/ bookworm main" > /etc/apt/sources.list.d/raspi.list \
    && apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 82B129927FA3303E \
    && apt-get update

# Create virtual environment
RUN python3 -m venv /opt/donkey --system-site-packages
ENV PATH="/opt/donkey/bin:$PATH"

# Install Python dependencies
RUN pip install --upgrade pip && \
    pip install pytest pytest-benchmark pytest-timeout \
    adafruit-circuitpython-pca9685 \
    RPi.GPIO pigpio smbus2

# Install TensorFlow Lite
RUN pip install tflite-runtime

# Copy test infrastructure
COPY scripts/ /opt/scripts/
COPY tests/ /opt/tests/

# Working directory for donkeycar repo mount
WORKDIR /donkeycar

# Default command runs all tests
CMD ["/opt/scripts/run-tests.sh"]
```

### 6.4 Test Execution Flow

1. Pull latest Docker image (or build if changed)
2. Clone repository at commit SHA being tested
3. Run hardware detection script (fail fast if hardware missing)
4. Execute unit tests (`pytest -m 'not hardware'`)
5. Execute hardware integration tests (`pytest -m 'hardware'`)
6. Execute performance benchmarks
7. Compare metrics against baseline
8. Generate reports and upload artifacts

### 6.5 GitHub Actions Workflow

```yaml
name: Pi Hardware Tests

on:
  push:
    branches: [main, dev]
  pull_request:
    branches: [main]

jobs:
  hardware-tests:
    runs-on: [self-hosted, raspberry-pi]
    timeout-minutes: 30
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Pull CI Image
        run: docker pull ghcr.io/autorope/donkeycar-ci:latest
      
      - name: Hardware Check
        run: |
          docker run --privileged -v /dev:/dev \
            ghcr.io/autorope/donkeycar-ci:latest \
            python /opt/scripts/hardware-check.py
      
      - name: Run Tests
        run: |
          docker run --privileged --network=host \
            -v /dev:/dev \
            -v /run/udev:/run/udev:ro \
            -v ${{ github.workspace }}:/donkeycar \
            -v /tmp/results:/results \
            --tmpfs /dev/shm:exec \
            ghcr.io/autorope/donkeycar-ci:latest \
            /opt/scripts/run-tests.sh
      
      - name: Upload Results
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: /tmp/results/
      
      - name: Check Performance Regression
        run: |
          python scripts/check-regression.py \
            --current /tmp/results/performance.json \
            --baseline .baseline/performance.json \
            --threshold 0.10
```

### 6.6 Hardware Check Script

```python
#!/usr/bin/env python3
"""hardware-check.py - Verify required hardware is accessible"""

import sys
import os

def check_camera():
    """Check if camera is accessible via libcamera"""
    try:
        from picamera2 import Picamera2
        cam = Picamera2()
        cam.close()
        print("✓ Camera: OK")
        return True
    except Exception as e:
        print(f"✗ Camera: FAILED - {e}")
        return False

def check_i2c():
    """Check if I2C bus is accessible and PCA9685 is present"""
    try:
        import smbus2
        bus = smbus2.SMBus(1)
        # Try to read from PCA9685 at address 0x40
        bus.read_byte(0x40)
        bus.close()
        print("✓ I2C (PCA9685 at 0x40): OK")
        return True
    except FileNotFoundError:
        print("✗ I2C: FAILED - /dev/i2c-1 not found")
        return False
    except OSError as e:
        if e.errno == 121:  # Remote I/O error - no device
            print("⚠ I2C: WARNING - Bus OK but no PCA9685 detected")
            return True  # Bus works, device just not connected
        print(f"✗ I2C: FAILED - {e}")
        return False

def check_gpio():
    """Check if GPIO is accessible"""
    if os.path.exists('/dev/gpiomem'):
        print("✓ GPIO: OK")
        return True
    else:
        print("✗ GPIO: FAILED - /dev/gpiomem not found")
        return False

def check_dma_heap():
    """Check if DMA heap is accessible (required for camera buffers)"""
    dma_path = '/dev/dma_heap'
    if os.path.exists(dma_path) and os.listdir(dma_path):
        print("✓ DMA Heap: OK")
        return True
    else:
        print("✗ DMA Heap: FAILED - /dev/dma_heap not accessible")
        return False

def main():
    print("=" * 50)
    print("Donkeycar CI Hardware Check")
    print("=" * 50)
    
    results = [
        check_camera(),
        check_i2c(),
        check_gpio(),
        check_dma_heap(),
    ]
    
    print("=" * 50)
    if all(results):
        print("All hardware checks passed!")
        sys.exit(0)
    else:
        print("Some hardware checks failed!")
        sys.exit(1)

if __name__ == "__main__":
    main()
```

### 6.7 Performance Benchmark Script

```python
#!/usr/bin/env python3
"""benchmark.py - Performance benchmarks for Donkeycar on Pi"""

import json
import time
import statistics
from pathlib import Path

def benchmark_camera_fps(resolution=(640, 480), duration=5.0):
    """Measure camera FPS at given resolution"""
    from picamera2 import Picamera2
    
    cam = Picamera2()
    config = cam.create_preview_configuration(
        main={"size": resolution, "format": "RGB888"}
    )
    cam.configure(config)
    cam.start()
    
    frames = []
    start = time.perf_counter()
    while time.perf_counter() - start < duration:
        cam.capture_array()
        frames.append(time.perf_counter())
    
    cam.stop()
    cam.close()
    
    # Calculate FPS from frame timestamps
    if len(frames) > 1:
        intervals = [frames[i+1] - frames[i] for i in range(len(frames)-1)]
        fps = 1.0 / statistics.mean(intervals)
        fps_std = statistics.stdev([1.0/i for i in intervals]) if len(intervals) > 1 else 0
    else:
        fps, fps_std = 0, 0
    
    return {
        "resolution": f"{resolution[0]}x{resolution[1]}",
        "fps": round(fps, 2),
        "fps_std": round(fps_std, 2),
        "frames": len(frames),
        "duration": round(duration, 2)
    }

def benchmark_inference(model_path, num_iterations=100):
    """Measure model inference time"""
    import numpy as np
    import tflite_runtime.interpreter as tflite
    
    interpreter = tflite.Interpreter(model_path=model_path)
    interpreter.allocate_tensors()
    
    input_details = interpreter.get_input_details()
    output_details = interpreter.get_output_details()
    
    # Create dummy input matching model's expected shape
    input_shape = input_details[0]['shape']
    input_data = np.random.rand(*input_shape).astype(np.float32)
    
    # Warmup
    for _ in range(10):
        interpreter.set_tensor(input_details[0]['index'], input_data)
        interpreter.invoke()
    
    # Benchmark
    times = []
    for _ in range(num_iterations):
        start = time.perf_counter()
        interpreter.set_tensor(input_details[0]['index'], input_data)
        interpreter.invoke()
        times.append((time.perf_counter() - start) * 1000)  # ms
    
    return {
        "model": Path(model_path).name,
        "iterations": num_iterations,
        "mean_ms": round(statistics.mean(times), 2),
        "std_ms": round(statistics.stdev(times), 2),
        "min_ms": round(min(times), 2),
        "max_ms": round(max(times), 2),
        "p95_ms": round(sorted(times)[int(0.95 * len(times))], 2)
    }

def benchmark_memory():
    """Measure current memory usage"""
    import resource
    
    rusage = resource.getrusage(resource.RUSAGE_SELF)
    
    # Read from /proc for more details
    with open('/proc/self/status', 'r') as f:
        status = f.read()
    
    vm_rss = None
    for line in status.split('\n'):
        if line.startswith('VmRSS:'):
            vm_rss = int(line.split()[1])  # KB
            break
    
    return {
        "rss_mb": round(vm_rss / 1024, 2) if vm_rss else None,
        "max_rss_mb": round(rusage.ru_maxrss / 1024, 2)
    }

def run_all_benchmarks(output_path="/results/performance.json"):
    """Run all benchmarks and save results"""
    results = {
        "timestamp": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
        "benchmarks": {}
    }
    
    print("Running camera benchmarks...")
    results["benchmarks"]["camera_640x480"] = benchmark_camera_fps((640, 480))
    results["benchmarks"]["camera_320x240"] = benchmark_camera_fps((320, 240))
    
    # Only run inference benchmarks if models exist
    model_dir = Path("/donkeycar/models")
    if model_dir.exists():
        for model_file in model_dir.glob("*.tflite"):
            print(f"Benchmarking model: {model_file.name}")
            key = f"inference_{model_file.stem}"
            results["benchmarks"][key] = benchmark_inference(str(model_file))
    
    results["benchmarks"]["memory"] = benchmark_memory()
    
    # Save results
    output = Path(output_path)
    output.parent.mkdir(parents=True, exist_ok=True)
    with open(output, 'w') as f:
        json.dump(results, f, indent=2)
    
    print(f"\nResults saved to {output_path}")
    print(json.dumps(results, indent=2))
    
    return results

if __name__ == "__main__":
    run_all_benchmarks()
```

---

## 7. Non-Functional Requirements

### 7.1 Performance
- Docker image pull time: < 5 minutes on 100Mbps connection
- Container startup time: < 30 seconds
- Full test suite completion: < 15 minutes

### 7.2 Reliability
- Tests must be idempotent and produce consistent results
- Hardware detection must not hang; timeout after 30 seconds
- Graceful handling of missing hardware with clear skip messages

### 7.3 Maintainability
- Dockerfile should use multi-stage builds to minimize image size
- Pin all dependency versions for reproducibility
- Document all hardware requirements and setup steps

### 7.4 Security
- Runner should be isolated on dedicated hardware (not shared)
- No secrets stored in Docker image; use GitHub Secrets for credentials
- Container runs with `--privileged` only because hardware access requires it

---

## 8. Out of Scope

- Training models on Pi hardware (too slow; use cloud)
- Full autonomous driving tests (requires physical track)
- Simulator integration tests (covered by existing PC-based CI)
- Jetson Nano support (separate Docker image needed)
- Web UI testing (use headless browser tests separately)

---

## 9. Risks & Mitigations

| Risk | Severity | Mitigation |
|------|----------|------------|
| Hardware failure on CI runner | High | Have backup Pi; monitor health |
| Flaky tests due to hardware timing | Medium | Add retries; increase timeouts |
| libcamera/Docker incompatibility | High | Use host library mounts; test thoroughly |
| Image size too large | Low | Multi-stage builds; prune dependencies |
| Pi OS updates break container | Medium | Pin OS version; test updates in staging |

---

## 10. Milestones & Timeline

| Phase | Deliverable | Acceptance Criteria |
|-------|-------------|---------------------|
| 1 | Base Docker image builds | Image builds on Pi 4/5; Python works |
| 2 | Camera access working | picamera2 captures frames in container |
| 3 | I2C/GPIO access working | Can detect PCA9685; GPIO read/write works |
| 4 | Unit tests passing | All donkeycar unit tests pass in container |
| 5 | Performance benchmarks | FPS and latency measurements collected |
| 6 | CI pipeline integration | Tests run automatically on commit |
| 7 | Regression detection | Alerts on performance degradation |

---

## 11. Appendix

### 11.1 Reference Projects

- `autorope/donkeycar` - Main repository
- `sctse999/donkeycar-docker` - Community Docker (outdated but useful reference)
- `dtischler/balena-DonkeyCar-Physical` - Balena-based deployment
- `hyzhak/pi-camera-in-docker` - Camera access reference

### 11.2 Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| donkeycar | 5.x (from repo) | Core framework |
| picamera2 | latest | Camera interface |
| tflite-runtime | 2.14+ | Model inference |
| pytest | 7.x | Test framework |
| pytest-benchmark | latest | Performance testing |
| adafruit-circuitpython-pca9685 | latest | Servo controller |

### 11.3 Docker Run Flags Explained

| Flag | Purpose |
|------|---------|
| `--privileged` | Full access to host devices (required for GPIO/I2C) |
| `--network=host` | Use host network stack (for web interface testing) |
| `-v /dev:/dev` | Mount all device nodes including camera, I2C, DMA heap |
| `-v /run/udev:/run/udev:ro` | Device enumeration for libcamera |
| `-v /usr/lib:/usr/lib:ro` | Host libraries for libcamera compatibility |
| `--tmpfs /dev/shm:exec` | Shared memory for camera buffers |

---

*— End of Document —*
