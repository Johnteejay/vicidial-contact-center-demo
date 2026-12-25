<div align="center">

![Project banner](assets/banner.svg)

# VICIdial Contact Center Architecture

### Contact Centre Systems  |  Project Case Study

**John Adetoye** · Marketing and CRM Automation · Business Growth Systems

![VICIdial](https://img.shields.io/badge/VICIdial-34165C?style=for-the-badge) ![Asterisk](https://img.shields.io/badge/Asterisk-34165C?style=for-the-badge) ![Campaigns](https://img.shields.io/badge/Campaigns-34165C?style=for-the-badge) ![AMD](https://img.shields.io/badge/AMD-34165C?style=for-the-badge) ![Reporting](https://img.shields.io/badge/Reporting-34165C?style=for-the-badge)

[Behance Portfolio](https://www.behance.net/arieldigital2024) · [GitHub Profile](https://github.com/Johnteejay) · [LinkedIn](https://www.linkedin.com/in/johnadetoye/)

</div>

---

## Project Snapshot

| | |
|---|---|
| **Project** | VICIdial Contact Center Architecture |
| **Category** | Contact Centre Systems |
| **Built for** | Outbound teams who need structure around agents and campaigns |
| **Role** | System design, workflow architecture, implementation notes |
| **Stack** | VICIdial, Asterisk, Campaigns, AMD, Reporting |
| **Focus** | Clear structure, reliable handover, follow up that does not depend on memory |

## The Problem

Agents dial without a clear campaign structure, lists get worked twice, and reporting cannot answer simple questions about the day.

This is the part buyers usually feel first. The tools are already there, but they are not connected into one clear journey, so work falls between people and systems.

## The Brief

Lay out a contact centre architecture covering agents, campaigns, lists, answering machine detection and reporting, so operations can be planned properly.

## The Solution

The build is organised as one connected flow, so every step has an owner, a trigger and a next action.

```mermaid
flowchart LR
    N0["Lead List"] --> N1["Campaign"] --> N2["Dialler"] --> N3["Agent"] --> N4["Disposition and Report"]
```

### How it works

1. **Lead List** hands over cleanly to campaign.
2. **Campaign** hands over cleanly to dialler.
3. **Dialler** hands over cleanly to agent.
4. **Agent** hands over cleanly to disposition and report.
5. **Disposition and Report** closes the loop, so nothing is left waiting without a next step.

## What Was Delivered In This Project

- Campaign structure
- Agent workflow
- List management plan
- AMD considerations
- Reporting outline

## Key Decisions

- Dispositions designed before dialling starts
- Lists segmented so leads are not overworked
- Reporting tied to campaign decisions

## Implementation Notes

- Structure first, tools second. The workflow is mapped before any settings are touched.
- Every entry point creates a record, so progress can be checked at any stage.
- Names, numbers and credentials in examples are placeholders. Real secrets never belong in a repository.
- The system is designed to be adapted to the tools a business already uses, rather than forcing a full rebuild.

## Testing Checklist

- [ ] Agent login flow
- [ ] Campaign pause and resume
- [ ] Disposition accuracy
- [ ] Daily report review

## Who This Helps

Outbound teams who need structure around agents and campaigns. If your current setup depends on memory, inboxes and manual chasing, this structure shows how it can be organised into a system your team can actually follow.

## Related Work

- [CRM Lead Follow Up Automation](https://github.com/Johnteejay/crm-lead-follow-up-automation)
- [Business Website Lead Capture System](https://github.com/Johnteejay/business-website-lead-capture)
- [VoIP PBX Architecture Lab](https://github.com/Johnteejay/voip-pbx-architecture-lab)
- [Full portfolio on Behance](https://www.behance.net/arieldigital2024)

---

<div align="center">

**John Adetoye**

I help coaches, consultants and business owners turn attention into clients through digital marketing, CRM automation and connected business systems.

[Behance](https://www.behance.net/arieldigital2024) · [LinkedIn](https://www.linkedin.com/in/johnadetoye/) · johnadetoye8@gmail.com

</div>
