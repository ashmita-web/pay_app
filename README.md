AI-Powered Offline Payments (Team Name: Issavibles)
1. Problem Statement
India still faces frequent internet connectivity issues, especially in Tier-2/Tier-3 cities, rural areas, underground locations (metros, parking lots), and during peak network congestion.
Digital payments today are highly dependent on real-time internet connectivity, leading to failed transactions, poor user experience, and loss of merchant trust.
In India specifically, network issues are a major contributor: 66% of consumers report one or more digital payment disruptions per month due to poor mobile network quality, suggesting connectivity‑related payment problems are common[1]
At scale, even a small percentage of failed transactions translates to millions of lost transactions daily, impacting Paytm’s transaction volume, merchant retention, and leadership in mobile payments.
Emerging digital payment solutions already utilize offline techniques such as SMS, IVR, or GSM to perform transactions without internet connectivity[2]. These methods allow devices to record transaction details locally and later send them to banks or clearing systems once connectivity is restored, indicating real industry demand for offline‑capable payment methods.[3]


2. Solution
We propose an AI-powered offline payment system that allows users to make small-value payments without active internet, which are securely synchronized and settled once connectivity is restored.


How it Works (Tech Perspective)
Offline Limit & Token Issuance (Server → Device)
The backend computes a user-specific offline spending limit using an ML-based risk/credit model (transaction history, KYC tier, device trust, fraud signals). From this limit, the app derives cryptographically signed, short-lived offline payment tokens, securely cached on the device with expiry and replay-protection metadata.
Offline Payment via Bluetooth (Device ↔ Merchant)
 In offline mode, the user device transfers a signed payment token to the merchant device over Bluetooth. The merchant app performs local verification of the token signature, amount bounds, and freshness, accepts the payment, and locally credits the merchant balance without backend connectivity.


Post-Connectivity Reconciliation & Settlement
 When the user regains connectivity, a background sync submits consumed tokens to the backend via idempotent APIs. An asynchronous, event-driven reconciliation pipeline validates token usage, deducts the amount from the user’s offline limit, runs fraud checks, and finalizes ledger settlement for both user and merchant.

3. Implementation Plan
The core principle is to decouple payment capture from payment settlement, allowing transactions to be safely recorded offline and finalized later when connectivity is restored
Offline Spending Limit & Token Provisioning (AI-Driven)
 A lightweight, explainable ML model computes a per-user/device offline spending limit using transaction history, KYC tier, device trust, and fraud signals. The backend issues short-lived, cryptographically signed offline payment tokens derived from this limit. Limits and tokens are dynamically adjusted or revoked on suspicious behavior.
Secure Offline Payment Execution (Bluetooth-Based)
 Signed offline payment tokens are securely cached on the user device with strict expiry and usage constraints. In offline mode, tokens are transmitted to the merchant device over Bluetooth. 
Local Transaction Recording & Queueing
 Offline payments are recorded on user and merchant devices in an encrypted, write-ahead transaction queue (e.g., SQLite/Realm). Each record is device-signed and replay-protected. Transactions are shown as “Completed (Offline)” pending backend settlement.
Sync & Reconciliation Engine
Upon connectivity restoration, a background service submits consumed tokens via idempotent APIs. An asynchronous reconciliation pipeline validates signatures, deduplicates transactions, and verifies token usage. Final settlement deducts the user’s offline limit and credits the merchant ledger.
Risk Monitoring, Controls & Merchant Visibility
The system enforces rate limits, token caps, and offline usage thresholds to limit exposure. Offline access can be revoked dynamically based on fraud signals. All payments remain auditable via unique payment IDs with clear merchant status visibility.
4. Research
[1]:2 in 3 Indians face disrupted transactions due to poor mobile network
[2]:Emerging solutions and use cases in offline digital payments
[3]:The emerging potential of offline payments in India
[4]:58% mobile internet users had their digital transactions disrupted
[5]:89% Mobile subscribers report facing call connection & drop issues
[6]:Payoff: Secure Offline Payment System using Bluetooth and Block-Chain | International Journal of Recent Advances in Engineering and Technology
[7]:Offline Digital Payments: Boosting Financial Inclusion in India
