
# WHOIS Domain Lookup — Beginner Friendly

This project lets you look up WHOIS information for any domain (e.g., `google.com`) and save it to CSV. It includes:
- **Single domain** lookup (`whois_lookup.py`)
- **Batch** lookup from a CSV list (`whois_batch.py`)
- Sample `domains_input.csv`
- Step‑by‑step instructions below

---

## What you'll need
- **Python 3.8+**
- **pip** (comes with Python)
- Works on **Windows / macOS / Linux**

---

## Quick Start (Step by Step)

1. **Download this project** (ZIP) and unzip it anywhere on your computer.
2. Open the folder in **VS Code** (File → Open Folder…).
3. Open a terminal in VS Code (**Terminal → New Terminal**).

4. *(Optional but recommended)* Create a virtual environment:
   - **Windows**
     ```powershell
     python -m venv venv
     .\venv\Scripts\activate
     ```
   - **macOS / Linux**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

5. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

6. **Run a single lookup** (replace the domain as needed):
   ```bash
   python whois_lookup.py --domain google.com
   ```
   Or just run without `--domain` and the script will **ask you** for one.

7. **Run batch lookups** using the sample list:
   ```bash
   python whois_batch.py --input domains_input.csv
   ```

8. **See results** in the `output/` folder:
   - `whois_results.csv` (single)
   - `whois_results_batch.csv` (batch)

9. **Open the CSV** in Excel or Google Sheets to review.

10. **(Optional) Deactivate** the virtual environment when done:
    ```bash
    deactivate
    ```

---

## Project Structure
```
whois_project/
├─ whois_lookup.py          # Single domain WHOIS lookup
├─ whois_batch.py           # Batch WHOIS lookup from a CSV
├─ requirements.txt         # Dependencies
├─ domains_input.csv        # Sample domains list
├─ output/
│  ├─ whois_results.csv
│  └─ whois_results_batch.csv
└─ README.md
```

---

## Troubleshooting

- **ModuleNotFoundError: No module named 'whois'**  
  You didn’t install dependencies. Run: `pip install -r requirements.txt`.

- **Timeouts / empty fields**  
  WHOIS data varies by registry; some fields can be hidden (privacy-protected). Try again later or with a different domain.

- **Multiple dates (lists)**  
  Some registrars return lists. The scripts normalize these to a readable string automatically.

- **macOS uses 'python3'**  
  Replace `python` with `python3` in commands if needed.

---

## Legal Note
WHOIS data is provided by registries/registrars for operational use. Respect rate limits, terms of use, and privacy policies. This project is for **educational use**.
