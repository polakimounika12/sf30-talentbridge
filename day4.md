Day 4/30 – Rules That Protect the Data

Project: TalentBridge – Recruitment Management System
Challenge: PermiesIntelli Salesforce 30-Day Challenge

1. Client Requirement

The recruitment team faced three problems:

* Recruiters accidentally entered negative years of experience.
* Applications were created for already-closed job openings.
* Recruiters could not easily identify whether a candidate met the minimum experience requirement.

Objective: Implement Salesforce Validation Rules and Formula Fields to maintain data quality and automate experience evaluation.

2. Implementation

2.1 Prevent Negative Experience

Object: Candidate
Feature: Validation Rule
Rule Name: Experience_Not_Negative
Field API Name: Total_Experience__c

Formula:

Total_Experience__c < 0
Error Message: Experience cannot be negative.
<img width="2295" height="297" alt="image" src="https://github.com/user-attachments/assets/76f82ff5-1f44-46f7-a348-bbedaa5bee22" />

<img width="1009" height="557" alt="image" src="https://github.com/user-attachments/assets/df501159-2dbb-40f1-95e8-6080fad81f06" />



Why Validation Rule?

Validation Rules prevent users from saving records when the entered data violates business requirements.

For example:

* -2 years → Blocked
* 0 years → Allowed
* 2.5 years → Allowed

2.2 Prevent Applications for Closed Jobs

Object: Application
Feature: Validation Rule
Rule Name: Job_Must_Be_Open

Formula:

AND(
    ISNEW(),
    ISPICKVAL(Job_Opening__r.Status__c, "Closed")
)
<img width="2232" height="306" alt="image" src="https://github.com/user-attachments/assets/43ec261e-a9cb-4ee2-9bf9-2ba0931144f8" />
Error Message: This job is closed and cannot take new applications.
<img width="1885" height="694" alt="image" src="https://github.com/user-attachments/assets/ed8c9406-29da-4340-8fe6-c912bf45c012" />


Why these functions?

* AND() – Checks whether both conditions are TRUE.
* ISNEW() – Checks whether the application is being created.
* ISPICKVAL() – Checks whether the Job Opening Status picklist value is Closed.

Why use ISNEW()?

The requirement is to block only new applications for closed jobs.

Without ISNEW(), existing applications could also be blocked from editing after the related job is closed.

Test Case:

Tried creating an Application for Sneha against Java Lead when the job was Closed.

Expected Result: Salesforce displays the validation error and prevents the record from being saved.

2.3 Candidate Experience Eligibility

Object: Application
Feature: Formula Field
Field Label: Meets Experience
Field API Name: Meets_Experience__c
Return Type: Checkbox

Formula:

Candidate__r.Total_Experience__c >=
Job_Opening__r.Min_Experience__c

Why Formula Field?

A Formula Field automatically calculates the result based on related record values.

* TRUE – Candidate meets the minimum experience requirement.
* FALSE – Candidate does not meet the requirement.

Expected Results:

Candidate	Result
Priya	TRUE
Arjun	TRUE
Sneha	FALSE
<img width="2495" height="621" alt="image" src="https://github.com/user-attachments/assets/ff3d7d31-4d9a-44fb-ae3e-d4f1642ebd79" />
<img width="2463" height="524" alt="image" src="https://github.com/user-attachments/assets/8f8deaf7-e994-41ba-af46-bf04dec9cc4a" />
<img width="2488" height="578" alt="image" src="https://github.com/user-attachments/assets/a4fc6d58-a854-4494-af52-4d9ed1f909c8" />



3. Important Salesforce Concepts Learned

Concept	Purpose
Validation Rule	Prevents invalid records from being saved
Formula Field	Automatically calculates values
AND()	Checks multiple conditions
ISNEW()	Identifies new records
ISPICKVAL()	Compares picklist values
__c	Custom field API name
__r	Relationship reference used to access related records

4. Why I Used These Features Instead of Apex

I used declarative Salesforce features because these requirements involve straightforward validation and calculations.

* Validation Rules enforce business conditions.
* Formula Fields calculate candidate eligibility automatically.
* No Apex code is required for these requirements.

5. Challenges Faced

1. Cross-object relationships: Learned how to access Candidate and Job Opening fields using __r.
2. Validation logic: Understood why ISNEW() is necessary to prevent blocking existing applications.
3. Formula return type: Selected Checkbox to display candidate eligibility as TRUE or FALSE.
4.  Candidate_r.Total_Experiencec >= Job_Openingr.Min_Experience_c
Formula Field Not Visible
5.After creating the Meets_Experience__c Formula Field, I couldn’t find it in the Application Page Layout.
Solution: Initially, I had not enabled Field-Level Security (FLS) visibility for all profiles. I updated the field-level security settings to make the field visible to the required profiles. After that, I edited the Application Page Layout, dragged the Formula Field onto the layout, and saved the changes.
Learning: Creating a field is not enough. We must also configure Field-Level Security and add the field to the appropriate Page Layout to make it visible to users.

<img width="2490" height="825" alt="image" src="https://github.com/user-attachments/assets/90e1acac-d8bf-44cb-9ea7-c10af5f3b7f1" />

<img width="2487" height="849" alt="image" src="https://github.com/user-attachments/assets/0c577abb-6bad-411a-99e9-78e6d8ea5cee" />



6. Testing Checklist

* [ ]	Negative experience is blocked.
* [ ]	Zero and positive experience are accepted.
* [ ]	New applications for closed jobs are blocked.
* [ ]	New applications for open jobs are allowed.
* [ ]	Existing applications remain editable after job closure.
* [ ]	Priya and Arjun meet the experience requirement.
* [ ]	Sneha does not meet the experience requirement.

7. Key Learning

Learned to use Validation Rules for data quality, Formula Fields for automatic calculations, and cross-object relationships to access parent record fields.

Next: Day 5/30 – Continuing the TalentBridge Salesforce project.

Challenge: PermiesIntelli Salesforce 30-Day Challenge

#PermiesIntelliSF30 #Salesforce #SalesforceAdmin #SalesforceDeveloper
