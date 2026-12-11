# AI Threat Model: City of Jacksonville

An outside-in threat assessment of how the City of Jacksonville (COJ) uses artificial intelligence. It is written the way an intelligence product is: key judgments first, then the analysis.

**Author:** Andy (Andrea) Herbin · AIGP
**As of:** December 11, 2026
**Status:** Draft v1. Feedback welcome through Issues.

## Bottom line up front

COJ is putting AI into payments, claims, permitting and policing faster than its public AI rules are forming. Near-term risk is concentrated where AI touches money and sensitive records.

1. **Payment and claims workflows face the most likely threat** (likely; moderate confidence). Automated invoice intake and AI-summarized claims can let a forged invoice, a changed bank detail or a doctored medical record pass with less human attention.
2. **The citywide Copilot rollout is the broadest exposure** (likely; moderate confidence). AI search surfaces whatever an employee's account can reach.
3. **The AI permit review is more likely to be gamed than broken** (roughly even chance; low confidence). The vendor's 93% accuracy figure has not been independently verified.
4. **The Sheriff's Office carries the highest civil-liberties stakes** and needs a separate assessment.
5. **Residents are owed transparency.** The city has already promised an AI transparency dashboard. This assessment sets out what it should contain, and what should stay protected for security reasons.

A short section also covers AI-enabled threats to regional water and power. It stays at the sector level and names no specific facility or system.

## What's in this repo

| File | What it is |
| --- | --- |
| `threat-model.pdf` | The full assessment |
| `executive-summary.md` | One-page version for decision-makers |
| `risk-register.csv` | 11 risk scenarios with inherent risk, response, residual risk, owners and key risk indicators |
| `framework-mappings.csv` | Scenario mappings to OWASP Top 10 for LLM Applications 2026, MITRE ATLAS, NIST AI RMF and MITRE ATT&CK for ICS |
| `diagrams/invoice-intake-dfd.svg` | Data-flow diagram for invoice intake, showing its trust boundaries |
| `methodology.md` | Rating scales, analytic framework and the intelligence terms used |
| `open-questions.md` | Priority intelligence requirements: what the city needs to answer |
| `sources.md` | Every source, with access dates |

## How it was built

- **Sources:** news reporting, city statements and vendor announcements only.
- **Frameworks:** NIST AI RMF 1.0, CRISC risk concepts, the AIGP body of knowledge, OWASP Top 10 for LLM Applications 2026, and MITRE ATLAS and ATT&CK for ICS.
- **Analytic approach:** intelligence-community estimative language (ICD 203), most likely and most dangerous courses of action, priority intelligence requirements, and indicators and warnings.
- **Readings:** draws on the BlueDot Impact Frontier AI Governance curriculum. See `methodology.md`.

## Important limits

- **Public information only.** No City of Jacksonville or JEA system was accessed, tested, scanned or probed.
- **Threats are described by type**, not as specific weaknesses in specific systems.
- **Independent work.** It is not affiliated with, endorsed by, or written for the City of Jacksonville, JEA, the Jacksonville Sheriff's Office or any vendor named here.
- **Ratings are the author's analytic judgments.** They should be revisited once the city publishes its AI policy or an AI inventory.

## License

Written content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.

## Contact

[LinkedIn](https://www.linkedin.com/in/andyherbin/). Corrections, especially from people who know these systems, are welcome.
