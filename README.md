# WFLA CAS Automation – V3.1

An interactive automation script for adding CAS Activity Records to the WFLA system using **Playwright (Python)**.  
This document describes **only V3.1**.

---

## Version

**V3.1 – Interactive Single-Record Automation**

---

## Features

- Automated login to the WFLA CAS system
- Navigation to **Club Info → Activity Records**
- Automated **Add Activity Record** workflow
- Fully interactive user input at runtime:
  - Club selection (chosen from the actual club list provided by the system)
  - Event date (user-defined, any valid date)
  - Activity theme
  - Accumulated hours (C / A / S entered separately)
  - Activity description (free text, no word-count enforcement)
- Automatic handling of:
  - LayUI form components
  - LayUI calendar with year and month navigation
  - iframe-based pop-up windows used by the system

---

## Workflow

For each execution, the script performs the following steps:

1. Log in to the WFLA system
2. Navigate to **Activity Records**
3. Click the **Add** button
4. Open the Add Activity Record pop-up window
5. Allow the user to:
   - Select a club
   - Specify a target date
   - Enter activity details
6. Automatically fill all form fields
7. Click **Save** to submit the activity record

Each execution submits **one complete CAS activity record**.

---

## Requirements

- Python 3.9 or later
- Chromium-based browser
- Playwright (Python)

---

## Installation

```bash
pip install playwright
playwright install
