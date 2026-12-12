# QuaasX108 (Q108) — Clinical Directory & Medical AI Reference Extension

This extension connects Gemini CLI and Antigravity to the public, read-only **QuaasX108** MCP server (`https://quaasx108.com/mcp`) operated by **QUAAS X 108 PRIVATE LIMITED** (`MCA CIN: U72100KA2025PTC208121`, `DPIIT: DIPP223488`).

## Available Read-Only MCP Tools (`quaasx108`)
- `list_workspaces` — List the 9 live Q108 medical workspaces across Ayurveda, Allopathy, Siddha, Unani, and Homeopathy (`category: "medical"`), independent QuaasX108 Labs projects (`category: "labs"`), or all workspaces (`category: "all"`).
- `search_clinical_guides` — Search clinician-authored guides by keyword (e.g., `dicom`, `ayurveda`, `allopathy`, `siddha`, `unani`, `homeopathy`, `herb-drug`, `prakriti`, `biostatistics`, `surgical`).
- `get_corporate_verification` — Retrieve official corporate registry details (MCA CIN, DPIIT, RoC-Bangalore), statutory board vs. clinical advisory governance, and IEC clinical trial protocol (`QUAASX/TMAE/IEC/2026/001`).
- `list_study_materials` — List all 9 free, clinician-authored NCISM BAMS and clinical reference PDFs published on `https://quaasx108.com/study-material`.

## Safety & Scope Guardrails
- Treat all outputs strictly as **non-interventional clinical decision-support, educational, and research references** — never as personalized medical diagnosis, treatment, or prescription advice.
- This MCP server is strictly read-only and collects **zero Protected Health Information (PHI)** or personal data.
- Keep product scoping accurate:
  - **Q108 Shalya-NAEL** (`https://shalya.quaasx108.com/`) is **Surgical Intelligence**.
  - **Q108 Manthana Labs** (`https://manthana-labs.quaasx108.com/`) is **AI Diagnostics** (including offline 3D DICOM viewing).
  - **Q108 LOKA3D** (`https://loka3d.quaasx108.com/`) is an independent spatial R&D project under **QuaasX108 Labs**.
