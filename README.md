# Rice Decryptor 🌾

**Rice Decryptor** is a lightweight, single-file HTML/JS web tool designed for in-browser asymmetric decryption and digital signature verification. Powered natively by the **Web Crypto API**, it performs all cryptographic operations client-side—ensuring zero dependencies, maximum speed, and complete privacy.

---

## ✨ Features

- 🔐 **Asymmetric Decryption**:
  - **RSA**: Supports `RSA-OAEP` and legacy `RSA-PKCS1-v1_5` with configurable hash functions (`SHA-256`, `SHA-384`, `SHA-512`, `SHA-1`).
  - **ECC**: Supports hybrid decryption (`ECDH` + `AES-GCM`) across NIST curves (`P-256`, `P-384`, `P-521`).
- ✍️ **Signature Verification**:
  - **ECDSA**: Signature verification with customizable curves and hashing algorithms.
  - **EdDSA**: Native `Ed25519` signature verification.
- 🎨 **Customizable UI**:
  - 4 Built-in themes: **Dark**, **Cyberpunk Neon**, **Clean Light**, and **Midnight Blue**.
  - Optional canvas-based **Snow Particle** animation toggle.
- 🛡️ **Client-Side & Secure**: No data ever leaves your browser.

---

## 🚀 Quick Start

1. Download or clone this repository:
   ```bash
   git clone [https://github.com/0tianxu/rice-decryptor.git](https://github.com/0tianxu/rice-decryptor.git)
