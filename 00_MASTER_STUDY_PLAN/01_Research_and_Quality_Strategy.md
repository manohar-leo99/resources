# Research Strategy, Fact-Checking & Multi-Agent Coordination Plan

**Project:** ICAR T-3 / T-4 Preliminary Exam — General Knowledge Library  
**Effective Date:** 2026-12-08  

---

## 1. Authoritative Source Hierarchy

Every module will be researched using primary, authoritative sources in the following priority order:
1. **Tier 1 (Primary Official Sources):**
   - NCERT Textbooks (Class VI–XII for History, Geography, Polity, Economy, Science)
   - Government of India portals (`india.gov.in`, `knowindia.india.gov.in`)
   - Press Information Bureau (`pib.gov.in`) for schemes, appointments, national events
   - Reserve Bank of India (`rbi.org.in`) & Ministry of Finance (`indiabudget.gov.in`)
   - ISRO (`isro.gov.in`), DRDO (`drdo.gov.in`), ICAR (`icar.org.in`), CSIR (`csir.res.in`)
   - Election Commission of India (`eci.gov.in`) & Legislative Department (`legislative.gov.in`)
   - UNESCO (`whc.unesco.org`) & Ministry of Culture (`indiaculture.gov.in`)
2. **Tier 2 (Reputed Educational & Institutional References):**
   - Authentic previous-year ICAR / ASRB question papers (strictly verified before labelling as PYQ)
   - India Year Book (Publications Division), Economic Survey, NITI Aayog reports
3. **Rule on AI-Generated Questions & Disputed Facts:**
   - AI-created practice MCQs will be explicitly labelled **`[Practice Question]`** and never disguised as PYQs.
   - Any fact with uncertainty, changing figures (e.g., latest RBI repo rate, current officeholders, UNESCO site counts), or historical debate will carry an explicit **Verification Date** and **Disputed/Dynamic Note**.

---

## 2. Two-Source Verification Protocol

For every factual claim, statistic, date, constitutional article, or current-affairs item:
1. **Primary Lookup:** Retrieve fact from Tier 1 source.
2. **Independent Cross-Check:** Confirm against a second independent authoritative source.
3. **Metadata Logging:** Record the exact **Source URL** and **Publication / Update Date** in Section 15 of each document.
4. **Outdatedness Check:** Flag and replace pre-2025/2026 figures (e.g., old GDP base/estimates, superseded schemes, retired officials, newly added Classical Languages or UNESCO sites).

---

## 3. Topic-to-Primary-Source Mapping & Deduplication Rules

| Module | Primary Tier 1 Sources | Deduplication Boundary |
|---|---|---|
| **A. Indian History** | NCERT Class VI–VIII (*Our Pasts*), Class XII (*Themes in Indian History*), ASI (`asi.nic.in`), `india.gov.in` | Cultural monuments/dances belong to Module B; historical context stays in Module A |
| **B. Indian Culture** | CCRT (`ccrtindia.gov.in`), Ministry of Culture (`indiaculture.gov.in`), UNESCO (`whc.unesco.org`), PIB | Cross-reference Module A timelines instead of repeating political history |
| **C. Geography** | NCERT Class IX–XI (*Contemporary India*, *India: Physical Environment*), Census 2011 (`censusindia.gov.in`), IMD, MoEFCC | Border/physical geography of neighbours only; full country profiles & relations live in Module H |
| **D. Indian Polity** | NCERT (*Indian Constitution at Work*), `legislative.gov.in`, `eci.gov.in`, `india.gov.in` | Constitutional bodies & articles only; fiscal schemes live in Module E |
| **E. Indian Economy** | NCERT Class IX–XII, RBI (`rbi.org.in`), `indiabudget.gov.in`, Economic Survey, PIB | Agri-economic schemes (MSP, e-NAM) stay here; agri R&D/biotech stays in Module G |
| **F. General Science** | NCERT Class VI–X Science, Class XI–XII Biology/Env basics, ICMR/WHO | Everyday principles & human body here; institutional/space/defence R&D in Module G |
| **G. Scientific Research** | ISRO (`isro.gov.in`), DRDO (`drdo.gov.in`), ICAR (`icar.org.in`), CSIR (`csir.res.in`), DST, PIB | Current-year launches/awards cross-link to Module I |
| **H. Neighbouring Countries** | MEA (`mea.gov.in`), `knowindia.india.gov.in`, SAARC/BIMSTEC official portals | Owns all neighbour profiles, capitals, currencies, and bilateral relations |
| **I. Current Affairs** | PIB (`pib.gov.in`), `newsonair.gov.in`, RBI/ISRO/Ministry releases | Dated monthly digests (Jan 2026–Feb 2027); 2016–2025 only for essential policy background |

---

## 4. Specialized Multi-Agent Architecture (Agents 1–8)

To prevent duplicate documents, contradictory facts, or style drift, work is coordinated as follows:

| Agent | Domain Assignment | Output Responsibility |
|---|---|---|
| **Agent 1** | Indian History & Culture | Modules A & B (`01_INDIAN_HISTORY`, `02_INDIAN_CULTURE`) |
| **Agent 2** | Geography | Module C (`03_GEOGRAPHY`) |
| **Agent 3** | Indian Polity | Module D (`04_INDIAN_POLITY`) |
| **Agent 4** | Indian Economy | Module E (`05_ECONOMY`) |
| **Agent 5** | General Science & Scientific Research | Modules F & G (`06_GENERAL_SCIENCE`, `07_SCIENTIFIC_RESEARCH`) |
| **Agent 6** | Neighbouring Countries | Module H (`08_NEIGHBOURING_COUNTRIES`) |
| **Agent 7** | Current Affairs (2025–Feb 2027) | Module I (`09_CURRENT_AFFAIRS`) |
| **Agent 8** | Independent Fact-Checking & QA Review | Audits every draft against Tier 1 sources, checks 15-section compliance, verifies MCQ keys & explanations |
| **Coordinator** | Main Agent | Assigns slices, resolves cross-topic overlaps (e.g., Neighbouring Countries vs Geography, Agriculture Economy vs ICAR Research), approves PDF rendering |

---

## 4. PDF Production & Quality Pipeline (Phase 5)

- **Editable Source First:** Every module is authored and reviewed in Markdown (`.md`) with embedded vector/high-res diagrams (Mermaid/SVG/Matplotlib maps & charts).
- **PDF Rendering:** Compiled to **A4** PDFs with:
  - Clean cover/title block, subtitle, and "Updated up to" date stamp
  - Auto-generated Table of Contents
  - Consistent typography, running headers/footers, and page numbers
  - No broken tables, orphaned headings, or clipped diagrams
  - Clickable source URLs in Section 15
- **One Topic = One Complete Document:** Each topic produces ONE comprehensive `.md` source and ONE `.pdf` integrating Story-Based, Visual, Concept, Exam Practice, and Quick Revision elements cleanly without duplication (splitting by chapters only when a topic genuinely requires it).
