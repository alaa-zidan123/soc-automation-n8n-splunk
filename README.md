# SOC Automation with Splunk, n8n and VirusTotal

## Overview

This project demonstrates a SOC automation workflow that connects **Splunk**, **n8n**, and **VirusTotal**.

The workflow starts from Splunk. A file hash is sent from Splunk to an n8n webhook. n8n then uses the hash to query the VirusTotal API and retrieves the file analysis results.

The relevant analysis information is then processed by n8n and sent back to Splunk through the Splunk HTTP Event Collector (HEC).

## Architecture

```text
Splunk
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
   n8n
   │
   │ Processed Event
   ▼
Splunk HEC
   │
   ▼
Splunk
```

## Workflow

### 1. Splunk sends the file hash

The workflow starts in Splunk, where a file hash is sent to an n8n webhook.

### 2. n8n receives the hash

n8n receives the hash through the webhook and uses it to request information about the file from the VirusTotal API.

### 3. VirusTotal analyzes the file

n8n retrieves the VirusTotal file information using the provided hash.

The workflow extracts:

* SHA-256 hash
* Malicious detection count
* Undetected count
* Harmless count

### 4. n8n prepares the event

n8n creates an event containing the extracted VirusTotal information:

```json
{
  "event": {
    "file_hash": "SHA256_HASH",
    "verdict": "Malicious",
    "Malicious": 59,
    "Undetected": 0,
    "Harmless": 20,
    "VT-Analysis": "https://www.virustotal.com/gui/file/SHA256_HASH"
  }
}
```

### 5. n8n sends the event to Splunk

The processed event is sent from n8n to Splunk using the **Splunk HTTP Event Collector (HEC)**.

Splunk then receives and stores the event so the VirusTotal analysis information can be searched and viewed in Splunk.

## Event Fields

The event contains:

* `file_hash` — SHA-256 hash of the file
* `verdict` — value configured in the n8n workflow
* `Malicious` — number of malicious detections returned by VirusTotal
* `Undetected` — number of undetected engines
* `Harmless` — number of harmless results
* `VT-Analysis` — VirusTotal analysis URL

## Technologies

* Splunk
* n8n
* VirusTotal API v3
* Splunk HTTP Event Collector (HEC)

## Security

Credentials and authentication tokens are configured separately in n8n and are not included in this repository.

## Repository Contents

```text
soc-automation-n8n-splunk/
│
├── n8n_workflow.json
└── README.md
```

`n8n_workflow.json` contains the exported n8n workflow.
