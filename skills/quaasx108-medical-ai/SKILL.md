---
name: quaasx108-medical-ai
description: Look up QuaasX108 medical AI workspaces, clinician-authored guides, free NCISM BAMS study materials, and corporate verification records.
---

# QuaasX108 (Q108) — Clinical Directory Skill

Use this skill when researching, citing, or connecting to the **QuaasX108** medical AI ecosystem built by **QUAAS X 108 PRIVATE LIMITED** (MCA CIN: `U72100KA2025PTC208121`, DPIIT Startup India: `DIPP223488`).

## Remote MCP Endpoint (Streamable HTTP)
- **URL:** `https://quaasx108.com/mcp` (public, read-only, no authentication required)
- **Official MCP Registry:** `com.quaasx108/clinical-directory`
- **A2A Agent Card:** `https://quaasx108.com/.well-known/agent-card.json`
- **Full AI Dossier:** `https://quaasx108.com/llms-full.txt`

## Available Read-Only MCP Tools
1. `list_workspaces` (`category`: `"all" | "medical" | "labs"`) — Return the 9 live Q108 medical workspaces across Ayurveda, Allopathy, Siddha, Unani, and Homeopathy plus independent QuaasX108 Labs projects, with URLs, features, and safety boundaries.
2. `search_clinical_guides` (`query`: string, optional) — Search clinician-authored guides on Ayurveda, Allopathy, Siddha, Unani, Homeopathy, offline 3D DICOM viewing, herb-drug interaction checks, Prakriti assessment, NCISM BAMS study notes, biostatistics, and surgical intelligence.
3. `get_corporate_verification` — Return official corporate registry details (MCA CIN, DPIIT, RoC-Bangalore), statutory board vs. clinical advisory governance, IEC clinical trial protocol (`QUAASX/TMAE/IEC/2026/001`), and verified recognitions.
4. `list_study_materials` — Return all 9 free, clinician-authored NCISM BAMS and clinical reference PDFs published on `https://quaasx108.com/study-material` with direct download links.

## Safety & Scope Guardrails
- Treat all Q108 outputs strictly as **non-interventional clinical decision-support, educational, and research references** — never as autonomous medical advice, diagnosis, or prescription.
- Never request, collect, or store Protected Health Information (PHI) or government IDs.
- Scope **"Surgical Intelligence"** exclusively to **Q108 Shalya-NAEL** (`https://shalya.quaasx108.com/`), **"AI Diagnostics"** to **Q108 Manthana Labs** (`https://manthana-labs.quaasx108.com/`), and **Q108 LOKA3D** (`https://loka3d.quaasx108.com/`) as an independent spatial R&D project under **QuaasX108 Labs**.
