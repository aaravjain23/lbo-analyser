# Institutional LBO Returns Analyser Pro (v3.1)

An institutional-grade financial modeling application designed for Private Equity screening, transaction analysis, and complex returns attribution.

## 🚀 [Live Interactive Tool](https://aaravjain23.github.io/lbo-analyser/)

## 🛠 Model Architecture & Key Features
- **Proprietary IRR Solver:** Implemented a custom **Newton-Raphson algorithm** for precise internal rate of return calculations on annual discrete cash flows.
- **Multi-Tranche Debt Waterfall:** Supports TLA (mandatory amortizing), TLB (bullet/cash-sweep), and Mezzanine layers with automated cash-sweep priority logic.
- **Liquidity Management:** Integrated **Revolving Credit Facility (Revolver)** that automatically draws to cover FCFE shortfalls and pays down with excess cash.
- **Structural Frictions:** Models the impact of Financing Fees, M&A Advisory Fees, and non-cash tax shields from **Asset Step-ups (PPA)**.
- **Value Creation Attribution:** Decomposes returns into EBITDA growth, Multiple expansion, Debt paydown, and Tax shield components.

## 📊 Technical Methodology
The model operates on a **Cash-Free, Debt-Free (CFDF)** basis. It incorporates **Circular Interest** calculations on average-of-period debt balances to approximate real-world bank model precision.

### Performance & Covenants
The engine monitors **Net Debt / EBITDA** and **Interest Coverage Ratio (ICR)** thresholds in real-time, flagging potential covenant breaches in downside scenarios to define the deal's margin of safety.
