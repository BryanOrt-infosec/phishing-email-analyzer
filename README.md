# Phishing Email Analyzer

## Project Overview

This project simulates a basic phishing email investigation performed by a security analyst. Phishing attacks remain one of the most common social engineering techniques used by threat actors to trick users into revealing sensitive information such as credentials, financial data, or personal details.

The goal of this project is to demonstrate how suspicious emails can be analyzed using simple Linux command-line tools to identify phishing indicators such as malicious links, impersonated domains, and social engineering language.

This project replicates a simplified real-world workflow that could occur in a Security Operations Center (SOC) during the investigation of a reported phishing email.

---

## Investigation Objective

The primary objective of this project is to identify potential phishing indicators within a suspicious email by performing a basic threat analysis.

Specifically, this investigation aims to:

- Examine suspicious email content
- Identify potential domain impersonation
- Extract suspicious URLs from the message
- Detect social engineering tactics used in phishing campaigns
- Document findings in a structured investigation format

---

## Technologies Used

- **Linux (Ubuntu)**
- **Linux Command Line Interface (CLI)**
- **Basic Threat Analysis Techniques**
- **Log and Text Analysis using grep**

---

## Project Structure

```
phishing-email-analyzer
│
├── evidence
│   └── suspicious_email.txt
│
├── screenshots
│   ├── 01-project-folders.png
│   ├── 02-phishing-email.png
│   ├── 03-suspicious-link.png
│   └── 04-phishing-indicators.png
│
└── README.md
```

---

# Investigation Steps

## 1. Creating the Project Workspace

A structured workspace was created to organize investigation evidence and screenshots.

Commands used:

```
mkdir phishing-email-analyzer
cd phishing-email-analyzer
mkdir evidence
mkdir screenshots
ls
```

### Screenshot

![Project Workspace](screenshots/01-project-folders.png)

---

## 2. Reviewing the Suspicious Email

The reported phishing email was stored as evidence and reviewed to identify suspicious characteristics.

Command used:

```
cat evidence/suspicious_email.txt
```

### Screenshot

![Phishing Email Content](screenshots/02-phishing-email.png)

---

## 3. Extracting Suspicious URLs

Security analysts frequently extract URLs from suspicious emails to identify potentially malicious links.

Command used:

```
grep "http" evidence/suspicious_email.txt
```

This command isolates any URLs present in the message body.

### Screenshot

![Suspicious Link Extraction](screenshots/03-suspicious-link.png)

---

## 4. Identifying Social Engineering Indicators

Phishing emails typically contain language designed to pressure users into taking immediate action.

Indicators identified in the email include:

- Urgent language requesting immediate verification
- Requests for account confirmation
- Suspicious external links
- Domain impersonation resembling legitimate services

Command used:

```
grep "verify" evidence/suspicious_email.txt
```

### Screenshot

![Phishing Indicators](screenshots/04-phishing-indicators.png)

---

# Key Phishing Indicators Identified

The investigation identified several common phishing techniques:

• **Domain Impersonation** – The sender domain closely resembles a legitimate service but contains subtle differences.  
• **Urgency and Pressure** – The email urges the recipient to act quickly to avoid account suspension.  
• **Suspicious External Links** – The email directs users to a non-legitimate domain.  
• **Credential Harvesting Attempt** – The message attempts to trick users into verifying account information.

---

# Skills Demonstrated

This project demonstrates several practical cybersecurity skills:

- Phishing threat analysis
- Email content investigation
- Social engineering detection
- Linux command-line usage
- Basic incident investigation methodology
- Security documentation practices

---

# Conclusion

This project demonstrates how phishing emails can be analyzed using simple Linux-based tools to identify common attack indicators. Phishing investigations like this are a common responsibility for analysts working in Security Operations Centers (SOC) and incident response teams.

Understanding how to detect phishing attempts is a critical skill for cybersecurity professionals because social engineering remains one of the most effective attack vectors used by threat actors.

---

# Author

Bryan O.

Cybersecurity Portfolio Project
