# SOC Automation with Splunk, n8n, VirusTotal, and TheHive

## Overview

This project demonstrates an end-to-end SOC automation workflow that connects **Splunk**, **n8n**, **VirusTotal**, and **TheHive**.

The workflow starts when a file hash is sent to an n8n webhook. n8n then uses the hash to query the VirusTotal API and retrieves the file analysis results.

If the file is detected as malicious, n8n automatically creates a high-severity alert in **TheHive** with relevant observables and forwards the enriched event, along with the TheHive Alert ID, back to **Splunk** through the Splunk HTTP Event Collector (HEC).

## Architecture

```text
File Execution / Trigger
   │
   │ File Hash
   ▼
 n8n Webhook
   │
   │ Hash
   ▼
VirusTotal API
   │
   │ Analysis Results
   ▼
n8n (IF Malicious > 0)
   │
   │ Create Alert + Observables
   ▼
 TheHive API
   │
   │ Alert ID & Metadata
   ▼
Splunk HEC
   │
   ▼
  Splunk
```

## Workflow

### 1. Webhook receives the file hash

The workflow starts when a file hash is sent to the n8n webhook endpoint.

### 2. n8n queries VirusTotal

n8n receives the hash through the webhook and uses it to request file intelligence from the VirusTotal API v3.

### 3. Conditional filtering (IF node)

n8n evaluates the VirusTotal analysis results and checks whether the malicious detection count is greater than 0. Benign files stop silently without generating noise.

### 4. n8n creates an alert in TheHive

For confirmed malicious files, n8n sends a POST request to the TheHive API to create a **HIGH** severity alert (`severity: 3`) containing:

- File name
- SHA-256 hash
- Detection count
- VirusTotal report link
- IOC observables

### 5. n8n prepares and sends the event to Splunk

n8n extracts the newly generated Alert ID from TheHive and sends the correlated event to Splunk using the Splunk HTTP Event Collector (HEC):

```json
{
  "event": {
    "alert_title": "Malicious File Executed: FILE_NAME",
    "severity": "HIGH",
    "thehive_alert_id": "~81940664",
    "malware_hash": "SHA256_HASH",
    "detections": 58,
    "status": "Alert Created in TheHive"
  }
}
```

Splunk then receives and stores the event, so the VirusTotal analysis and the TheHive ticket reference can be searched and monitored in Splunk.

## Event Fields

| Field | Description |
|---|---|
| `alert_title` | Descriptive alert title including the executed file name |
| `severity` | Severity label returned by TheHive (`HIGH`) |
| `thehive_alert_id` | Unique alert identifier created in TheHive for case tracking |
| `malware_hash` | SHA-256 hash of the malicious file |
| `detections` | Number of malicious detections returned by VirusTotal |
| `status` | Workflow action status (`Alert Created in TheHive`) |

## Technologies

- **Splunk** (SIEM)
- **n8n** (SOAR orchestration)
- **VirusTotal API v3** (threat intelligence)
- **TheHive 5** (security incident response platform)
- **Splunk HTTP Event Collector (HEC)**

## Security

Credentials and authentication tokens (VirusTotal API key, TheHive Bearer token, and Splunk HEC token) are configured separately using n8n's built-in credentials manager and are not included in this repository.

## Repository Contents

```text
soc-automation-n8n-splunk/
│
├── n8n_workflow.json
└── README.md
```

`n8n_workflow.json` contains the exported n8n workflow.
