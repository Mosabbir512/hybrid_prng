# HybridPRNG – Custom Pseudo Random Number Generator

This project implements a new PRNG combining:

- 64-bit Xorshift
- 64-bit LFSR with taps (63, 61, 60, 0)
- 64-bit counter
- A mixing function using rotation and 64-bit multiply

### Why This PRNG?

- Good statistical quality (mix of three independent generators)
- Very fast (only shifts and XORs)
- Suitable for FPGA, embedded, and software implementations.

### Usage

```bash
python3 hybrid_prng.py
