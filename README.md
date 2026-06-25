# nmap-dash

Web app for visualizing nmap xml scan results, built in Dash

## Usage

1. Clone repo and install dependencies:
```bash
   git clone https://github.com/nomad1x2/Nmap-Dash.git
   cd Nmap-Dash
   pip install -r requirements.txt
```

2. Run the app:
```bash
   python nmap-dash.py
```

3. Open http://localhost:8050 and drop your nmap `.xml` file into the upload zone

## Preview

![Nmap Dash screenshot](screenshots/preview.png)

## Generate a compatible scan

The app expects an nmap xml with service/version detection and at least some identified CVEs:
- Or its just a fancy open port nmap scan visualizer

```bash
nmap -sV -O --script *vuln* -oX scan.xml <target>
```

## Notes

OS version detection is based on best guess if no OS data is read from the scan
Made to identify CVE's or other hostscript-based vulnerabilities specifically