# Recruitment App: Candidate and Application (Junction Object)

One candidate can apply for many jobs, and one job can receive many candidates. This many-to-many relationship is modelled in Salesforce with a **junction object**.

## Data Model

```
Job Opening  1 ──< Application >── 1  Candidate
```

## Candidate (`Candidate__c`)

Record Name: Candidate Name (Text). Reports and Search enabled, with a custom tab.

| Field | Type |
|---|---|
| Email | Email |
| Phone | Phone |
| Total Experience (`Total_Experience__c`) | Number (2, 1) |

## Application (`Application__c`): Junction Object

Record Name: Auto Number `APP-{0000}`, starting at 1. Reports and Activities enabled, with a custom tab.

| Field | Type |
|---|---|
| Job Opening | Master-Detail (Job Opening) |
| Candidate | Master-Detail (Candidate) |

## Applicant Count

A **Roll-Up Summary** field on Job Opening (COUNT of Applications) shows the number of applicants for each job.

## Key Learnings

- A junction object with two Master-Detail fields creates a many-to-many relationship.
- The first Master-Detail field created is the primary one.
- Deleting a Job Opening or Candidate also deletes its Applications.
- Roll-Up Summary fields count child records without any code.
