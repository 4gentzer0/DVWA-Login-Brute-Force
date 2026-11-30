# 🔐 DVWA Login Brute Force with CSRF

A Python 3 proof of concept demonstrating how CSRF tokens and PHP session cookies can be handled during web authentication testing in **Damn Vulnerable Web Application (DVWA)**.

Built for educational purposes and authorized security testing in a controlled lab environment.

---

## ✨ Features

- 🔑 Retrieves the DVWA login CSRF token
- 🍪 Handles PHP session cookies
- 📋 Supports configurable username and password wordlists
- 🔍 Checks login responses
- 🐍 Written in Python 3

## 🛠️ Requirements

- Python 3
- [Requests](https://requests.readthedocs.io/)
- [BeautifulSoup 4](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- A running DVWA lab environment

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/4gentzer0/DVWA-Login-Brute-Force.git
cd DVWA-Login-Brute-Force
```

### 2. Install dependencies

```bash
pip3 install requests beautifulsoup4
```

### 3. Configure the script

Configure the target URL and wordlist paths in the Python script to match your local DVWA lab.

### 4. Run

```bash
python3 dvwa_login_bruteforce_csrf.py
```

## 🎯 Learning Objectives

This project explores:

- Python HTTP requests
- HTTP session management and PHP session cookies
- CSRF token handling
- Web authentication mechanisms
- Login security testing

## 🧪 Lab Environment

Designed for use with **DVWA (Damn Vulnerable Web Application)**, an intentionally vulnerable web application used for security training.

## ⚠️ Disclaimer

This project is intended strictly for educational purposes and authorized security testing.

Only use it against DVWA or systems for which you have explicit permission to conduct testing.

The author is not responsible for any misuse or damage caused by this tool.

---

## 👨‍💻 Author

**4gentzer0**

[GitHub Profile](https://github.com/4gentzer0)
