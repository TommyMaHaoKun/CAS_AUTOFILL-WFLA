# WFLA CAS Autofill — V4.2.1

An automated desktop application for completing **IB CAS Activity Records and Activity Reflections** on the WFLA CAS system.  
Version **4.2.1** focuses on improving **AI content quality and strict output control** when using the DeepSeek API.

---

## Features

### Core Functions
- Automated login to the WFLA CAS system
- Automated form filling using browser automation
- Clean desktop GUI (Tkinter-based)
- Supports **two independent workflows**:
  - **Activity Records**
  - **Activity Reflections**

---

## Activity Records Module

- Select club from live data fetched after login
- Select event date
- Input activity theme
- Input CAS hours (C / A / S)
- Use **DeepSeek AI** to generate:
  - A detailed, realistic Activity Record
  - Content is **concrete, specific, and evidence-based**
- Automatically submit the record

---

## Activity Reflection Module

- Navigate automatically to:
  - `Club Info → Activity Reflection → Add`
- Select club
- Input reflection title
- Use **DeepSeek AI** to generate:
  - **Content Summary** (≈20 words, exactly one sentence)
  - **Reflection Content** (≥550 words, multi-paragraph)
- User-selectable **Learning Outcomes**:
  - Awareness  
  - Challenge  
  - Initiative  
  - Collaboration  
  - Commitment  
  - Global Value  
  - Ethics  
  - New Skills
- Automatically checks the corresponding Learning Outcome boxes on the webpage
- Automatically saves the reflection

---

## What’s New in V4.2.1

### DeepSeek Prompt Optimization
- Strictly forbids AI from generating:
  - Titles
  - Labels
  - Explanations
  - Word counts
  - Markdown or bullet points
- AI now outputs **only the final text**, ready for direct form insertion

### Anti-Generic Writing Enforcement
- AI is explicitly instructed to:
  - Focus on **specific actions, decisions, and details**
  - Include **concrete academic content**
- For history-related activities, AI must include:
  - Named historical events, figures, dates, or concepts
- Generic reflections are **only allowed at the very end** of the text

### Improved Content Reliability
- Reduces the need for manual cleanup
- Ensures generated content meets IB CAS standards more consistently

---

## Requirements

### Python
- Python 3.8 or higher

### Required Libraries
```bash
pip install playwright requests tkinter
playwright install
