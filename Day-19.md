On Application add a Checkbox Is Stale (Is_Stale__c)
<img width="720" height="87" alt="Screenshot 2026-12-30 213219" src="https://github.com/user-attachments/assets/6164cc8c-dfe5-48ec-b141-e3613f8a78ad" />
19.2 One class, batch and schedule
public with sharing class StaleApplicationBatch
        implements Database.Batchable<SObject>, Schedulable {

    public Database.QueryLocator start(Database.BatchableContext context) {
        Integer days = RecruitingSettings.current().Stale_After_Days__c.intValue();
        Datetime cutoff = Datetime.now().addDays(-days);
        return Database.getQueryLocator([
            SELECT Id FROM Application__c
            WHERE Stage__c NOT IN ('Hired', 'Rejected')
            AND Is_Stale__c = false AND LastModifiedDate <= :cutoff]);
    }

    public void execute(Database.BatchableContext context, List<Application__c> scope) {
        for (Application__c a : scope) {
            a.Is_Stale__c = true;
        }
        update scope;
    }

    public void finish(Database.BatchableContext context) {
        System.debug('Stale application check finished');
    }

    public void execute(SchedulableContext context) {
        Database.executeBatch(new StaleApplicationBatch(), 200);
    }
}
19.3 Run it now, then every night
Your applications are new, so set the Default setting’s Stale After Days to 0 for the test. Then run Database.executeBatch(new StaleApplicationBatch(), 200);
<img width="727" height="70" alt="image" src="https://github.com/user-attachments/assets/5bd38370-ebb1-49e0-9406-6330b65ac753" />
Setup > Apex Jobs: see the batches complete. Active applications now have Is Stale ticked.
<img width="1557" height="450" alt="image" src="https://github.com/user-attachments/assets/b705a9c1-3f45-48f5-af40-043945d582de" />
<img width="1248" height="670" alt="image" src="https://github.com/user-attachments/assets/c3f3748f-81c7-4406-99e3-ba18df6481e2" />

Set Stale After Days back to 14, then schedule it for 2 AM:
System.schedule('Nightly stale check', '0 0 2 * * ?', new StaleApplicationBatch());
<img width="939" height="544" alt="image" src="https://github.com/user-attachments/assets/651e0c71-1a6a-4650-9e44-81278336a757" />
System.schedule('Nightly stale check', '0 0 2 * * ?', new StaleApplicationBatch());
<img width="1895" height="322" alt="image" src="https://github.com/user-attachments/assets/92991ffb-ca38-41b0-922b-1ffff3e3a8bc" />

Setup > Scheduled Jobs: your job and its next run time.
Bonus challenge
Read the cron expression 0 0 2 * * ? field by field. Then write the one for “every weekday at 7 AM”.
<img width="1604" height="326" alt="image" src="https://github.com/user-attachments/assets/ffd9e4bc-2cf4-4913-a520-405562f580e7" />
## Day 19/30 — The Night Shift

### 🎯 Objective
Automatically flag active applications that have not been updated
for 14 days using Batch Apex and Scheduled Apex.

### 🛠️ What I Built

- Created the Is Stale checkbox on the Application object.
- Developed StaleApplicationBatch using Batch Apex and Scheduled Apex.
- Used Custom Metadata to configure the stale application threshold.
- Prepared a nightly schedule to run the batch at 2 AM.

### ⚠️ Problem I Faced

The Is Stale checkbox remained unchecked even after running
the batch job.

### 🔍 How I Fixed It

I used debug logs to verify the Custom Metadata value and found
that Stale After Days was set to 14. I temporarily changed it
to 0, verified four eligible applications and reran the batch.
The Is Stale checkbox was successfully updated.

### 🏆 Bonus Challenge

Cron Expression: 0 0 2 * * ?

- Seconds: 0
- Minutes: 0
- Hours: 2 AM
- Day of Month: * (Every day)
- Month: * (Every month)
- Day of Week: ? (No specific weekday)

Every weekday at 7 AM: 0 0 7 ? * MON-FRI

### 💡 Key Learning

Batch Apex processes large volumes of records efficiently,
while Scheduled Apex automates recurring tasks.

### 🚀 Next
Day 20 — Continuing my Salesforce learning journey!









