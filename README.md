# 🔒 Secure Multi-Party Computation Framework for Privacy-Preserving Edge Networks using Raspberry Pi

## 🧭 Introduction

This project focuses on developing a **Secure Multi-Party Computation (SMPC)** framework over a **Raspberry Pi edge network**, allowing multiple devices to collaboratively perform computations—such as data aggregation or simple model training—without revealing their private inputs.  

Inspired by *SecureML* (Mohassel & Zhang, 2017) and *Practical Secure Aggregation* (Bonawitz et al., 2017), the project integrates **additive secret sharing** and **Beaver triple multiplication** into a **network-optimized protocol** built using **Python and gRPC**.  

The framework will be deployed on real Raspberry Pis to study the interplay between **cryptographic security**, **network performance**, and **resource constraints**, bridging the gap between theoretical cryptographic protocols and practical distributed systems design.

---

## 🎯 Objectives

The project aims to:

1. **Implement a modular SMPC protocol** supporting secure addition and multiplication under modular arithmetic.  
2. **Develop an efficient communication layer** featuring batching, compression, and topology-aware scheduling to optimize message exchange between nodes.  
3. **Evaluate system performance** — including latency, throughput, and energy consumption — under varying network conditions using tools such as **Wireshark** and **`tc qdisc`**.  
4. **Derive analytical models** quantifying the trade-offs between communication cost, computational overhead, and privacy guarantees in distributed edge environments.  

The final deliverable will be a **deployable, privacy-preserving computation framework** optimized for **edge and IoT networks**, with emphasis on how network topology and congestion affect cryptographic protocol performance.

---

## ⚙️ Tech Stack

| Layer | Technology |
|-------|-------------|
| **Language** | Python 3.10+ |
| **Networking** | gRPC (HTTP/2), custom UDP implementation |
| **Containerization** | Docker & Docker Compose |
| **Network Simulation** | `tc` (traffic control), Wireshark |
| **Cryptography** | `cryptography`, `gmpy2` |
| **Data Analysis** | Pandas, Matplotlib |

---

## 🧩 Protocol Overview


