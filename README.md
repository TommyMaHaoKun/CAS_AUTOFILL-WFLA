# WFLA CAS Automation – V4.0 (DeepSeek Integrated)

V4.0 is a Playwright-based automation script for adding CAS Activity Records to the WFLA system, with **DeepSeek API** integration to automatically generate a realistic CAS reflection/description.

This README describes the behavior and usage of the script in `CAS_AUTOFILL V4.0.py`.

---

## Key Features (V4.0)

- Automated login to the WFLA CAS system
- Navigation to **Club Info → Activity Records**
- Automated **Add Activity Record** workflow (LayUI + iframe popup)
- Interactive user input at runtime for:
  - Club selection (chosen from the system’s actual club list)
  - Event date (YYYY/MM/DD)
  - Activity theme
  - Accumulated hours (C / A / S entered separately)
  - DeepSeek API key (hidden input)
- **DeepSeek-powered activity description generation**
  - Generates an English CAS activity record description (target 120–180 words, guaranteed ≥ 100 words by retry logic)
  - Includes: what I did, what I learned, challenges, impact, next steps
  - Outputs a console preview before filling the form
- Automatic handling of:
  - LayUI form components
  - LayUI calendar with year/month navigation
  - iframe-based pop-up windows used by the system

---

## Workflow

For each execution, the script performs:

1. Prompt user for:
   - Username
   - Password
   - DeepSeek API Key (hidden)
   - Target date (YYYY/MM/DD)
   - Activity theme
   - C/A/S hours
2. Login to the WFLA system
3. Navigate to **Club Info → Activity Records**
4. Click **Add** to open Add Record popup (LayUI iframe)
5. User selects a club from the dropdown list
6. Script calls DeepSeek API to generate an activity description:
   - Uses `deepseek-chat` model by default
   - Retries up to 3 times if output is < 100 words
7. Script prints the generated description preview in the terminal
8. Script fills the form:
   - Club
   - Date (via LayUI calendar navigation)
   - Activity theme
   - C/A/S hours
   - Activity description (DeepSeek-generated)
9. Click **Save**
10. Wait briefly, then close after user confirmation

Each run submits **one complete CAS activity record**.

---

## Requirements

- Python 3.9+
- A Chromium-based browser
- Playwright (Python)
- `requests` (for DeepSeek API calls)
- A valid DeepSeek API key

---

## Installation

```bash
pip install playwright requests
playwright install
