Today’s client brief
Incident: over the weekend an admin “cleaned up” the Recruiting Setting and left Stale After Days empty. On Monday nothing is flagged and nobody saw an error. Background jobs fail quietly. Today you learn where to look, fix the cause, and make sure a failure is noticed next time
Edit the Default Recruiting Setting and clear Stale After Days. Save.
<img width="1531" height="272" alt="image" src="https://github.com/user-attachments/assets/1b4722ba-b913-4586-9832-0f4fe0c77f10" />
<img width="1467" height="416" alt="image" src="https://github.com/user-attachments/assets/6df6c370-6b0a-4304-8124-5595361e7f64" 
<img width="1508" height="523" alt="image" src="https://github.com/user-attachments/assets/a90cc2fb-4b6e-40f1-a776-6a8c86fad157" />
<img width="1611" height="688" alt="image" src="https://github.com/user-attachments/assets/a94be8b1-52b5-46d7-9df8-e7e9cc8699c5" />
21.2 Fix the cause
First Setup > Scheduled Jobs: delete “Nightly stale check”. Salesforce will not save a scheduled class, or any class it uses, while the job is scheduled.
Delete the scheduled job temporarily
Before modifying your Apex classes:
1. Go to Setup → Scheduled Jobs.
2. Find Nightly stale check.
3. Click Delete.
4. Confirm the deletion.
We are only deleting the schedule, not the Apex class. We will schedule it again after fixing the code.
In RecruitingSettings, treat an empty number like a missing record. Metadata records are read-only (“Record is read-only”), so build a new one as the body of current():
In RecruitingSettings, treat an empty number like a missing record. Metadata records are read-only (“Record is read-only”), so build a new one as the body of current():
if (cached == null) {
    Recruiting_Setting__mdt s = Recruiting_Setting__mdt.getInstance('Default');
    cached = new Recruiting_Setting__mdt(Max_Active_Applications__c = s?.Max_Active_Applications__c ?? 3,
                                         Stale_After_Days__c = s?.Stale_After_Days__c ?? 14);
}
return cached;
Run the batch again. It now completes.
21.3 Notice failures next time
Change finish to read the job’s result and log failures:
public void finish(Database.BatchableContext context) {
    AsyncApexJob job = [SELECT Status, NumberOfErrors, ExtendedStatus
                        FROM AsyncApexJob WHERE Id = :context.getJobId()];
    if (job.NumberOfErrors > 0) {
        insert new Error_Log__c(Source__c = 'StaleApplicationBatch', Severity__c = 'ERROR',
            Message__c = job.NumberOfErrors + ' failed batch(es): ' + job.ExtendedStatus);
    }
}
finish runs only if start succeeds: it catches failed batches; step 2 protects start. Save, then schedule the nightly job again (Day 19).
<img width="695" height="192" alt="image" src="https://github.com/user-attachments/assets/df827761-6a39-4b3f-9b62-608537002bef" />

public class RecruitingSettings {

    private static Recruiting_Setting__mdt cached;

    public static Recruiting_Setting__mdt current() {

        if (cached == null) {

            Recruiting_Setting__mdt s =
                Recruiting_Setting__mdt.getInstance('Default');

            cached = new Recruiting_Setting__mdt(
                Max_Active_Applications__c =
                    s?.Max_Active_Applications__c ?? 3,

                Stale_After_Days__c =
                    s?.Stale_After_Days__c ?? 14
            );
        }

        return cached;
    }
}

<img width="1563" height="396" alt="image" src="https://github.com/user-attachments/assets/aee52346-a0ba-4709-bb9a-12cb8b0f28d1" />
21.3 Notice failures next time
Change finish to read the job’s result and log failures:
public void finish(Database.BatchableContext context) {
    AsyncApexJob job = [SELECT Status, NumberOfErrors, ExtendedStatus
                        FROM AsyncApexJob WHERE Id = :context.getJobId()];
    if (job.NumberOfErrors > 0) {
        insert new Error_Log__c(Source__c = 'StaleApplicationBatch', Severity__c = 'ERROR',
            Message__c = job.NumberOfErrors + ' failed batch(es): ' + job.ExtendedStatus);
    }
}
finish runs only if start succeeds: it catches failed batches; step 2 protects start. Save, then schedule the nightly job again (Day 19).

<img width="881" height="739" alt="image" src="https://github.com/user-attachments/assets/5fabaeb2-abb8-4926-aea7-7e8ddcef875b" />

<img width="1540" height="403" alt="image" src="https://github.com/user-attachments/assets/dd8a7d93-0286-4b98-8c89-da9d7d13d817" />
System.schedule(
    'Nightly stale check',
    '0 0 0 * * ?',
    new StaleApplicationBatch()
);

<img width="1535" height="278" alt="image" src="https://github.com/user-attachments/assets/93e88ecf-4040-406b-aa9f-1f06eb134096" />


<img width="1587" height="218" alt="image" src="https://github.com/user-attachments/assets/9993736c-8764-41ec-8308-67110e25f615" />
## Day 21/30 – Break-Fix Lab: The Job That Never Ran

### Objective
Learn how to debug failed background jobs, handle null values in Custom Metadata and implement error logging in Batch Apex.

### What I Implemented
- Reproduced the batch failure by clearing the Stale After Days field in Recruiting Setting.
- Monitored the failed batch using Apex Jobs.
- Identified and resolved the null pointer exception.
- Used the safe navigation (`?.`) and null coalescing (`??`) operators.
- Configured default values of 3 for Max Active Applications and 14 for Stale After Days.
- Implemented error logging in the `finish()` method using AsyncApexJob.
- Rescheduled the Nightly stale check job.

### Challenges Faced and Solutions

**Challenge 1: Attempt to de-reference a null object**

The batch failed because Stale After Days was empty.

**Solution:** Updated the RecruitingSettings class to provide default values whenever metadata values are null.

**Challenge 2: Schedulable class has jobs pending or in progress**

Salesforce prevented me from saving the Apex class because a scheduled job was active.

**Solution:** Deleted the scheduled job, updated the Apex code and rescheduled the job after completing the changes.

**Challenge 3: Background job failures were not logged**

There was no custom error logging mechanism to track failed batches.

**Solution:** Implemented error logging using AsyncApexJob and Error_Log__c in the finish() method.

### Key Learnings
- Monitoring Apex Jobs and Scheduled Jobs.
- Handling null values using defensive programming.
- Understanding safe navigation and null coalescing operators.
- Understanding the Batch Apex lifecycle: start(), execute() and finish().
- Tracking asynchronous job failures using AsyncApexJob.
- Managing scheduled Apex jobs.

### Incident Report – TalentBridge
- The nightly batch failed because the Stale After Days setting was empty.
- Nobody noticed the failure because custom error logging was missing.
- Added default configuration values and batch error logging




