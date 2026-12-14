# 🚀 Day 2/30 – Job Openings | TalentBridge

![Day](https://img.shields.io/badge/Day-2%2F30-blue) ![Platform](https://img.shields.io/badge/Platform-Salesforce-00A1E0) ![Status](https://img.shields.io/badge/Status-Completed-success)

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge

> 💬 **Client Brief:** *"Our clients send us job openings by email and we lose track of them."*

## 🎯 Objective
Give TalentBridge **one place for every job opening**: which client it is for, the experience needed and whether it is still open.

## 🧩 Data Model

```mermaid
erDiagram
    ACCOUNT |o--o{ JOB_OPENING : "has"
    JOB_OPENING {
        string Name "Job Title"
        lookup Client__c
        picklist Status__c
        number Min_Experience__c
    }
```

## 🛠️ What I Built

**Custom Object:** Job Opening (`Job_Opening__c`)

| Field Label | API Name | Type | Purpose |
|---|---|---|---|
| Client | `Client__c` | Lookup (Account) | Which client is hiring |
| Status | `Status__c` | Picklist: Open, On Hold, Closed | Tracks progress |
| Min Experience | `Min_Experience__c` | Number (2, 1) | Years required |

## 📋 Records Created

| Job Title | Client | Status | Experience |
|---|---|---|---|
| Salesforce Developer | Nimbus Software | 🟢 Open | 2 years |
| QA Engineer | Orbit Fintech | 🟢 Open | 1 year |
| Java Lead | Nimbus Software | 🔴 Closed | 6 years |

## ✅ Verification
- **Open Jobs** list view (Status = Open) shows the open positions.
- **Nimbus Software** account shows its jobs in the related list.

## 📸 Screenshots

**Job Opening Object**
![Job Opening Object](screenshots/day-2-object.png)

**Open Jobs List View**
![Open Jobs](screenshots/day-2-open-jobs.png)

**Nimbus Software Related List**
![Related List](screenshots/day-2-related-list.png)

## 💡 Key Learnings
- Created a custom object, custom fields and a list view.
- A Lookup relationship connects records while keeping them independent.
- **Label vs API Name:** the label is what users see; the API name is what code and automation use.

## ⏭️ Next
**Day 3:** Candidates and Applications.

---
**#PermiesIntelliSF30 | PermiesIntelli**
