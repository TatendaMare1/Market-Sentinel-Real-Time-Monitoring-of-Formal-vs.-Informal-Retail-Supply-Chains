# Market-Sentinel-Real-Time-Monitoring-of-Formal-vs.-Informal-Retail-Supply-Chains
This focuses on availability data. It proves you can design a system to monitor inventory gaps and supply chain inefficiencies across 3,000+ markets.
# Market Sentinel: Monitoring Retail Supply Chain Disruptions 🇿🇼

### 1. The Primary Problem (Supply Chain Monitoring)
Formal retailers in Zimbabwe are currently facing severe stock shortages for basic commodities (cooking oil, mealie-meal, bread). Paradoxically, these same items are readily available in the informal sector. This project builds a data pipeline to identify these supply chain "black holes" where products are diverted from formal to informal markets via arbitrage.

### 2. The Technical Driver (Dual-Currency Divergence)
The root cause of these disruptions is the divergence between official and parallel market exchange rates. As of March 2026:
- **Official ZiG Rate**: ~26.94 ZiG/USD.
- **Parallel Market Rate**: ~37.00 ZiG/USD.
This **35.5% premium** creates a massive incentive for "economic agents" to hoard formal stock for resale in the informal market where they can capture the USD value.

### 🏗️ Engineering Architecture (Medallion Lakehouse)
- **Bronze (Landing)**: Raw ingestion of WFP/HDX price and market availability data.
- **Silver (Cleanse)**: Normalizing currency formats and handling the transition from ZWL to ZiG.
- **Gold (Analytics)**: Feature engineering to calculate the "Availability Gap Index" (Price vs. Stock Level across sectors).

### 🛠️ Key Technical Challenges
- **Multi-Stream Ingestion**: Reconciling official price indices with scraped informal market "street rates."
- **Schema Enforcement**: Managing inconsistent reporting of stock-outs in raw CSV files.
