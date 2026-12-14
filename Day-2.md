 Day 2/30 – Job Openings | TalentBridge

![Day](https://img.shields.io/badge/Day-2%2F30-blue) ![Platform](https://img.shields.io/badge/Platform-Salesforce-00A1E0) ![Status](https://img.shields.io/badge/Status-Completed-success)

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge

> 💬 **Client Brief:** *"Our clients send us job openings by email and we lose track of them."*

 Objective
Give TalentBridge **one place for every job opening**: which client it is for, the experience needed and whether it is still open.

 Data Model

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

 What I Built

**Custom Object:** Job Opening (`Job_Opening__c`)

| Field Label | API Name | Type | Purpose |
|---|---|---|---|
| Client | `Client__c` | Lookup (Account) | Which client is hiring |
| Status | `Status__c` | Picklist: Open, On Hold, Closed | Tracks progress |
| Min Experience | `Min_Experience__c` | Number (2, 1) | Years required |
<img width="1891" height="796" alt="image" src="https://github.com/user-attachments/assets/a9390b96-f835-436c-8d52-959c41b79b6e" />
Records Created

| Job Title | Client | Status | Experience |
|---|---|---|---|
| Salesforce Developer | Nimbus Software | 🟢 Open | 2 years |
| QA Engineer | Orbit Fintech | 🟢 Open | 1 year |
| Java Lead | Nimbus Software | 🔴 Closed | 6 years |
<img width="584" height="541" alt="image" src="https://github.com/user-attachments/assets/5c023887-07c3-4395-a78a-51b94c4b746d" />


## ✅ Verification
- **Open Jobs** list view (Status = Open) shows the open positions.
- <img width="1875" height="465" alt="image" src="https://github.com/user-attachments/assets/58f555e1-268a-42bd-a0c5-b18f82eec89e" />
- **Nimbus Software** account shows its jobs in the related list.
- <img width="545" height="809" alt="image" src="https://github.com/user-attachments/assets/b247dc49-7071-46af-83c6-d1efa4c39ddf" />


## 💡 Key Learnings
- Created a custom object, custom fields and a list view.
- A Lookup relationship connects records while keeping them independent.
- **Label vs API Name:** the label is what users see; the API name is what code and automation use.

## ⏭️ Next
**Day 3:** Candidates and Applications.

---
**#PermiesIntelliSF30 | PermiesIntelli**
