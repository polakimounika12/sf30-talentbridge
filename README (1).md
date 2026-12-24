# Day 12 – Salesforce Apex Triggers and the Handler Pattern

## Client brief

1. Prevent a candidate from applying twice for the same job.
2. Automatically close the job opening when a candidate is hired.

A validation rule can't query other applications to find a matching candidate and job. I used an Apex trigger on `Application__c` and put both business rules in a handler class.

## 12.1 – Apex handler class

**`ApplicationTriggerHandler.cls`**

```apex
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
```

![ApplicationTriggerHandler class in the Salesforce Developer Console](https://github.com/user-attachments/assets/e6b0a929-7fb7-4ef8-a5ce-6d1af96ca276)

### How the handler processes a batch

- **Duplicate prevention** – `blockDuplicates` runs one SOQL query for all incoming candidates. It stores each candidate and job ID pair in a set, adding incoming pairs as it goes so it also catches duplicates within the same batch.
- **Job closure** – `closeFilledJobs` collects unique job IDs for applications that move to `Hired`. It updates all affected jobs in one DML statement and skips the update when the set is empty.

## 12.2 – Apex trigger

**`ApplicationTrigger.trigger`**

```apex
trigger ApplicationTrigger on Application__c (before insert, after update) {
    if (Trigger.isBefore && Trigger.isInsert) {
        ApplicationTriggerHandler.blockDuplicates(Trigger.new);
    }
    if (Trigger.isAfter && Trigger.isUpdate) {
        ApplicationTriggerHandler.closeFilledJobs(Trigger.new, Trigger.oldMap);
    }
}
```

![ApplicationTrigger on Application__c in the Salesforce Developer Console](https://github.com/user-attachments/assets/83e39b89-47fa-4079-b108-e738cc331dfe)

## 12.3 – Manual testing in Salesforce

### Test 1 – Block a duplicate application

I tried to create a second application for **Arjun** for the **QA Engineer** opening. Salesforce blocked the save and displayed the expected message.

> This candidate has already applied for this job.

![Duplicate application error for Arjun and the QA Engineer opening](https://github.com/user-attachments/assets/872ac9b5-9eb5-4bf6-a140-c63e80f5b4dc)

### Test 2 – Close a job after a hire

I changed the stage of **Priya's Salesforce Developer application** to **Hired** and saved the record.

![Priya's Salesforce Developer application at the Hired stage](https://github.com/user-attachments/assets/4c1eb225-ba9b-4b3a-9cc6-96c1ecd47fae)

I opened the related **Salesforce Developer** job and confirmed that its status had automatically changed to **Closed**.

![Salesforce Developer job opening with Closed status](https://github.com/user-attachments/assets/e7f78d9a-557b-47f5-aae8-a699af5da37d)

## Bonus challenge

**Why does the trigger only call the handler?**

The trigger routes each event to the handler, keeping the business logic in one place where it's easier to test and maintain.

**Why does `closeFilledJobs` compare the new stage with `Trigger.oldMap`?**

It detects the transition to `Hired` so later edits to an already hired application don't trigger another job update.

## Scope and limitations

The trigger checks duplicates only on insert and closes jobs only on update. Changing the candidate or job on an existing application bypasses the duplicate check, and creating an application directly at `Hired` won't close the job.

Because the handler uses `with sharing`, its query can miss applications the current user can't see. Concurrent inserts can also pass the check. A unique field populated with the candidate and job IDs before insert and update would enforce uniqueness at the database level.
