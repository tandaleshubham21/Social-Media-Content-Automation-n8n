<div align="center">

# 🤖 Annual Report → Social Content Automation
**n8n · Google Gemini · Google Drive**

**Portfolio owner & maintainer: [Shubham Tandale](https://github.com/tandaleshubham21)**

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-Generative%20AI-4285F4?style=flat-square)
![Status](https://img.shields.io/badge/Status-Documentation%20only-8b949e?style=flat-square)

</div>

## Business challenge
Annual reports contain valuable business information, but transforming long documents into concise, channel-specific content takes time. This project proposes an AI-assisted approach to reduce repetitive drafting while retaining human editorial control.

## Proposed architecture

```mermaid
flowchart LR
  A[Annual report in Google Drive] --> B[n8n orchestration]
  B --> C[Extract relevant text]
  C --> D[Gemini drafts content]
  D --> E[Human fact-check and approval]
  E --> F[Approved platform-specific drafts]
```

## Planned capabilities

| Component | Intended purpose |
| --- | --- |
| Google Drive | Source document access |
| n8n | Workflow orchestration |
| Google Gemini | Summarization and content drafting |
| Human review | Verify claims, citations and tone |

## Current status
This repository currently contains documentation only. The executable workflow JSON, sample documents, prompts and outputs are not yet included. No deployment or measured productivity improvement is claimed.

## Implementation roadmap

- [ ] Export a credential-free n8n workflow JSON.
- [ ] Document prerequisites and least-privilege access.
- [ ] Add a public or synthetic sample report.
- [ ] Include prompt templates and sample outputs.
- [ ] Add source verification and human approval.
- [ ] Measure drafting time and quality against a manual baseline.

## Responsible use
Never commit credentials or confidential documents. Use authorized source material and verify generated financial or business claims before publication.

---

**Maintained by Shubham Tandale** · [More analytics projects](https://github.com/tandaleshubham21)
