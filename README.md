# OpenTrust Copilot

*Final project for the Building AI course*

## Summary
OpenTrust Copilot is een open-source AI-agent die teams helpt om aan (toekomstige) AI- en privacyregels te voldoen. Het systeem verzamelt automatisch evidence uit CI/CD, maakt risico-scores, stelt policies en model cards voor en levert audit-exports — zonder ontwikkelsnelheid te verliezen.

## Background
Veel organisaties willen AI inzetten maar worstelen met compliance. Dat leidt tot vertragingen, kosten en risico’s. OpenTrust Copilot maakt compliance proactief, meetbaar en developer-vriendelijk.

### Problemen die we aanpakken
- Onduidelijkheid welke eisen (AI Act/AVG/NIST/ISO) per use-case gelden  
- Handmatig en foutgevoelig verzamelen van audit-evidence  
- Policies en DPIA’s verouderen sneller dan de codebase  
- Weinig samenwerking tussen legal, security, data science en product  
- Release-vertraging door compliance-frictie  

**Motivatie:** verantwoord innoveren moet standaard en schaalbaar zijn, niet een last-minute checklist.

## How is it used?
1. **Installatie:** voeg de GitHub Action of CLI toe aan je repo.  
2. **Projectscan:** code/configs/eval-rapporten → initieel risico-profiel.  
3. **Guided setup:** kies use-case en dataflows; genereer policies, DPIA-skeletten, model cards en checklists.  
4. **Continuous evidence:** bij elke commit/evaluatie worden metrics, datasets, prompts en testen append-only gelogd (`hash-chain`).  
5. **Dashboards & alerts:** rol-gebaseerde views voor devs, DPO/legal en management.  
6. **Exports & integraties:** 1-klik export (PDF/JSON) en webhooks naar JIRA/ServiceNow/Slack.

## Users
- Developers & ML-engineers (CI/CD-integratie)  
- DPO/Legal/Security (audit-trail, gap-analyse)  
- Product/Management (risico-heatmap, release go/no-go)

## Example image
Plaats een afbeelding in `docs/architecture.png` en verwijs ernaar:

![Architecture](docs/architecture.png)

## Code example
```python
from datetime import datetime
from pathlib import Path
import hashlib, json

def classify_risk(use_case: str, data_types: list, human_in_loop: bool) -> str:
    score = 0
    if any(t in {"biometrisch", "gezondheid", "locatie", "financieel"} for t in data_types):
        score += 2
    if "besluit" in use_case.lower():
        score += 2
    if not human_in_loop:
        score += 1
    return ["Laag", "Middel", "Hoog"][min(score, 2)]

def append_evidence(event: str, payload: dict, store="evidence"):
    Path(store).mkdir(exist_ok=True)
    content = json.dumps(payload, ensure_ascii=False, indent=2)
    h = hashlib.sha256(content.encode()).hexdigest()
    with open(Path(store) / f"{datetime.utcnow().isoformat()}_{event}_{h[:8]}.json", "w") as f:
        f.write(content)

risk = classify_risk("AI-ondersteunde besluitvorming", ["klantdata", "gezondheid"], human_in_loop=True)
append_evidence("risk_assessment", {"risk": risk, "dataset": "v1.3", "model": "llm-qa-2025-08"})
print("Risiconiveau:", risk)
```

## Data sources and AI methods
**Bronnen (mix van eigen en publieke data):**
- Officiële richtlijnen: AI Act (samenvattingen), AVG/EDPB, NIST AI RMF, ISO/IEC 42001  
- Project-artefacten uit CI/CD: testuitslagen, eval-metrics, datasheet-metadata, prompt/dataset-versies  
- Interne policies en procesdocumentatie (templates + versiebeheer)

Voorbeeld link: [Twitter API](https://developer.twitter.com/en/docs)

| Bron/Artefact          | Gebruik                                        |
| ---------------------- | ---------------------------------------------- |
| Repo & CI logs         | Static/dynamic analysis, PII-detectie, linting |
| Evaluatie-rapporten    | Bias/performantie-trends, acceptatiecriteria   |
| Richtlijnen (NIST/ISO) | RAG-checklists en gap-analyse                  |
| Policies & DPIA’s      | LLM-assisted generaties en diffs               |

**AI/Tech (indicatief):** RAG-agent (vectorstore), guardrailed LLM-generatie, heuristische/ML-PII-scans, append-only evidence-ledger, SDK/CLI + GitHub Action, integraties (JIRA/Slack).

## Challenges
Wat lost het *niet* op / beperkingen:

- **Geen juridisch advies** — menselijke review blijft vereist  
- **Sectorspecifieke nuance** — normen verschillen per context/land  
- **LLM-fouten/halucinaties** — mitigeren via guardrails en reviewflows  
- **Privacy & security** — strikte RBAC, encryptie, data-minimalisatie, on-prem opties  
- **Adoptie** — teamdiscipline nodig voor evidence-logging en checklist-afhandeling  

> **Ethiek:** transparantie, uitlegbaarheid, fairness-tests, menselijke controle, veilige opslag van gevoelige evidence.

## What next?
### Roadmap (MVP → groei)
- [ ] CLI + GitHub Action  
- [ ] RAG-agent voor normenkaders  
- [ ] Evidence-ledger + dashboards  
- [ ] Exports & integraties  
- [ ] Sector-packs (health/fintech/overheid)  
- [ ] Multilingual & policy-as-code  

### Benodigde skills/assistance
Python/TypeScript, DevOps/CI, security/KMS, juristen/ethici voor kadercuratie, UX voor rol-gebaseerde flows, early adopters & investeerders voor pilots.

## Acknowledgments
- Inspiratie: NIST AI RMF, ISO/IEC 42001, Model Cards & Data Sheets for Datasets  
- Gebruik geen code/afbeeldingen/data van anderen zonder toestemming — vermeld maker + licentie  
- Voorbeeld: *Sleeping Cat on Her Back* by Umberto Salvagnin / [CC BY 2.0](https://creativecommons.org/licenses/by/2.0)
