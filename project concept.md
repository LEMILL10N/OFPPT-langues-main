# Project Concept — OFPPT-langues-main

## Purpose

Windows-only automation bot for **Altissia OFPPT language courses** (French and English). Uses GUI automation to interact with Firefox while logged into Altissia. For educational purposes only.

## How to Run

1. **Prerequisites:** Windows, Firefox, logged-in Altissia account, Python installed.

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the desired course script:

```bash
python fr.py   # French course
python en.py   # English course
```

## Languages Used

- Python
- pyautogui, pycaw, comtypes, colorama (Windows automation)
