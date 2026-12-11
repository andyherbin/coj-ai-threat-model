# Methodology

## Scope

The assessment covers AI used by the City of Jacksonville's consolidated government. The Jacksonville Sheriff's Office is inventoried but analyzed only briefly; the Sheriff is elected separately and runs his own governance. Critical infrastructure is covered as a separate, sector-level section.

## Process (the CRISC risk cycle)

1. **Risk identification.** Inventory publicly reported AI uses, choose three priority uses, and build risk scenarios. Each scenario combines an asset, a threat source, a vulnerability and a consequence.
2. **Risk assessment.** Rate likelihood and impact before any new control. That combination is the **inherent risk**.
3. **Risk response.** Choose a response for each scenario: accept, mitigate, transfer or avoid.
4. **Residual risk.** Set a target for the risk that remains after the response, and compare it with the proposed risk appetite.
5. **Monitoring.** Track key risk indicators (KRIs), and indicators and warnings tied to priority intelligence requirements.

## Rating scales

**Likelihood (next 12 months)** uses the intelligence community's estimative terms (ICD 203):

| Term | Approximate probability |
| --- | --- |
| Very unlikely | 5–20% |
| Unlikely | 20–45% |
| Roughly even chance | 45–55% |
| Likely | 55–80% |
| Very likely | 80–95% |

**Impact:**

- **Low:** contained operational cost, no harm to residents.
- **Moderate:** financial loss or service harm to some residents; recoverable.
- **High:** large or unrecoverable loss, harm to residents' rights or privacy, legal exposure, or loss of public trust.

**Confidence** reflects how much of a judgment rests on public evidence and how much on inference: low, moderate or high.

## Intelligence terms used

- **Key judgments:** the analyst's bottom-line assessments, stated with likelihood and confidence.
- **MLCOA / MDCOA:** the most likely and the most dangerous course of action for each priority use.
- **Priority intelligence requirements (PIRs):** the questions decision-makers must answer to manage the risk.
- **Indicators and warnings (I&W):** observable signs that a scenario is becoming more or less likely. Each is tied to a PIR.

## Analytic framework

| Concept | Source | Applied as |
| --- | --- | --- |
| Malicious use, malfunction, systemic risk | International AI Safety Report 2026 (BlueDot Frontier AI Governance, Unit 2) | Category tag on every scenario |
| AI as normal technology | Narayanan & Kapoor (Unit 3) | Focus on adoption and process controls, not model capability |
| Evaluating developer claims | BlueDot Unit 1, Independent Evaluations | Vendor accuracy claims treated as unverified until tested |
| If-then commitments | METR, Common Elements of Frontier AI Safety Policies (Unit 2) | Risk tiers with triggers |
| Radical optionality | Winter & Bullock (Unit 3) | Keep the ability to act later: audit rights, data portability, exit terms |
| Voluntary incident reporting | Arnold & Llerena, Lawfare (Unit 2) | Internal AI incident channel |
| The AI triad | Buchanan (BlueDot AI Governance, Unit 3) | Data as the city's main lever as a buyer |
| Deployer duties, lifecycle, impact assessment, human oversight, third-party risk | AIGP body of knowledge (IAPP) | Control design and transparency measures |
| Risk scenarios, inherent and residual risk, risk response, KRIs | CRISC (ISACA) | Risk register |
| AI-specific security threats | OWASP Top 10 for LLM Applications 2026; MITRE ATLAS; MITRE ATT&CK for ICS | Framework mappings |

## Limits

Public reporting does not show vendor contracts, data flows or internal controls. All ratings are analytic judgments and should be revisited as the city publishes more.
