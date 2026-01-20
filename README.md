# CAS Auto Fill V4.2.2

A desktop GUI tool that automates IB CAS Activity Record and Reflection entry on the WFLA CAS system. It uses Playwright to control the browser and DeepSeek to generate realistic CAS writing.

## Features
- Tkinter GUI with separate **Record** and **Reflection** workflows
- One‑click club list fetch for Records and Reflections
- DeepSeek text generation:
  - Activity Record description (>= 100 words)
  - Reflection summary (about 20 words)
  - Full reflection (>= 550 words)
- Automatic LayUI date picker handling
- Learning Outcome selection
- Built‑in previews and logs

## Requirements
- Python 3.x
- Playwright
- Requests
- A DeepSeek API key

## Setup
```bash
pip install playwright requests
python -m playwright install
