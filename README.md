# Analysis of Homomorphic Encryption for Secure Cloud Computing

Working B.Tech Final Year Project prototype implementing and comparing **Paillier (PHE)**, **BFV (Exact FHE)**, and **CKKS (Approximate FHE)** under a unified privacy-preserving cloud computation workflow.

---

## 1. Exact Problem Statement

1. **Plaintext Exposure in Cloud Computation:** Conventional encryption (AES, RSA, TLS) protects data at rest and in transit, **but does not allow arithmetic computation directly on encrypted ciphertexts**. When sensitive healthcare, financial, or enterprise datasets are outsourced to a cloud provider for analytics, the cloud must decrypt the data into plaintext during processing—exposing confidential records to untrusted or semi-trusted cloud servers.
2. **HE Scheme Trade-off & Selection Gap:** Homomorphic Encryption (HE) enables computations directly on ciphertexts without decryption, but different schemes (**Paillier**, **BFV**, **CKKS**) exhibit drastically different key generation times, encryption/computation latency, ciphertext expansion (storage overhead), supported operations (addition vs. ciphertext-ciphertext multiplication), and precision (exact vs. approximate). Without a unified experimental system, practitioners cannot objectively evaluate which scheme fits a given cloud workload.

---

## 2. Exact Solution

This prototype implements an end-to-end **Zero-Plaintext Cloud Computation & Comparative Benchmarking System** with strict client-cloud cryptographic separation:

- **Client / Data Owner Side:**
  - Cleans and validates sensitive CSV datasets (`backend/dataset_module.py`).
  - Generates HE keys/contexts (`backend/key_manager.py`) and keeps **secret keys strictly on the client**.
  - Encrypts numeric columns locally before transmission (`backend/he_schemes/`).
- **Simulated Cloud Side (AWS S3 / Untrusted Server Simulation):**
  - Stores **only** serialized ciphertexts and public evaluation contexts (`backend/cloud_storage.py`)—zero plaintext and zero secret keys.
  - Executes `SUM`, `MEAN`, `LINEAR TRANSFORM`, and `SUM OF SQUARES` directly on encrypted ciphertexts (`backend/cloud_compute.py`).
- **Verification & Comparative Benchmarking:**
  - Client decrypts the cloud's encrypted result, compares against the plaintext ground truth, computes exact/relative error, records timing & storage overhead in SQLite (`backend/database.py`), and generates comparative tables and charts (`frontend/app.py`).

---

## 3. System Workflow (10 Stages)

```text
[1. CSV Upload] -> [2. Validation & Cleaning] -> [3. HE Scheme Selection (Paillier / BFV / CKKS)]
       |
       v
[4. Local KeyGen (Public Context + Local Secret Key)] -> [5. Local Encryption (Plaintext -> Ciphertext)]
       |
       v  (Only Ciphertext + Public Context sent to Cloud)
[6. Cloud S3 Storage Simulation] -> [7. Homomorphic Computation on Ciphertext (No Decryption)]
       |
       v  (Encrypted Result returned to Client)
[8. Local Decryption] -> [9. Plaintext Verification & Error Check] -> [10. Benchmarking & SQLite History]
```

---

## 4. Scheme Comparison Summary

| Parameter | Paillier | BFV (TenSEAL) | CKKS (TenSEAL) |
| :--- | :--- | :--- | :--- |
| **Category** | Partially Homomorphic (PHE) | Fully Homomorphic (FHE) | Fully Homomorphic (FHE) |
| **Data Domain** | Integers & fixed-exponent floats | Exact integers (quantized if float) | Real / floating-point vectors |
| **Addition** | Supported | Supported | Supported |
| **Ciphertext × Ciphertext Multiplication** | Not Supported | Supported (`sum_squares`) | Supported (`sum_squares`) |
| **Accuracy** | Exact (within exponent precision) | Exact integer arithmetic | Approximate (tiny controlled noise) |

---

## 5. How to Run the Prototype

### Option A: One-Click Launcher (FastAPI + Streamlit)
```powershell
.\run_prototype.ps1
```

### Option B: Manual Terminals
Terminal 1 (FastAPI Backend):
```powershell
.\.venv\Scripts\python.exe -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```
Terminal 2 (Streamlit Dashboard):
```powershell
.\.venv\Scripts\python.exe -m streamlit run frontend/app.py
```

### Run Automated Verification Tests (Pytest)
```powershell
.\.venv\Scripts\python.exe -m pytest -v
```
"# HOMO" 
