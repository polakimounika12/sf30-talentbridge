Client brief: “Give every candidate a profile score so recruiters call the most complete profiles first.” Scoring later may call other systems and take time, so it should not run while the recruiter waits. Today you move it to a Queueable job.
<img width="1587" height="710" alt="image" src="https://github.com/user-attachments/assets/f243f61b-4bc7-4524-89b9-c51ccbcb1a92" />
On Candidate add Profile Score (Number, 3 digits, 0 decimals).
public with sharing class CandidateScoringJob implements Queueable {
    private final Set<Id> candidateIds;

    public CandidateScoringJob(Set<Id> candidateIds) {
        this.candidateIds = candidateIds;
    }

    public void execute(QueueableContext context) {
        List<Candidate__c> people = [SELECT Id, Email__c, Phone__c, Total_Experience__c,
                                     (SELECT Id FROM Applications__r LIMIT 1)
                                     FROM Candidate__c WHERE Id IN :candidateIds];
        for (Candidate__c c : people) {
            Integer score = 0;
            if (String.isNotBlank(c.Email__c)) {
                score += 25;
            }
            if (String.isNotBlank(c.Phone__c)) {
                score += 25;
            }
            if (c.Total_Experience__c != null && c.Total_Experience__c > 0) {
                score += 25;
            }
            if (!c.Applications__r.isEmpty()) {
                score += 25;
            }
            c.Profile_Score__c = score;
        }
        update people;
    }
}
Set<Id> everyone = new Map<Id, Candidate__c>([SELECT Id FROM Candidate__c]).keySet();
Id jobId = System.enqueueJob(new CandidateScoringJob(everyone));
System.debug('Queued job ' + jobId);
<img width="841" height="129" alt="image" src="https://github.com/user-attachments/assets/77c0b2f5-f99e-4668-bee2-7b0bbd28e76a" />
<img width="1602" height="411" alt="image" src="https://github.com/user-attachments/assets/65554d05-66be-4612-82c4-36eebd258ea2" />
<img width="1184" height="737" alt="image" src="https://github.com/user-attachments/assets/96740e59-9f6d-4df5-a42e-716545a55619" />
<img width="1900" height="885" alt="image" src="https://github.com/user-attachments/assets/41eb2472-ac74-4701-86b8-1f3f62fae5a5" />
SELECT Id, Name, Email__c, Phone__c,
Total_Experience__c, Profile_Score__c
FROM Candidate__c
ORDER BY Profile_Score__c DESC
LIMIT 50
<img width="1244" height="641" alt="image" src="https://github.com/user-attachments/assets/d4ec92cb-c81c-4ca0-8611-544f34fa793b" />
Bonus Challenge
Question 1: Why does the trigger run only after insert and not after update?
Your Queueable Apex class contains this statement:
update people;
If your trigger also ran after every update, the following sequence could occur.
New Candidate Created
         ↓
CandidateTrigger executes
         ↓
Queueable Job starts
         ↓
Profile Score calculated
         ↓
Candidate record updated
         ↓
After Update Trigger executes
         ↓
Another Queueable Job starts
         ↓
Candidate updated again
         ↓
Repeated execution
This is called recursive execution, which can cause repeated background jobs and consume Salesforce governor limits.
Bonus answer in two lines
- The trigger runs only after insert to prevent recursive execution when the Queueable job updates candidate scores.
- If it also ran after every update, the job's own update would enqueue another job repeatedly, consuming Salesforce resources and potentially exceeding limits.
One limitation of the PDF's approach is that future changes to candidate details or applications will not automatically recalculate scores.
## Day 18/30 — Work in the Background

### 🎯 Objective
Automatically calculate candidate profile scores using Queueable
Apex without making users wait for background processing.

### 🛠️ What I Built

- Created a Profile Score custom field on Candidate.
- Developed the CandidateScoringJob Queueable Apex class.
- Executed and monitored background jobs using Apex Jobs.
- Created CandidateTrigger to automatically score new candidates.
- Created CandidateScoringJobTest to verify scoring functionality.

### 📊 Scoring Criteria

| Condition | Points |
|-----------|--------|
| Email available | 25 |
| Phone available | 25 |
| Experience greater than zero | 25 |
| At least one application | 25 |
| Maximum Score | 100 |

### ⚠️ Challenge and Solution

Challenge: Verifying asynchronous Apex execution and preventing
recursive trigger execution.

Solution: Used Test.startTest() and Test.stopTest() to verify
background processing and restricted the trigger to after insert.

### 🧪 Test Results

| Component | Result |
|-----------|--------|
| CandidateScoringJob | 94% coverage |
| CandidateTrigger | 100% coverage |
| Tests Passed | 1 |
| Failures | 0 |

### 🏆 Bonus Challenge

The trigger runs only after insert to prevent recursive execution.
If it ran after every update, the Queueable job's own update would
repeatedly enqueue new jobs and potentially exceed Salesforce limits.

### 💡 Key Learnings

- Asynchronous Apex and Queueable Interface
- System.enqueueJob()
- Apex Job Monitoring
- Trigger Recursion Prevention
- Test.startTest() and Test.stopTest()
- Apex Code Coverage

### 🚀 Next
Day 19 — Continuing my Salesforce learning journey!






