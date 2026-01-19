WFLA CAS Automation – V3.1
V3.1 is an interactive Playwright-based automation script for adding CAS Activity Records to the WFLA system.
It automates the full Add Activity workflow while allowing the user to decide all inputs at runtime.
________________________________________
Features (V3.1)
•	Automated login to the WFLA system
•	Navigation to Club Info → Activity Records
•	Automated Add Activity Record flow
•	Interactive user input for:
o	Club selection (from actual system list)
o	Event date (any valid date, auto-selected via LayUI calendar)
o	Activity theme
o	Accumulated hours (C / A / S)
o	Activity description (no word-count restriction)
•	Automatic handling of:
o	LayUI forms
o	LayUI calendar (month/year navigation)
o	iframe-based popups
________________________________________
What This Script Does
For each run, the script will:
1.	Log in to the WFLA system
2.	Open Activity Records
3.	Click Add
4.	Let the user:
o	choose a club
o	enter a date (YYYY/MM/DD)
o	enter activity details
5.	Automatically fill all fields
6.	Click Save
Each run submits one complete CAS activity record.
________________________________________
Requirements
•	Python 3.9+
•	Google Chrome / Chromium
•	Playwright (Python)
________________________________________
Installation
pip install playwright
playwright install
________________________________________
Usage
Run the script:
python CAS_AUTOFILL_V3.1.py
You will be prompted to enter:
•	Username
•	Password
•	Target date (YYYY/MM/DD)
•	Activity theme
•	C / A / S hours
•	Activity description (free text, finish with a blank line)
The browser will open visibly so you can observe the process.
________________________________________
Notes
•	Credentials are not stored in the code or repository.
•	No word-count validation is enforced by the script.
•	Any validation errors come directly from the WFLA system itself.
•	The script is designed for school-permitted automation only.
________________________________________
Limitations
•	One activity record per run
•	No batch input
•	No login-session persistence
•	Requires stable LayUI structure (selectors may break if the site changes)
________________________________________
License
MIT License
