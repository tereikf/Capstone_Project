# PQ-Auth: Post-Quantum JWT & E2EE Messenger

A prototype implementation of a post-quantum secure authentication framework and E2EE messenger. This project replaces classical digital signatures (RSA/ECDSA) with **CRYSTALS-Dilithium (ML-DSA)** to ensure identity and authenticity remain secure in the era of quantum computing.

---

## 🚀 Project Overview

Most modern web authentication relies on signatures that Shor’s algorithm can efficiently break. This project demonstrates a practical transition to Post-Quantum Cryptography (PQC) by implementing:

* **Passwordless Dilithium Login:** A challenge-response mechanism using ML-DSA.
* **PQ-JWT Tokens:** Stateless JSON Web Tokens signed with Dilithium instead of classical curves.
* **Authentic E2EE Messaging:** Ensuring message integrity and sender identity through end-to-end Dilithium signing.

While Dilithium provides the "Quantum-Hard" identity layer, we utilize **AES-256-GCM** for message content encryption, creating a robust, hybrid-security messenger environment.

---

## 🛠 Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend** | **Go (Golang)** | High-concurrency handling for WebSockets and API requests. |
| **Cryptography** | **Cloudflare CIRCL** | Optimized ML-DSA (Dilithium) implementation. |
| **Frontend** | **React Native** | Cross-platform mobile support with native module hooks. |
| **Client Crypto** | **C/Rust + WASM** | Fast Dilithium signing/verification in-browser or on-device. |
| **API/Proxy** | **Nginx** | Configured for high-capacity header buffers. |

---

## 🔄 The Dilithium Workflow

### Phase A: Identity Registration
1.  **Key Gen:** The client generates a Dilithium keypair $(pk_{user}, sk_{user})$ locally.
2.  **Registration:** The public key $pk_{user}$ is sent to the server.
3.  **Proof of Possession:** The server issues a challenge; the client signs it with $sk_{user}$ to verify ownership before the key is stored.

### Phase B: Passwordless PQ-JWT Login
1.  **Challenge:** The server sends a unique, time-sensitive **Nonce**.
2.  **Response:** The client signs the Nonce with $sk_{user}$.
3.  **Issuance:** Upon verification, the server issues a **PQ-JWT** signed with the server's Dilithium private key ($sk_{server}$).

### Phase C: Authentic Messaging
1.  **Authorization:** All WebSocket/API calls include the PQ-JWT.
2.  **E2EE Signing:** Alice signs her message body with $sk_{user}$ before sending.
3.  **Verification:** Bob receives the message and verifies the signature using Alice’s $pk_{user}$, ensuring the server didn't spoof the content.

---

## ⚠️ Key Implementation Challenges

### The "Large Header" Problem
Traditional ECDSA signatures are roughly 64 bytes. A **Dilithium3 (ML-DSA-65)** signature is approximately **3,300 bytes**. 

> **Note:** This significantly increases the size of HTTP/WebSocket headers. To prevent `431 Request Header Fields Too Large` errors, the server must be configured with increased buffer limits:
> ```nginx
> large_client_header_buffers 4 16k;
> ```

### Secure Key Storage
Because $sk_{user}$ is the sole credential for passwordless login, it must never leave the device.
* **Mobile:** Utilizes Hardware-backed KeyStore (Android) or Keychain (iOS).
* **Web:** Uses encrypted IndexedDB or the Web Crypto API.

---

## 📈 Roadmap

- [ ] **Core Crypto Utility:** Build standalone microservice for `Sign(data, sk)` and `Verify(data, sig, pk)`.
- [ ] **PQ-JWT Wrapper:** Custom implementation to embed Dilithium signatures into the JWT structure.
- [ ] **Socket Auth:** Implement WebSocket upgrade logic gated by PQ-JWT validation.
- [ ] **Performance Benchmarking:** Comparative analysis of Dilithium vs. Ed25519 latency and throughput.
