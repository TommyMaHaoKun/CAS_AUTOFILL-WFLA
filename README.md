# WFLA CAS Automation – V4.1 (GUI + DeepSeek)

V4.1 is a desktop GUI application built with **Tkinter** that automates adding **CAS Activity Records** to the WFLA system using **Playwright (Python)**.  
It integrates **DeepSeek API** to generate an English activity description automatically, so the user does not need to write the content manually.

This README describes only **V4.1**.

---

## Key Features (V4.1)

- **GUI application (Tkinter + ttk)**
  - Clean form-style interface
  - No terminal-based data entry required
- **Automated login and navigation**
  - Logs into the WFLA system
  - Navigates to **Club Info → Activity Records**
- **Full “Add Record” automation**
  - Opens Add Record (LayUI iframe popup)
  - Fills all required fields
  - Clicks **Save**
- **Club selection from real system list**
  - “Fetch clubs” button retrieves available club options from the website
  - User selects a club from a dropdown list in the app
- **LayUI calendar automation**
  - User enters a target date (`YYYY/MM/DD`)
  - Script automatically navigates LayUI calendar by year/month and selects the day
- **DeepSeek-integrated content generation**
  - Generates a realistic English CAS activity description
  - Includes: what I did, what I learned, challenges, impact, next steps
  - Description preview shown in the GUI before submission
- **C/A/S hours supported**
  - Separate input fields for Creativity / Activity / Service hours

---

## What the App Does (Workflow)

1. User enters credentials, DeepSeek API key, activity details (date/theme/hours)
2. User clicks **Fetch clubs**
   - App opens the website, logs in, opens Add Record, reads club dropdown, then closes the browser
3. User selects a club from the dropdown
4. User clicks **Run autofill**
   - App logs in again
   - Navigates to Activity Records → Add
   - Selects the club
   - Calls DeepSeek API to generate a description
   - Shows the generated description in the preview area
   - Fills date/theme/hours/description
   - Clicks **Save**
5. Logs are printed in the GUI log panel

Each run submits **one CAS activity record**.

---

## Requirements

- Python 3.9+
- Windows/macOS/Linux with a GUI environment
- Chromium-based browser (Playwright-managed)
- Internet access (for DeepSeek API)

---

## Dependencies

Install required packages:

```bash
pip install playwright requests
playwright install
