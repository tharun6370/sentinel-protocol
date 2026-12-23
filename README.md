# Sentinel Protocol

An AI-assisted DeFi defense dashboard prototype for surfacing suspicious wallet, contract, and transaction signals.

## Live demo
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/tharun6370/sentinel-protocol)

Connect GitHub and use `demo` as the publish directory (no build command). Netlify provides the live URL after deployment.

## Demo features
- Address inspector with deterministic illustrative risk scoring.
- Sample threat signal feed and risk methodology panel.
- Optional Gemini-powered plain-language explanation.
- Responsive dark dashboard layout.

## Run locally
```bash
cd demo
python -m http.server 8000
# open http://localhost:8000
```

## BYOK / privacy
Each visitor supplies their own Gemini API key for optional explanation. The browser calls Google's API directly; the demo does not store the key. Never use production keys on shared devices. Do not submit sensitive wallet or customer data.

## Important limitations
Risk scores and sample signals are simulated. The prototype does not connect to a blockchain, inspect live contracts, or verify transactions. It is not a security audit. Production use requires reliable chain data, threat intelligence, calibrated detection logic, and independent smart-contract review.

## Repository structure
- `ai-agent/`: agent-related source
- `contracts/`: Solidity-related source
- `demo/`: standalone static prototype
