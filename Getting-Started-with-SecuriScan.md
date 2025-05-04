
# Getting Started with SecuriScan

Welcome to **SecuriScan**, your go-to tool for identifying and mitigating common vulnerabilities in websites and web applications. This guide will walk you through the steps to get started with SecuriScan, from installation to usage.

---

## Prerequisites

Before running SecuriScan, make sure you have the following installed:

- **Python 3.x**: SecuriScan is built with Python, so ensure that Python 3.x is installed. You can download it from [python.org](https://www.python.org/downloads/).
- **Required Libraries**: You'll need to install the dependencies using the `requirements.txt` file or manually via pip. Run this command:

```bash
pip install -r requirements.txt
```

---

## Installing SecuriScan

1. Clone the repository to your local machine:

```bash
git clone https://github.com/n03stalg1a/SecuriScan.git
cd SecuriScan
```

2. Install the dependencies:

```bash
pip install -r requirements.txt
```

---

## Usage

Once everything is installed, you can run SecuriScan in two ways:

### **1. Running the Python Script**

Run the Python script directly by executing the following command:

```bash
python SecuriScan.py
```

You will be prompted to enter the URL of the website you want to scan.

### **2. Running the Executable (.exe)**

If you’ve packaged SecuriScan into an executable using PyInstaller, you can run the `.exe` directly by double-clicking it or executing it from the command line:

```bash
SecuriScan.exe
```

---

## Features of SecuriScan

SecuriScan performs several checks to identify vulnerabilities:

- **Outdated Libraries**: Detects vulnerable versions of libraries like jQuery and Bootstrap.
- **Exposed Admin Panels**: Identifies publicly exposed admin panels.
- **Missing Security Headers**: Checks for missing HTTP security headers.
- **Advanced Vulnerabilities**: Identifies potential CSRF, XSS, SQL Injection, and Directory Traversal vulnerabilities.

---

## Conclusion

SecuriScan is designed to help web developers and security professionals ensure their websites are secure. If you run into any issues or have questions, feel free to [open an issue](https://github.com/n03stalg1a/SecuriScan/issues) or reach out to the community.

Thank you for using **SecuriScan**!
