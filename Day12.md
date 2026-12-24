Client brief: “One: a candidate must not apply twice for the same job. Two: when we hire someone, close the job automatically.” Validation rules cannot look at other records, so today you write a trigger, with the logic in a handler class, bulk-safe from the start.
created apex handler class
public with sharing class ApplicationTriggerHandler {
    public static void blockDuplicates(List<Application__c> incoming) {
        Set<Id> candidateIds = new Set<Id>();
        for (Application__c a : incoming) {
            candidateIds.add(a.Candidate__c);
        }
        Set<String> taken = new Set<String>();
        for (Application__c a : [SELECT Candidate__c, Job_Opening__c FROM Application__c
                                 WHERE Candidate__c IN :candidateIds]) {
            taken.add(a.Candidate__c + '|' + a.Job_Opening__c);
        }
        for (Application__c a : incoming) {
            String key = a.Candidate__c + '|' + a.Job_Opening__c;
            if (taken.contains(key)) {
                a.addError('This candidate has already applied for this job.');
            }
            taken.add(key); // also catches two copies in the same batch
        }
    }

    public static void closeFilledJobs(List<Application__c> updated,
                                       Map<Id, Application__c> oldMap) {
        Set<Id> jobIds = new Set<Id>();
        for (Application__c a : updated) {
            if (a.Stage__c == 'Hired' && oldMap.get(a.Id).Stage__c != 'Hired') {
                jobIds.add(a.Job_Opening__c);
            }
        }
        if (jobIds.isEmpty()) {
            return;
        }
        List<Job_Opening__c> jobs = new List<Job_Opening__c>();
        for (Id jobId : jobIds) {
            jobs.add(new Job_Opening__c(Id = jobId, Status__c = 'Closed'));
        }
        update jobs;
    }
}
<img width="1523" height="877" alt="image" src="https://github.com/user-attachments/assets/e6b0a929-7fb7-4ef8-a5ce-6d1af96ca276" />
created trigger 12.2 The trigger
File > New > Apex Trigger ApplicationTrigger on Application__c:
trigger ApplicationTrigger on Application__c (before insert, after update) {
    if (Trigger.isBefore && Trigger.isInsert) {
        ApplicationTriggerHandler.blockDuplicates(Trigger.new);
    }
    if (Trigger.isAfter && Trigger.isUpdate) {
        ApplicationTriggerHandler.closeFilledJobs(Trigger.new, Trigger.oldMap);
    }
}
<img width="1440" height="508" alt="image" src="https://github.com/user-attachments/assets/83e39b89-47fa-4079-b108-e738cc331dfe" />
12.3 Test it in the app
Create a second Application for Arjun on QA Engineer: it is blocked with your message.
<img width="1190" height="664" alt="image" src="https://github.com/user-attachments/assets/872ac9b5-9eb5-4bf6-a140-c63e80f5b4dc" />

Move Priya‘s Salesforce Developer application to Hired. The job’s Status becomes Closed.
<img width="1234" height="699" alt="image" src="https://github.com/user-attachments/assets/4c1eb225-ba9b-4b3a-9cc6-96c1ecd47fae" />
<img width="1231" height="605" alt="image" src="https://github.com/user-attachments/assets/e7f78d9a-557b-47f5-aae8-a699af5da37d" />
Bonus challenge
Why does the trigger hold no logic itself, only calls to the handler? And why does closeFilledJobs compare with oldMap? One line each.
To maintain separation of concerns, making the business logic reusable, maintainable, and easier to test.
To ensure the job is closed only when the application stage changes to Hired, avoiding unnecessary DML operations on subsequent updates.

## Day 12 – Apex Triggers and Trigger Handler Pattern

### Client Requirements
- Prevent candidates from applying twice for the same job.
- Automatically close a job opening when a candidate is hired.

### Implementation
- Created ApplicationTriggerHandler Apex class.
- Created ApplicationTrigger on Application__c.
- Implemented duplicate prevention using Sets and composite keys.
- Used Trigger.oldMap to detect stage transitions.
- Ensured bulk-safe processing by keeping SOQL and DML outside loops.

### Testing Results
✅ Duplicate application for Arjun – QA Engineer was blocked.
✅ Priya's Salesforce Developer application was moved to Hired.
✅ Salesforce Developer job status automatically changed to Closed.

### Key Learnings
- Apex Trigger Handler Pattern
- Trigger Context Variables
- Bulkification
- Sets and Maps
- addError() Method
- Governor Limit Optimization



