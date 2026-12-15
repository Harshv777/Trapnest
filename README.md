Trapnest 🍯

A lightweight Python-based honeypot framework designed to detect, log, and analyze unauthorized access attempts and malicious network activity.

Features

• Modular Architecture: Separates configuration management, core honeypot logic, and execution entry points.
• Custom Configuration: Easily adjust ports, logging paths, and decoy responses via config_loader.py.
• Activity Logging: Captures attacker interactions and connection metadata for security analysis.

Project Structure
trapnest/

├── __init__.py        # Package initialization

├── __main__.py        # Main entry point to run the honeypot

├── config_loader.py   # Loads and validates configuration settings

├── funcs.py           # Core honeypot handlers and helper functions

├── .gitignore         # Ignores virtual environment and local files

└── README.md          # Project documentation

Getting Started
Prerequisites
• Python 3.8 or higher
Installation
1. Clone the repository:bash
git clone https://github.com/Harshv777/Trapnest.git
cd Trapnest
2. Create and activate a virtual environment:bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate

3. Install dependencies (if applicable):bash
pip install -r requirements.txt

Usage

Run the honeypot directly as a Python module:
bash
python -m trapnest
Or execute the main script:
bash
python __main__.py

Disclaimer

This project is intended for educational and authorized security research purposes only. Always ensure you have proper authorization before deploying honeypots or monitoring network traffic.
