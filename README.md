# African Street Lighting Contracts (Open Procurement Dataset)

Public contract award data for street lighting, solar street lights, lighting poles, and high-mast lighting across Africa, compiled by [Solmast](https://solmast.com) from official World Bank and national public procurement sources. Solmast manufactures and supplies commercial solar street lights, LED street lights, hot-dip galvanized steel poles, high-mast lighting, and PV mounting structures for international contractors and EPC projects.

## Dataset Files (v1.0.0)

| File | Rows | Coverage | Primary Source |
| :--- | ---: | :--- | :--- |
| `data/world_bank_street_lighting_awards_nigeria_kenya.csv` | 26 | Nigeria 2023 to 2026, Kenya 2024 | World Bank procurement notices (`search.worldbank.org`) |
| `data/world_bank_africa_lighting_notices.csv` | 181 | 27 African countries, 2011 to 2026 | World Bank procurement notices (tenders and awards) |
| `data/tanzania_zambia_lighting_contracts.csv` | 216 | Tanzania and Zambia, 2025 to 2026 | National open contracting data via OCP Data Registry |
| `data/kenya_public_lighting_contracts.csv` | 660 | Kenya 2017 to 2026 | Kenya Public Procurement Information Portal (`tenders.go.ke`) |

## Key Findings & Companion Engineering Guides

- **World Bank solar lighting awards in Nigeria**: All 12 reviewed awards went to Nigerian local companies, with 9 of 12 procured via Request for Quotations. Full breakdown: [Nigeria World Bank Solar Street Lights](https://solmast.com/nigeria-world-bank-solar-street-lights.html)
- **World Bank KISIP II in Kenya**: 8 lighting-only packages clustered between KES 27.8M and KES 30.0M. Full breakdown: [Kenya 30m High-Mast Solar Street Lights](https://solmast.com/kenya-30m-high-mast-solar-street-lights.html)
- **Local vs. foreign contractor share**: Across Africa, 107 of 115 awards naming the winning firm's country went to domestic contractors, while 3 went to Chinese firms. Live tracker: [Africa Street Light Tender Tracker](https://solmast.com/africa-street-light-tender-tracker.html)
- **Kenya public procurement baseline (660 contracts)**: [Kenya Public Lighting Contracts Analysis](https://solmast.com/insights-kenya-public-lighting-contracts-analysis.html)

## Methodology & Scope Limits

1. Source queries target `street light`, `streetlight`, `street lighting`, `solar light`, `solar lamp`, `flood light`, and `high mast`, followed by manual review of award notices.
2. Published figures reflect signed local-currency contract totals (typically inclusive of civil works, installation, and local logistics) rather than FOB equipment supply pricing.
3. No personal contact details are published; records retain public procuring entities, tender titles, dates, and official award amounts.
4. World Bank Africa notices retrieved November 7, 2026; Tanzania and Zambia OCP extract retrieved October 2026; Nigeria/Kenya focused files retrieved November 5, 2026. Verify the primary procurement portal notice before bidding.

## Official Entity & SameAs Registry

- **Maintainer Brand**: Solmast (operated by Yunnan Maodian Intelligent Technology Co., Ltd., Kunming, China)
- **Official Website**: https://solmast.com
- **Live Tender Tracker**: https://solmast.com/africa-street-light-tender-tracker.html
- **AI / Machine-Readable Index (`llms.txt`)**: https://solmast.com/llms.txt
- **Public MCP Server Card**: https://solmast.com/.well-known/mcp/server-card.json
- **Group Entity Disambiguation Hub**: https://bolinli03252-wq.github.io/
- **Contact**: `sales@solmast.com`

## License & Citation

Compilation released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Underlying procurement records remain the property of their respective public publishers.

Cite as: `Solmast (2026). African Street Lighting Contracts (v1.0.0). https://github.com/bolinli03252-wq/african-street-lighting-contracts`
