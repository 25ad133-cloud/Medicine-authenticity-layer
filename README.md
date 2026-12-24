# Medicine Authenticity Layer (working title)

A tamper-proof verification layer for medicines, built for DeFy'27.
Team: TheThinkers  [add member names]

## The problem
Fake and copied medicines reach patients. India now puts QR codes on many medicines, but a printed code can be copied onto a fake pack, and today's records sit with a few owners who can edit them.

## The idea in one minute
A medicine pack travels like a courier parcel. At every stop, the holder **signs a receipt**:

- Manufacturer signs: **made**
- Distributor signs: **received**
- Pharmacy signs: **received** and later **sold** (only once)

All receipts go into one shared record that nobody can edit later. A patient scans the pack code and sees:

- **Green**: genuine, with the right custody history
- **Yellow**: already sold, so it may be a copy (or you just bought it)
- **Red**: unknown code, wrong custody, or recalled batch

## How it works
```mermaid
flowchart LR
  R["Regulator<br/>approved list"] -.-> M
  M["Manufacturer<br/>signs: made"] --> D["Distributor<br/>signs: received"] --> P["Pharmacy<br/>signs: received, sold"]
  M --> C[("Smart contract<br/>shared record")]
  D --> C
  P --> C
  U["Patient<br/>scans, read-only"] --> C
```

1. Each pack gets a long random code. Only its **hash** (a one-way fingerprint) is stored on-chain.
2. Each company creates its **own wallet**. We never create or see anyone's secret key.
3. The regulator checks a company's licence off-chain, then adds its wallet address to the approved list.
4. The smart contract enforces the rules (see `MedicineRegistry.sol`):
   1. Only the regulator can approve or remove companies.
   2. Only an approved manufacturer can register a batch.
   3. Only the current holder can send a batch, and only to an approved company, who must accept it.
   4. A pack can be marked sold once, only by the pharmacy that holds it.
   5. Anyone can read. Patients need no wallet and no login.

## What is on-chain and what is not
| On-chain | Off-chain (normal database) |
|---|---|
| Hash of each pack code, batch ID, hash of batch details | Drug name, images, documents |
| Who holds the batch, status (active or recalled), timestamps | Company details and licences |
| "Sold" flag per pack | Any personal data (none is collected from patients) |

## Plan (all free tools)
- **Stage 1:** Starter smart contract in Remix, tested with its free test accounts. Planned test network: Sepolia (free test coins), or a local Hardhat chain.
- **Stage 2:** Small backend (Python, FastAPI, SQLite, web3.py) and a simple scan page.
- **Stage 3:** Three screens for manufacturer, distributor/pharmacy and patient, plus a demo with sample data.

## Honest limits
- Blockchain cannot stop a fake being made at the factory. It keeps records honest after they are entered. We rely on a regulator-approved company list and a unique code per pack.
- Public chains show wallet addresses, so a real deployment may need a permissioned chain for company privacy.
- The contract in this repo is an **untested starter draft**.

## Status
Idea stage. Starter contract written, not yet tested or deployed.

## License
MIT
