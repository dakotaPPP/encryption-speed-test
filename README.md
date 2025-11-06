# Encryption Performance Benchmark

This project provides comprehensive performance benchmarks comparing different encryption schemes, focusing on symmetric AEAD algorithms and end-to-end encryption with key exchange protocols.

## Overview

The benchmark compares:
- **Symmetric AEAD Algorithms**: AES-GCM (with hardware acceleration support) vs ChaCha20-Poly1305
- **End-to-End Encryption**: RSA or X25519 key exchange + Ed25519 signatures + AEAD content protection

## Key Findings

Based on typical benchmark results:

### Symmetric AEAD Performance
- **AES-GCM-128** generally outperforms AES-GCM-256 and ChaCha20-Poly1305, especially on systems with hardware acceleration (AES-NI)
- **Throughput scales with message size** - larger messages achieve better throughput per core
- **AES-GCM benefits significantly from hardware acceleration** when available

![Symmetric AEAD Throughput Comparison](results/symmetric_throughput_comparison.png)

![Throughput Heatmap](results/throughput_heatmap.png)

### Key Generation Performance
- **X25519 and Ed25519** are orders of magnitude faster than RSA:
  - X25519: ~0.025 ms (typical)
  - Ed25519: ~0.025 ms (typical)
  - RSA-2048: ~32 ms (typical)
  - RSA-4096: ~340 ms (typical)
- **RSA key generation is CPU-intensive** and scales poorly with key size

![Key Generation Comparison](results/key_generation_comparison.png)

### Handshake Latency
- **X25519-based handshakes are dramatically faster** than RSA:
  - X25519 + AES-128-GCM: ~0.25 ms (typical for 1MB)
  - RSA-2048 + AES-128-GCM: ~36 ms (typical for 1MB)
  - RSA-4096 + AES-128-GCM: ~330 ms (typical for 1MB)
- **X25519 is ~1000x faster than RSA-4096** for key exchange
- **Message size has minimal impact on handshake time** (most time is spent in key exchange, not encryption)

![Handshake Latency Comparison](results/handshake_latency_comparison.png)

![Handshake Latency - 1MB Focused View](results/handshake_latency_1mb_focused.png)

The focused view clearly demonstrates the massive performance advantage of X25519 over RSA-based key exchange methods.

## Algorithms Tested

### Symmetric AEAD
- **AES-GCM-128**: Advanced Encryption Standard in Galois/Counter Mode with 128-bit keys
- **AES-GCM-256**: AES-GCM with 256-bit keys
- **ChaCha20-Poly1305**: ChaCha20 stream cipher with Poly1305 authentication (256-bit keys)

### Key Exchange & Signatures
- **RSA-2048**: RSA key exchange with 2048-bit keys
- **RSA-4096**: RSA key exchange with 4096-bit keys
- **X25519**: Elliptic curve Diffie-Hellman key exchange (Curve25519)
- **Ed25519**: Edwards-curve Digital Signature Algorithm

### End-to-End Combinations
- RSA-2048 + AES-128-GCM
- RSA-4096 + AES-128-GCM
- RSA-2048 + ChaCha20-Poly1305
- RSA-4096 + ChaCha20-Poly1305
- X25519 + Ed25519 + AES-128-GCM
- X25519 + Ed25519 + ChaCha20-Poly1305

## Metrics Collected

### 1. Symmetric AEAD Throughput
- **Message Sizes**: 10KB, 1MB, 100MB
- **Measures**:
  - Encryption throughput (MB/s)
  - Decryption throughput (MB/s)
  - Total throughput (MB/s)
  - **Throughput per core (MB/s)** - Key metric for per-core performance
- **Iterations**: 100 runs per configuration

### 2. Key Generation Performance
- **Measures**:
  - Mean, median, min, max, and standard deviation of key generation time
  - Time in milliseconds
- **Iterations**: 50 runs per algorithm

### 3. Handshake Latency
- **Message Sizes**: 10KB, 1MB, 10MB
- **Measures**:
  - **Handshake time**: Complete key exchange + signature + AEAD setup (first round trip)
  - **End-to-end time**: Handshake + first data message encryption/decryption
- **Iterations**: 20 runs per configuration

## Results Files

All results are saved in the `results/` directory:

### CSV Files
- **`symmetric_throughput.csv`**: Detailed throughput results for all symmetric AEAD algorithms
  - Columns: algorithm, key_size, message_size, encrypt_throughput_mbps, decrypt_throughput_mbps, total_throughput_mbps, encrypt_time_us, decrypt_time_us, throughput_per_core_mbps

- **`key_generation.csv`**: Key generation timing results
  - Columns: algorithm, key_size, mean_time_ms, median_time_ms, std_time_ms, min_time_ms, max_time_ms

- **`handshake_latency.csv`**: End-to-end handshake latency results
  - Columns: key_exchange, aead_algorithm, message_size, handshake_time_ms, end_to_end_time_ms

### Visualization Files
All visualization files are displayed in the "Key Findings" section above. The files include:
- **`symmetric_throughput_comparison.png`**: Bar chart and line plot comparing throughput across message sizes
- **`throughput_heatmap.png`**: Heatmap showing throughput per core across algorithms and message sizes
- **`key_generation_comparison.png`**: Horizontal bar chart showing key generation times
- **`handshake_latency_comparison.png`**: Comparison of handshake latencies across different key exchange methods
- **`handshake_latency_1mb_focused.png`**: Focused view of handshake latency for 1MB messages (highlights X25519 performance)

## Interpreting Results

### Throughput per Core
- **Higher is better**: More data processed per second per CPU core
- **Typical ranges**:
  - AES-GCM-128: 200-400 MB/s per core (with hardware acceleration)
  - AES-GCM-256: 200-350 MB/s per core
  - ChaCha20-Poly1305: 100-150 MB/s per core

### Key Generation Time
- **Lower is better**: Faster key generation means less latency for new connections
- **Critical for**:
  - High-frequency connection establishment
  - Mobile/battery-constrained devices
  - Ephemeral key generation

### Handshake Latency
- **Lower is better**: Faster handshakes mean lower connection establishment delay
- **Impact on**:
  - First byte latency (Time to First Byte - TTFB)
  - User experience in web applications
  - Mobile network performance

## Hardware Considerations

The benchmark automatically detects hardware acceleration support:
- **AES-NI (AES New Instructions)**: Hardware acceleration for AES operations
- When available, AES-GCM performance improves significantly
- The notebook reports hardware acceleration status at startup

## Usage

1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the notebook**:
   ```bash
   jupyter notebook encryption_benchmark.ipynb
   ```

3. **Execute all cells** to generate benchmarks and results

4. **Review results** in the `results/` directory and within the notebook

## Configuration

Key parameters can be adjusted in the notebook:
- `SYMMETRIC_MESSAGE_SIZES`: Message sizes for symmetric AEAD benchmarks (default: 10KB, 1MB, 100MB)
- `MESSAGE_SIZES`: Message sizes for handshake benchmarks (default: 10KB, 1MB, 10MB)
- `ITERATIONS`: Number of iterations for throughput benchmarks (default: 100)
- `KEYGEN_ITERATIONS`: Number of iterations for key generation benchmarks (default: 50)

## Recommendations

### For High Throughput
- Use **AES-GCM-128** when hardware acceleration is available
- Consider **AES-GCM-256** for stronger security with minimal performance penalty
- Use **ChaCha20-Poly1305** on systems without AES hardware acceleration

### For Low Latency Handshakes
- **Always prefer X25519** over RSA for key exchange
- X25519 provides 100-1000x faster key exchange
- Use **Ed25519** for signatures (much faster than RSA signatures)

### For Resource-Constrained Devices
- X25519/Ed25519 are ideal for mobile and IoT devices
- ChaCha20-Poly1305 provides good performance without hardware acceleration requirements

## Notes

- All benchmarks run on a single core for consistency
- Results are averaged across multiple iterations to reduce variance
- Actual performance may vary based on:
  - CPU architecture and generation
  - Available hardware acceleration
  - System load
  - Memory bandwidth
  - Operating system optimizations

## License

This benchmark suite is provided for research and performance analysis purposes.

