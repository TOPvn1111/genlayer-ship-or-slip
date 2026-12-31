# ShipOrSlip

ShipOrSlip is a standalone GenLayer Intelligent Contract for public, on-chain commitments. A creator records a promise, success criteria, a public HTTPS evidence URL and a deadline. When judged, validators fetch the evidence in consensus, independently assess delivery against the criteria, and the contract stores a KEPT / PARTIAL / MISSED verdict with a delivery score, cited evidence and reasoning.

## Why GenLayer

Whether a promise was kept is a judgement call over unstructured web evidence, exactly what Intelligent Contracts and validator consensus are for. The evidence fetch and assessment run inside judge_commitment, so no trusted off-chain judge is needed.

## Contract

- Source: ship_or_slip.py
- Deployed (GenLayer Studio, chain 61999, Full Consensus): 0xF622C265760d6B4C947518f457f40018cF31ebf0
- Explorer: https://explorer-studio.genlayer.com/address/0xF622C265760d6B4C947518f457f40018cF31ebf0

## Methods

- create_commitment(title, promise, success_criteria, evidence_url, deadline) - write: store a new commitment
- judge_commitment(commitment_id) - write: fetch evidence and record a consensus verdict
- get_commitment(commitment_id) - view: read a commitment
- get_verdict(commitment_id) - view: verdict, score, cited evidence and reasoning
- get_commitment_count() - view: number of commitments

## Safety / input bounds

- Evidence must be a public https URL: localhost, .local names, credentialed URLs, whitespace and private/loopback/link-local IPv4 literals are rejected before any fetch.
- Title, promise, criteria, URL and fetched page size are length-bounded.
- No secrets, keys or private data are stored in this repository or the contract.

## Demo (verified on GenLayer Studio)

Sample commitment #1, evidence https://docs.genlayer.com/developers/intelligent-contracts/introduction, deadline 2026-12-31.

- Deploy FINALIZED: https://explorer-studio.genlayer.com/tx/0xe6ae7bc38987ea299e6108a37c36da3592a7e1893f1e7466dcdf64ee0d0941ea
- create_commitment FINALIZED: https://explorer-studio.genlayer.com/tx/0x9c2701124f7b4eb2bd42279fc0192cca3a462ff140684b9885d2b23a811e1931
- judge_commitment(1) FINALIZED: https://explorer-studio.genlayer.com/tx/0x056c06d23651a8bdeb66b92dc1aa61d27ca95e0580968061e342cbba7ca2a444

Result: get_commitment_count() = 1, get_verdict(1) = KEPT, delivery_score = 100, with cited evidence from the GenLayer Intelligent Contracts introduction page.

## Test / reproduce

1. Open https://studio.genlayer.com (GenLayer Studio, chain 61999).
2. Import ship_or_slip.py and deploy with Full Consensus (no constructor parameters).
3. Call create_commitment with a title, promise, success criteria, a public HTTPS evidence URL and a YYYY-MM-DD deadline.
4. Call judge_commitment(1), wait for finalization, then read get_verdict(1).
