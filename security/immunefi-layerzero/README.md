# LayerZero $15M Bug Bounty

## Overview

LayerZero is an omnichain interoperability protocol enabling cross-chain messaging across 40+ blockchains. The bug bounty program on Immunefi is one of the largest in Web3, offering up to **$15,000,000** for critical smart contract vulnerabilities.

- **Platform:** Immunefi
- **Maximum Bounty:** $15,000,000
- **Payout Currency:** USDC, USDT, BUSD, or fiat wire transfer

## Payout Structure

### Smart Contracts - Group 1 (Ethereum, BNB Chain, Avalanche, Polygon, Arbitrum, Optimism, Fantom)

| Severity | Payout |
|----------|--------|
| Critical | $250,000 minimum or 10% of funds at risk, up to $15,000,000 |
| High | Up to $250,000 |
| Medium | Up to $25,000 |
| Low | Up to $10,000 |

### Smart Contracts - Group 2 (All Other Chains)

| Severity | Payout |
|----------|--------|
| Critical | $25,000 minimum or 10% of funds at risk, up to $1,500,000 |
| High | Up to $25,000 |
| Medium | Up to $2,500 |
| Low | Up to $1,000 |

### Special Rules

- OFT and ONFT related contract impacts are treated as **low severity** regardless of actual impact
- Vulnerabilities listed in LayerZero's GitHub audit repository are ineligible

## Scope

### In-Scope Assets (25 Smart Contracts)

Contracts deployed across multiple blockchains including:
- **Ethereum, Solana, TON, Aptos** and 40+ EVM chains
- **EndpointV2** - Core messaging endpoint
- **OFT (Omnichain Fungible Token)** contracts
- **OApp** - Omnichain application framework
- **ULN (Ultra Light Node)** implementations
- Various protocol infrastructure contracts

### Out of Scope

- Vulnerabilities in LayerZero's GitHub audit repository
- Third-party protocol vulnerabilities
- OFT/ONFT impacts (treated as low severity)
- Oracle manipulation attacks
- Theoretical attacks without PoC

## How to Get Started

1. Visit [https://immunefi.com/bug-bounty/layerzero/](https://immunefi.com/bug-bounty/layerzero/)
2. Create an Immunefi account or log in
3. Review all 25 in-scope contract addresses across chains
4. Study the LayerZero V2 architecture and EndpointV2 documentation
5. Set up local forks for testing
6. Submit findings through Immunefi with a code-based PoC

## What To Look For

- **Cross-chain message forgery:** Spoofing messages between chains
- **Endpoint vulnerabilities:** Bypassing message verification in EndpointV2
- **ULN exploits:** Manipulating the Ultra Light Node validation
- **Fund theft via bridge:** Unauthorized token transfers across chains
- **State inconsistency:** Mismatches between source and destination chain state
- **Replay attacks:** Reusing cross-chain messages
- **Access control bypasses:** Admin function exploitation
- **DVN (Decentralized Verifier Network) manipulation**

## Rules & Requirements

- **KYC Mandatory:** Full identity verification - name, invoices, proof of address, government ID, OFAC screening
- **Proof of Concept:** Code-based PoC required demonstrating end-effect impact
- **Testing:** Local forks only - no mainnet testing
- **Payout Currency:** USDC, USDT, BUSD, or fiat (team determines ratio)
- **Primacy of Impact:** Critical and high findings qualify - report bugs on untracked assets if impact qualifies
- **Prohibited:** Mainnet testing, social engineering, DoS attacks

## Resources

- **Immunefi Program Page:** [https://immunefi.com/bug-bounty/layerzero/](https://immunefi.com/bug-bounty/layerzero/)
- **LayerZero Documentation:** [https://docs.layerzero.network](https://docs.layerzero.network)
- **LayerZero GitHub:** [https://github.com/LayerZero-Labs](https://github.com/LayerZero-Labs)
- **Audit Repository:** Check LayerZero's GitHub for previous audit reports

## Tips

- This is the highest-paying single bug bounty in DeFi at $15M - worth significant time investment
- Focus on the EndpointV2 and ULN contracts - these are the core trust assumptions
- Cross-chain message verification is the most critical attack surface
- Group 1 chains (ETH, BNB, AVAX, etc.) pay 10x more than Group 2
- Study previous bridge exploits (Wormhole $320M, Ronin $625M) for inspiration
- The Primacy of Impact policy lets you earn rewards even on assets not explicitly listed
- Avoid OFT/ONFT contracts - findings there are automatically downgraded to low severity

## Status: ACTIVE - Checked March 22, 2026
