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
<img width="1201" height="495" alt="image" src="https://github.com/user-attachments/assets/8370877c-849c-47f9-8efd-1d5a5e21a62d" />
<img width="1299" height="511" alt="image" src="https://github.com/user-attachments/assets/073fd826-ab45-4d6f-b9b8-c37009af812d" />

## Application (`Application__c`): Junction Object

Record Name: Auto Number `APP-{0000}`, starting at 1. Reports and Activities enabled, with a custom tab.

| Field | Type |
|---|---|
| Job Opening | Master-Detail (Job Opening) |
| Candidate | Master-Detail (Candidate) |
<img width="1185" height="532" alt="image" src="https://github.com/user-attachments/assets/6f0d4bf0-139a-4bdd-9633-4a93dc0d7ced" />
## Applicant Count
A **Roll-Up Summary** field on Job Opening (COUNT of Applications) shows the number of applicants for each job.
<img width="1892" height="720" alt="image" src="https://github.com/user-attachments/assets/3d1482de-37dc-402d-b204-ef66b4fc616c" />




## Key Learnings

- A junction object with two Master-Detail fields creates a many-to-many relationship.
- The first Master-Detail field created is the primary one.
- Deleting a Job Opening or Candidate also deletes its Applications.
- Roll-Up Summary fields count child records without any code.
