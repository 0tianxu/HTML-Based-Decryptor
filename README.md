# Rice Decryptor

Lightweight, single-file HTML/JS tool for client-side asymmetric decryption and signature verification. Powered natively by the **Web Crypto API**—zero dependencies, completely offline, and private.

---

## ✨ Features

- 🔐 **Decryption**: RSA (`RSA-OAEP`, `PKCS1-v1_5`) & ECC Hybrid (`ECDH` + `AES-GCM`).
- ✍️ **Verification**: `ECDSA` & `EdDSA` (`Ed25519`).
- 🎨 **Customizable UI Themes**: The UI Themes are customizable (no shit)
- 🛡️ **100% Client-Side**: No data leaves your browser. (duh it's a local html file)

---

## 📖 How to Use

1. Clone or download `index.html` and open it in any browser.
2. **To Decrypt**:
   - Set Mode to **Decrypt Payload** and select your scheme (`RSA` or `ECC`).
   - Paste your **Private Key** (PKCS#8 PEM) and Base64 **Ciphertext** (plus Public Key & IV if using ECC).
   - Click **Decrypt Message**.
3. **To Verify**:
   - Set Mode to **Verify Digital Signature** and select `ECDSA` or `EdDSA`.
   - Paste the **Public Key** (SPKI PEM), Base64 **Signature**, and original message.
   - Click **Verify Signature**.

---

## 📄 Format Requirements

- **Private Key**: PKCS#8 PEM (`-----BEGIN PRIVATE KEY-----`)
- **Public Key**: SPKI PEM (`-----BEGIN PUBLIC KEY-----`)
- **Ciphertext / Signature**: Base64
- **ECC IV**: 12-byte Base64 string

---

## 👤 Author

Made by **[@0tianxu](https://github.com/0tianxu)** | MIT License
</======3
