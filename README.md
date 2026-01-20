# WFLA CAS Automation – V4.2 (GUI + DeepSeek)

V4.2 is a desktop GUI application built with **Tkinter** that automates CAS submissions on the WFLA system using **Playwright (Python)**.  
Compared to earlier versions, V4.2 supports **two workflows**:

1. **Activity Records** (CAS hours record entry)
2. **Activity Reflection** (reflection entry with Learning Outcomes)

V4.2 integrates **DeepSeek API** to generate English CAS content automatically.

---

## Key Features

### General
- Clean **GUI (Tkinter + ttk)** for non-technical users
- Automated login to the WFLA system
- Handles LayUI components and iframe-based popups
- DeepSeek API integration for auto-generated English content
- One submission per run (no batch mode)

### Activity Records
- Navigate: **Club Info → Activity Records → Add**
- Fetch club list from the real dropdown on the site
- User selects:
  - Club
  - Event date (`YYYY/MM/DD`)
  - Activity theme
  - C/A/S hours
- DeepSeek generates an English description (≥100 words)
- Script fills fields and clicks **Save**

### Activity Reflection
- Navigate: **Club Info → Activity Reflection → Add**
- Fetch club list from the real dropdown on the site
- User inputs:
  - Club
  - Title
  - Learning Outcomes (multi-select)
- DeepSeek generates:
  - **Content Summary** (short abstract, ~20 words)
  - **Reflection Content** (English reflection, ≥550 words)
- Script fills fields, ticks selected Learning Outcomes, and clicks **Save**

---

## Requirements

- Python 3.9+
- A desktop environment (Windows/macOS/Linux with GUI)
- Internet access (DeepSeek API)
- Playwright-managed Chromium browser

---

## Installation

```bash
pip install playwright requests
playwright install
