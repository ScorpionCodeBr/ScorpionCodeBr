# ScorpionCodeBr — Open Infrastructure for Verifiable Finance, Resilient Media & Public Debate

> *Infraestrutura aberta para finanças verificáveis, publicação resiliente sem censura centralizada e engenharia de interesse público.*

[![Portal Unificado](https://img.shields.io/badge/Portal%20Unificado-scorpioncodebr.github.io-2563eb?style=flat-square)](https://scorpioncodebr.github.io/)
[![Portfolio Health Dashboard](https://github.com/ScorpionCodeBr/ai-auto-improve-hub/actions/workflows/portfolio-dashboard.yml/badge.svg)](https://github.com/ScorpionCodeBr/ai-auto-improve-hub#painel-de-sa%C3%BAde-do-portf%C3%B3lio)
[![Hub CI](https://github.com/ScorpionCodeBr/ai-auto-improve-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/ScorpionCodeBr/ai-auto-improve-hub)
[![BankProof Lean 4 Check](https://github.com/ScorpionCodeBr/bank-proof/actions/workflows/lean-formal-check.yml/badge.svg)](https://github.com/ScorpionCodeBr/bank-proof/issues/1)

> **Portal Web Unificado (PT-BR / EN):** **[https://scorpioncodebr.github.io/](https://scorpioncodebr.github.io/)** — busca, filtros por trilha, 28 sites ao vivo, 6 Releases com assinatura SLSA/Sigstore e 31 teoremas Lean 4.

Building deterministic, auditable, open-source protocols and tools across **four focused tracks** — prioritizing verifiable math over blind trust, offline-first resilience, and transparent limits.

---

## 1. Products for Real People · *Produtos para Usuários Finais*
Local-first, zero-account, zero-tracking software designed to preserve knowledge, audio, and independent publishing without central servers or global takedown switches:

| Project | What it is | Stack | Release & Status |
|---|---|---|---|
| **[LIV (`cypherlibrary`)](https://github.com/ScorpionCodeBr/cypherlibrary)** | Local-first digital library & reader with opt-in peer sync, cryptographic integrity, and local anti-spam / content-safety controls. | Python · HTML/CSS | [`v0.42.18`](https://github.com/ScorpionCodeBr/cypherlibrary/releases/tag/v0.42.18) · CI passing |
| **[VOX (`cypheraudio`)](https://github.com/ScorpionCodeBr/cypheraudio)** | Offline-first audiobook player & volunteer peer network with low-end hardware budgets and local safety filtering. | Python · JS/HTML | [`v1.6.64`](https://github.com/ScorpionCodeBr/cypheraudio/releases/tag/v1.6.64) · CI passing |
| **[CypherStack](https://github.com/ScorpionCodeBr/cypherstack)** | Decentralized publishing platform (Python + TypeScript) with signed posts, local moderation, and anti-spam admission quotas. | Python · TypeScript | [`v0.2.1`](https://github.com/ScorpionCodeBr/cypherstack/releases/tag/v0.2.1) · CI passing |

---

## 2. Verifiable Finance & Cryptographic Protocols · *Finanças Verificáveis & Protocolos*
Auditable solvency, deterministic UTXO/BFT consensus, and Bitcoin-anchored financial mechanisms:

| Project | Focus | Highlights |
|---|---|---|
| **[BankProof](https://github.com/ScorpionCodeBr/bank-proof)** | Continuous public Proof of Liabilities & banking solvency. | **Lean 4 Challenge ([Issue #1](https://github.com/ScorpionCodeBr/bank-proof/issues/1), closed as completed):** Prove the 9 Merkle sum-tree theorems in Lean 4 with zero `sorry`. |
| **[OnionCoin](https://github.com/ScorpionCodeBr/OnionCoin)** | Deterministic UTXO cryptocurrency (`UTXO_ONION_STREAM` + `Chrono-Bond BFT`). | Rust workspace + zero-dependency Python oracle; 0 onion hashes on cooperative settle. |
| **[Satoshi Dollar](https://github.com/ScorpionCodeBr/satoshi-dollar)** | BTC-backed synthetic dollar design with DLC vaults & threshold oracles. | Python simulation + Rust Taproot/MuSig2 vault math (`satd-vault`). |
| **[Satoshi Mirror](https://github.com/ScorpionCodeBr/satoshi-mirror)** | Synthetic asset & derivatives emulation anchored to Bitcoin L1 vaults. | Closed v1.0 engineering ruler (20/20 slices). |
| **[Satoshi Forex DEX](https://github.com/ScorpionCodeBr/satoshi-forex-dex)** | Bilateral Tier-1 USD/EUR/BRL FX protocol with FROST/DLC architecture. | Closed v1.0 ruler (37/37 slices), Rust + Python regtest/property suites. |
| **[BTCDOWN Inverse Token](https://github.com/ScorpionCodeBr/btcdown-inverse-token)** | Quantitative study & Foundry/Python simulation of inverse BTC exposure. | Foundry + real-history simulation & daily forward measurements. |
| **[BTC-2140](https://github.com/ScorpionCodeBr/BTC-2140)** | Long-term Bitcoin security-budget & fee-market simulator in Rust. | Rust simulation crate + bilingual research paper. |

---

## 3. Public Policy Monographs & Interactive Sites · *Debate Público & Simuladores Ao Vivo*
Published live on GitHub Pages for open economic, monetary, and infrastructure debate:

- **[Digitalização Soberana de Moedas Estrangeiras e Câmara Virtual de Câmbio (`sovereign-fx-clearing`)](https://scorpioncodebr.github.io/sovereign-fx-clearing/)** ([repo](https://github.com/ScorpionCodeBr/sovereign-fx-clearing)) — Trilingual working paper (**PT-BR / EN / ES**) + interactive IMF BPM6 T-account, PvP clearing, and TWAP bank-capitalization simulator proposing state-anchored 1:1 foreign-currency mirroring and 24/7 atomic PvP Forex rails.
- **[The Computerized Economy & The Multilateral Obligation Clearinghouse](https://scorpioncodebr.github.io/multilateral-clearing-economy/)** ([repo](https://github.com/ScorpionCodeBr/multilateral-clearing-economy)) — Trilingual monograph (**EN / PT-BR / ES**) + live browser & Python integer-cent graph-clearing simulator connecting tokenized solvency, smart-contract retail consignment, and proportional multilateral clearing of trade bills, checks, promissory notes, and *precatórios*.
- **[O Quantum da Impressão Monetária](https://scorpioncodebr.github.io/quantum-monetario/)** ([repo](https://github.com/ScorpionCodeBr/quantum-monetario)) — Trilingual editorial essay backed by 15 primary sources (Bank of England, ECB, Fed, BCB, IMF, CRS, Kroll) on fiat supply opacity, wartime counterfeiting, outsourced currency printing, and continuous cryptographic auditability.
- **[Propostas Drex / Pix](https://github.com/ScorpionCodeBr/propostas-drex-pix)** — Trilingual public-debate proposals originally submitted to Brazil's programmable financial infrastructure (Drex) pilot.
- **[Farol](https://github.com/ScorpionCodeBr/farol)** — Technical & public-policy proposal and simulation suite for resilient terrestrial georeferencing in Brazil.

---

## 4. Resilience, Forensics & Engineering Tools · *Resiliência, Perícia & Pesquisa*

- **[ResilientMesh Protocol](https://github.com/ScorpionCodeBr/resilientmesh-protocol)** — Delay-tolerant offline mesh messaging & payment-intent spec with cross-language conformance vectors (Python / JS / Rust / Kotlin).
- **[Forensic Email](https://github.com/ScorpionCodeBr/forensic-email)** — Offline cryptographic email & header forensic verification toolkit.
- **[Pix Mesh](https://github.com/ScorpionCodeBr/pix-mesh)** — Specification and validation tooling for resilient offline/mesh Pix payment workflows.
- **[CronoHash](https://github.com/ScorpionCodeBr/cronohash)** & **[Crono-Campo](https://github.com/ScorpionCodeBr/crono-campo)** — Windowed cryptographic timestamping & temporal proof verification.
- **[CypherVerify](https://github.com/ScorpionCodeBr/cypherverify)** & **[Satoshi Bench](https://github.com/ScorpionCodeBr/satoshi-bench)** — Cross-implementation signature/verification & benchmarking utilities.
- **[BitChem NIV](https://github.com/ScorpionCodeBr/bitchem-niv)** & **[Crypto Trading Robot Simulator](https://github.com/ScorpionCodeBr/crypto-trading-robot-simulator)** — Forward-measured empirical & paper-trading quantitative simulators.

---

## 5. Brazil Public-Service Projects · *Projetos de Interesse Público — Brasil*
Open, trilingual (PT-BR / EN / ES) projects attacking documented Brazilian public-service problems, each with honest limits:

- **[VIGIA-AI](https://github.com/ScorpionCodeBr/vigia-ai)** — Open architecture for continuous AI-assisted public-budget auditing, with deterministic compliance detectors.
- **[Lastro Aberto (`brl-stablecoin-scorecard`)](https://github.com/ScorpionCodeBr/brl-stablecoin-scorecard)** — Read-only scorecard reconciling BRL stablecoin on-chain supply against published reserve attestations, with a disclosure-lag detector.
- **[Comprovantes Verificáveis](https://github.com/ScorpionCodeBr/comprovantes-verificaveis)** — Verifiable receipts: a proposed standard and working demo so a receipt can actually prove itself to third parties.
- **[Prova Pronta](https://github.com/ScorpionCodeBr/prova-pronta)** — Evidence packet generator for non-technicians: drop a file or e-mail, get a self-verifying packet with a plain-language certificate.
- **[Dores do Brasil](https://github.com/ScorpionCodeBr/dores-do-brasil)** — Umbrella index of nine documented problems of Brazil and the nine open projects below:
  - **[Confirma & Repassa](https://github.com/ScorpionCodeBr/confirma-e-repassa)** — SUS appointment confirmation that passes the slot of whoever cannot come to the next person in the queue.
  - **[Benefício Sem Erro](https://github.com/ScorpionCodeBr/beneficio-sem-erro)** — Offline INSS benefit document check, letter explainer, and 30-day deadline warnings.
  - **[Pausa Antes do Pix](https://github.com/ScorpionCodeBr/pausa-antes-do-pix)** — Anti-scam training for Pix payments, and what to do in the first minutes if a scam already happened.
  - **[CadÚnico no Prazo](https://github.com/ScorpionCodeBr/cadunico-no-prazo)** — Cadastro Único update deadlines in plain language, offline, with no sign-up.
  - **[Alerta Claro](https://github.com/ScorpionCodeBr/alerta-claro)** — Alert linter and template builder for Civil Defence: completeness score and plain-language fixes before an alert goes out.
  - **[MEI em Dia](https://github.com/ScorpionCodeBr/mei-em-dia)** — Offline obligations calendar, revenue-ceiling warnings, and mailbox rehearsal for individual micro-entrepreneurs (MEI).
  - **[Ônibus na Hora](https://github.com/ScorpionCodeBr/onibus-na-hora)** — Municipal GTFS kit: from the spreadsheet city hall already has to the timetable every passenger app understands.
  - **[Fila da Creche](https://github.com/ScorpionCodeBr/fila-da-creche)** — Open, transparent creche waitlist template checkable by protocol number, with no child's name exposed.
  - **[Preço Líquido Rural](https://github.com/ScorpionCodeBr/preco-liquido-rural)** — Offline net-price comparator and CAR pendency explainer for family farmers.

---

## Continuous Quality & Maintenance · *Automação Padronizada*
The hub's portfolio dashboard monitors all 41 public repositories, and 21 of them run the daily improvement loop of **[`ai-auto-improve-hub`](https://github.com/ScorpionCodeBr/ai-auto-improve-hub)** — a centralized, staggered-schedule GitHub Actions architecture with strict test baselines, global pause control (`control.json`), and small gated pull requests (auto-merged on green CI in most repositories; the trading-robot simulator is pinned and human-reviewed — full caller inventory in the hub's `docs/CALLERS.md`).

---

### How to Contribute · *Como Contribuir*
- **Formal verification:** Review or extend the Lean 4 Merkle sum-tree proofs in [`bank-proof`](https://github.com/ScorpionCodeBr/bank-proof) — the original challenge, [`bank-proof#1`](https://github.com/ScorpionCodeBr/bank-proof/issues/1), is closed as completed.
- **Real-world testing:** Test the Windows installers for [LIV](https://github.com/ScorpionCodeBr/cypherlibrary/issues/3) or [VOX](https://github.com/ScorpionCodeBr/cypheraudio/issues/4), or review plain-language docs.
- **Public debate:** Share feedback, critiques, or adversarial reviews on any specification or monograph via GitHub Issues.
