# RSA Cryptography Small Project

A small Python demonstration of RSA key generation, character-by-character encryption/decryption, and a simple factorization attempt using Dixon's algorithm.

> This project is an educational cryptography exercise. It is not intended for production encryption or secure key management.

## Overview

The program asks for a text message, derives two starting prime candidates from the message length, generates RSA public/private key values, encrypts each character, and then attempts to recover factors of `n` with Dixon's algorithm.

The repository is intentionally small and consists of one executable script and one helper module.

## Features

- Generates or advances toward prime values with `processInput()`
- Implements primality testing
- Computes RSA values:
  - `n = p × q`
  - Euler's totient `φ(n) = (p − 1)(q − 1)`
  - Public exponent `e`
  - Private exponent `d`
- Encrypts message characters as integer ciphertext values
- Decrypts the ciphertext back into text
- Demonstrates a factorization attempt with `DixonsAlg(n)`
- Prints generated primes and recovered factors

## Technologies

- Python 3
- NumPy
- Standard Python libraries:
  - `math`
  - `random`

## Project Structure

```text
.
├── RSA.py             # Interactive encryption/decryption entry point
├── useful_staff.py    # Prime, key, modular-inverse, and factorization helpers
└── Readme.txt         # Original short project description
```

## How It Works

1. `RSA.py` prompts the user for a message.
2. It derives the first starting values from the message length:

```python
primeOne = len(msg) * len(msg) + 11
printTwo = len(msg) ** 3 + 17
```

3. `processInput()` advances each value until it is prime.
4. `genKeys()` calculates `n`, Euler's totient, public exponent `e`, and private exponent `d`.
5. `encryption()` converts each character to `ord(c)` and computes:

```text
c = m^e mod n
```

6. `DixonsAlg(n)` attempts to find factors for the generated modulus.
7. `decryption()` applies the private exponent and converts the resulting integers back to characters:

```text
m = c^d mod n
```

## Setup

Python 3 and NumPy are required.

```bash
python -m pip install numpy
```

No external RSA package is used.

## Usage

Run the program from the repository directory:

```bash
python RSA.py
```

Enter a message when prompted:

```text
Enter your message: hello
```

The program prints:

- The generated prime values `p` and `q`
- Encrypted character values
- Factors recovered by the factorization attempt
- The decrypted message

## Example

```text
Enter your message: Test
p: ...
q: ...
Encrypted message : ...
D_Prime 1st (i.e, p): ...
D_Prime 2nd (i.e, q): ...
decrypted message : Test
```

Exact values depend on the message length and random public-exponent selection.

## Implementation Notes

- Encryption processes each character separately.
- Ciphertext values are separated by spaces.
- The public exponent is selected randomly from a computed range and then checked for coprimality with Euler's totient.
- The modular inverse implementation uses the extended Euclidean algorithm.
- Dixon's algorithm implementation uses a fixed factor base: `2, 3, 5, 7`.
- The original README describes the project as choosing primes from message-derived keyboard-input length and breaking the generated public key with Dixon's algorithm.

## Limitations

- Message-derived prime selection is not cryptographically secure random-key generation.
- The implementation has no padding scheme, authentication, or secure key serialization.
- Security parameters are likely too small for real cryptographic use.
- The factorization implementation is a small demonstration and may not find factors for every modulus or base
- The fixed four-value factor base limits the factorization approach.
- Results and factor recovery should not be interpreted as a secure RSA implementation or attack tool.
- There are no automated tests or benchmarked security measurements.

## Future Improvements

- Replace custom small-key generation with a standard cryptography library
- Add secure prime/key generation
- Add RSA padding and block-based message encryption
- Improve factorization robustness and input validation
- Add unit tests for prime, GCD, modular-inverse, encryption, and decryption behavior
- Add command-line arguments and clearer output formatting
- Document test results and key-size limitations

## Security Warning

This repository is for learning and experimentation only. Do not use it to protect passwords, sensitive information, or production systems.

## Author

**Sheikh Zeeshan**

- GitHub: https://github.com/sheikhzeeshan10
