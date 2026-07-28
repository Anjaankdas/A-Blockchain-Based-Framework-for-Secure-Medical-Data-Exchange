# Blockchain-Based Secure Medical Record Exchange with AI-Generated Reports

Medical reports are produced by an **AI diagnosis model** (running locally with its own local database), attached to the patient's blockchain identity by the hospital, **encrypted in the browser**, stored **off-chain on IPFS**, and anchored **on-chain on Sepolia**. The **patient owns each record** and is the only party who can grant or revoke a doctor's access. Every action is written to an on-chain audit log.

## Architecture

```
┌──────────────────┐   ngrok    ┌───────────────────┐          ┌──────────────────┐
│  AI model + local│ ─────────▶ │  Backend server    │ ───────▶ │  Pinata / IPFS   │
│  database (:5001)│  (public   │  (Express, :3000)  │  pin     │  encrypted JSON  │
└──────────────────┘   tunnel)  │  · serves the UI   │          └──────────────────┘
                                │  · proxies AI API  │
                                │  · pins envelopes  │
                                └─────────┬─────────┘
                                          │ JSON report
                                          ▼
                                ┌───────────────────┐  tx: CID + keccak256 hash
                                │  Frontend (browser)│ ───────────────────────────▶ Sepolia
                                │  · AES-GCM encrypt │      MedicalDataExchange
                                │  · MetaMask signer │      PatientOwned.sol
                                └───────────────────┘
```

Only the **IPFS reference, the hash of the encrypted file, roles, consent flags, and audit logs** live on-chain. The plaintext record never leaves the browser unencrypted.

## Folder structure

```
contracts/       MedicalDataExchangePatientOwned.sol (deploy with Remix, unchanged)
server/          Express backend: static UI hosting, Pinata upload, AI-model proxy
mock-ai-model/   Stand-in AI model API + local JSON database (db.json)
public/          Frontend dApp (single file, ethers.js v6 + MetaMask)
```

## Prerequisites

Node.js 18+, MetaMask with three Sepolia accounts (hospital / patient / doctor) funded with test ETH, a Pinata account (JWT + dedicated gateway), and [ngrok](https://ngrok.com) installed.

## Setup and run

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create the environment file and fill in your Pinata credentials:
   ```bash
   cp .env.example .env
   ```
3. Start the AI model API (terminal 1). Use the included mock, or your real model — see the API contract below:
   ```bash
   npm run start:ai        # runs on http://localhost:5001
   ```
4. Expose it publicly with ngrok (terminal 2):
   ```bash
   ngrok http 5001
   ```
   Copy the `https://xxxx.ngrok-free.app` URL into `.env` as `AI_MODEL_BASE_URL`, **or** paste it later into the UI under *Overview → Settings*.
5. Start the main server (terminal 3):
   ```bash
   npm start               # runs on http://localhost:3000
   ```
6. Deploy `contracts/MedicalDataExchangePatientOwned.sol` from Remix (Injected Provider → MetaMask on Sepolia, hospital account, constructor arg e.g. `"HOSP-001"`). Copy the deployed address.
7. Open `http://localhost:3000`, connect MetaMask, and paste the contract address in *Overview → Settings*. All status pills should turn green.

## Demo flow

1. **Hospital account** → *Hospital console*: register the patient wallet (`PAT-001`) and the doctor wallet (`DOC-001`).
2. Click **Load all reports** (or fetch by patient ID). The reports come from the AI model's local database through the ngrok tunnel.
3. Click **Use** on a report, add the **patient wallet address** and the **patient passphrase**, then **Encrypt & publish on-chain**. The custody stepper shows: report → encrypted → pinned to IPFS → on-chain.
4. **Patient account** → *Patient consent*: load your records, then **Grant access** to the doctor's wallet.
5. **Doctor account** → *Doctor viewer*: open the record with the patient's passphrase. The decrypted AI report is displayed, and the access itself is logged on-chain.
6. *Verify & audit*: re-hash the IPFS file against the on-chain hash, and browse the audit log.

Revoking access (patient) immediately makes the doctor's next open/verify attempt fail on-chain.

## AI model API contract

Any service that implements these three endpoints can replace the mock — point ngrok at it and nothing else changes:

```
GET /api/health                 → { "ok": true, "modelVersion": "...", "reportCount": n }
GET /api/records                → { "records": [ <report>, ... ] }   (newest first)
GET /api/records/:patientId     → <report>                           (latest for that patient)
```

A report is any JSON object; these fields are rendered specially by the UI when present:

```json
{
  "reportId": "AI-REP-0001",
  "patientId": "PAT-001",
  "patientName": "Demo Patient One",
  "age": 30,
  "gender": "Male",
  "modelVersion": "medai-demo-1.0",
  "generatedAt": "2026-07-08T09:15:00.000Z",
  "symptoms": ["Fever", "Dry cough", "Fatigue"],
  "prediction": { "diagnosis": "Seasonal influenza", "confidence": 0.93 },
  "prescription": "Paracetamol 500 mg, 3 times daily for 5 days.",
  "remarks": "Rest advised."
}
```

Your real model can also keep the mock as its "local database" and simply `POST /api/records` with each new result:

```bash
curl -X POST http://localhost:5001/api/records \
  -H "Content-Type: application/json" \
  -d '{"patientId":"PAT-004","prediction":{"diagnosis":"Migraine","confidence":0.87},"symptoms":["Headache"]}'
```

Equivalent minimal Flask version, if the model is in Python:

```python
from flask import Flask, jsonify
import json

app = Flask(__name__)

def db():
    with open("db.json") as f:
        return json.load(f)["records"]

@app.get("/api/health")
def health():
    return jsonify(ok=True, modelVersion="medai-py-1.0", reportCount=len(db()))

@app.get("/api/records")
def records():
    return jsonify(records=sorted(db(), key=lambda r: r["generatedAt"], reverse=True))

@app.get("/api/records/<patient_id>")
def record(patient_id):
    matches = [r for r in db() if r["patientId"].lower() == patient_id.lower()]
    if not matches:
        return jsonify(error=f"No AI report found for patient {patient_id}"), 404
    return jsonify(sorted(matches, key=lambda r: r["generatedAt"], reverse=True)[0])

app.run(port=5001)
```

The backend proxies all AI requests server-side and adds the `ngrok-skip-browser-warning` header, so ngrok's free-tier interstitial page and browser CORS restrictions never reach the frontend.

## What changed from version 1

Manual data-entry forms were removed: records now arrive as JSON from the AI model API and the hospital only attaches the record ID, patient ID, patient wallet address, and passphrase. The backend gained AI-proxy endpoints and had its static-file path fixed (`server/public` → `public`). A mock AI model service with a local JSON database was added for ngrok exposure. The frontend was rebuilt as a professional role-based console with automatic role detection, a publish pipeline tracker, structured report rendering, an audit-log viewer, and registration built into the UI (previously Remix-only). The smart contract and the encryption envelope format are **unchanged**, so previously created records remain compatible.

## Security notes and known limitations (relevant for the thesis)

Confidentiality rests on the patient passphrase: the encrypted envelope is pinned to *public* IPFS and its CID appears on-chain, so the smart contract's consent mechanism gates the on-chain lookup and audit trail, not decryption itself. A doctor who has already learned the passphrase can still decrypt after revocation; per-recipient key wrapping (hybrid encryption to each doctor's public key) is the natural future-work extension. The passphrase is entered on the hospital's screen in this demo, so the trust boundary is hospital + patient. The upload and proxy endpoints are unauthenticated and intended for local demos only. `setUserStatus` lets any active hospital deactivate any account, including patients — acceptable for a single-hospital demo, worth constraining in production.

## Troubleshooting

*AI endpoint shows "did not return JSON"* — the ngrok URL is wrong or points at the wrong port; it must target the AI API (5001), not the main server. *"Only hospital" revert* — the connected MetaMask account is not a registered, active hospital; check the role badge in the sidebar. *"Only patient can grant"* — switch MetaMask to the wallet that owns the record. *Decryption failed* — wrong passphrase (AES-GCM authenticates, so a wrong key fails loudly rather than producing garbage). *Nothing at localhost:3000* — start with `npm start` from the project root.
