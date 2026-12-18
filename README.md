# URLdetector
URLdetector is a Python-based URL security analysis tool that detects suspicious link patterns and estimates potential URL risk using heuristic analysis. It helps users identify potentially unsafe links before visiting them.


# 🔴 URLdetector

**Detect Suspicious Links. Stay Secure.**

URLdetector is a Python-based URL security analysis tool designed to identify suspicious URLs and highlight potentially harmful link characteristics.

## 🚀 Features

- URL risk score displayed as a percentage.
- Risk classification: Low, Medium, and High.
- Detection of suspicious URL patterns.
- Detection of misleading URL credentials using `@`.
- Identification of known URL shorteners.
- Detection of suspicious keywords.
- Matrix-inspired terminal interface.

## 🛠️ Technologies Used

- Python 3
- Flask (planned web interface)
- Python URL parsing
- Regular Expressions

## 📂 Project Structure

```text
URLdetector/
├── URLdetector.py
├── detector.py
├── app.py
├── requirements.txt
├── templates/
├── static/
└── .gitignore
```

## ⚙️ Installation

```bash
git clone YOUR_REPOSITORY_URL
cd URLdetector
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## ▶️ Run

```bash
python3 URLdetector.py
```

## ⚠️ Disclaimer

URLdetector uses heuristic analysis. Its risk percentage is an indicative score, not a confirmed probability of malicious activity. A low score does not guarantee that a URL is safe.

The tool does not open or visit scanned target URLs.

## 👨‍💻 Author

Created as a cybersecurity learning project.

**URLdetector — Detect Suspicious Links. Stay Secure.**# 
