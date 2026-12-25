# Day 14/30 — Break-Fix Lab: The Bulk Hire

**PermiesIntelli Salesforce 30-Day Challenge**

## 🎯 Objective

Reproduce a bulk-processing bug in the TalentBridge recruitment
application, identify its root cause, implement a bulk-safe Apex
solution and create a regression test to prevent future failures.

## 📋 Business Scenario

TalentBridge needed to mark 150 applications as Hired in a
single transaction.

The existing hiring logic worked for individual records but
contained inefficient database operations that could exceed
Salesforce governor limits during bulk processing.

## 🛠️ Tasks Completed

- Introduced a faulty Apex trigger handler implementation.
- Investigated bulk-processing failures.
- Identified SOQL and DML operations inside loops.
- Restored the bulkified Apex implementation.
- Created a regression test for hiring 150 candidates.
- Resolved a field-access exception during testing.
- Successfully updated 150 applications in one transaction.
- Verified all four Apex test methods passed.

## 🐞 Problem Identification

The faulty implementation executed SOQL queries and DML
statements inside a for loop.

### Faulty Code

```java
for (Application__c a : updated) {

    if (a.Stage__c == 'Hired') {

        Job_Opening__c job = [
            SELECT Id
            FROM Job_Opening__c
            WHERE Id = :a.Job_Opening__c
        ];

        job.Status__c = 'Closed';

        update job;
    }
}
```

### Root Cause

1. SOQL queries inside a loop.
2. DML statements inside a loop.

Processing 150 Hired applications would require 150 SOQL
queries and 150 DML statements inside the handler.

This implementation risks exceeding Salesforce governor
limits and performing unnecessary duplicate updates.

## 📚 Salesforce Governor Limits

| Resource | Synchronous Governor Limit |
|---|---:|
| SOQL Queries | 100 |
| DML Statements | 150 |
| SOQL Rows Retrieved | 50,000 |
| DML Rows Processed | 10,000 |
| CPU Time | 10,000 ms |

## ✅ Solution — Apex Bulkification

Implemented bulkification using Apex collections and
optimized database operations.

- Used Set<Id> to collect unique Job Opening IDs.
- Used oldMap to identify changes to the Hired stage.
- Moved SOQL queries outside loops.
- Retrieved related Job Openings using a single query.
- Updated Job Openings using a single DML statement.
- Prevented duplicate Job Opening updates.
- Skipped already closed Job Openings.

### Bulkified Apex Handler

```java
public static void closeFilledJobs(
    List<Application__c> updated,
    Map<Id, Application__c> oldMap
) {

    Set<Id> jobIds = new Set<Id>();

    for (Application__c a : updated) {

        if (a.Stage__c == 'Hired' &&
            oldMap.get(a.Id).Stage__c != 'Hired' &&
            a.Job_Opening__c != null) {

            jobIds.add(a.Job_Opening__c);
        }
    }

    if (jobIds.isEmpty()) {
        return;
    }

    List<Job_Opening__c> jobs = [
        SELECT Id, Status__c
        FROM Job_Opening__c
        WHERE Id IN :jobIds
        AND Status__c != 'Closed'
    ];

    for (Job_Opening__c job : jobs) {
        job.Status__c = 'Closed';
    }

    if (!jobs.isEmpty()) {
        update jobs;
    }
}
```

## 🧪 Regression Testing

Created a new regression test method in ApplicationTriggerTest.

### Test Method

`hiring150AtOnceClosesTheJob()`

### Test Scenario

1. Retrieve the Job Opening created using @TestSetup.
2. Create 150 candidates.
3. Create 150 applications associated with the same job.
4. Prepare all 150 applications for hiring.
5. Perform a single bulk update.
6. Verify that the Job Opening status changes to Closed.

### Regression Test Code

```java
@IsTest
static void hiring150AtOnceClosesTheJob() {

    Job_Opening__c job = [
        SELECT Id, Status__c
        FROM Job_Opening__c
        LIMIT 1
    ];

    List<Candidate__c> people =
        new List<Candidate__c>();

    for (Integer i = 0; i < 150; i++) {

        people.add(new Candidate__c(
            Name = 'Hire Test ' + i,
            Email__c = 'hire' + i + '@example.com',
            TotalExperience__c = 2
        ));
    }

    insert people;

    List<Application__c> apps =
        new List<Application__c>();

    for (Candidate__c c : people) {

        apps.add(new Application__c(
            Job_Opening__c = job.Id,
            Candidate__c = c.Id
        ));
    }

    insert apps;

    List<Application__c> appsToUpdate =
        new List<Application__c>();

    for (Application__c a : apps) {

        appsToUpdate.add(new Application__c(
            Id = a.Id,
            Stage__c = 'Hired'
        ));
    }

    Assert.areEqual(
        150,
        appsToUpdate.size()
    );

    Test.startTest();

    update appsToUpdate;

    Test.stopTest();

    Job_Opening__c updatedJob = [
        SELECT Status__c
        FROM Job_Opening__c
        WHERE Id = :job.Id
    ];

    Assert.areEqual(
        'Closed',
        updatedJob.Status__c,
        'Hiring 150 candidates should close the job'
    );
}
```

## 🔍 Why Day 13 Tests Missed the Bug

My Day 13 test class contained three test methods.

| Test Method | Scenario |
|---|---|
| blocksASecondApplicationForTheSameJob() | Duplicate prevention |
| hiringClosesTheJob() | Single application update |
| handles200ApplicationsAtOnce() | Bulk insertion |

Although I had already tested 200 applications, the existing
bulk test covered insertion.

The hiring functionality required bulk update testing.

The new regression test addresses this gap by updating
150 applications to Hired in a single transaction.

## ⚠️ Additional Challenge Encountered

During regression testing, I encountered a DML exception
related to inaccessible fields.

```text
System.DmlException: Operation failed due to fields being inaccessible...
```

### Resolution

Created a separate list of Application records containing
only the fields required for the update.

```java
List<Application__c> appsToUpdate =
    new List<Application__c>();

for (Application__c a : apps) {

    appsToUpdate.add(new Application__c(
        Id = a.Id,
        Stage__c = 'Hired'
    ));
}

update appsToUpdate;
```

After this change, all four test methods passed successfully.

## ⚡ Bulk Execution

Executed the following code through Execute Anonymous.

```java
List<Application__c> apps = [
    SELECT Id
    FROM Application__c
    WHERE Candidate__r.Name LIKE 'Load Test%'
];

Assert.areEqual(150, apps.size());

for (Application__c a : apps) {
    a.Stage__c = 'Hired';
}

update apps;

System.debug(
    'Applications Updated: ' + apps.size()
);

System.debug(
    'SOQL Queries Used: ' + Limits.getQueries()
);

System.debug(
    'DML Statements Used: ' + Limits.getDmlStatements()
);
```

## 📊 Actual Execution Results

```text
Applications Updated: 150
SOQL Queries Used: 2
DML Statements Used: 2
```

| Metric | Actual Result | Governor Limit |
|---|---:|---:|
| Applications Updated | 150 | — |
| SOQL Queries Used | 2 | 100 |
| DML Statements Used | 2 | 150 |

### Performance Comparison

| Feature | Before Bulkification | After Bulkification |
|---|---|---|
| Handler SOQL queries required | 150 | 1 |
| Handler DML statements required | 150 | 1 |
| SOQL inside loops | Yes | No |
| DML inside loops | Yes | No |
| Duplicate job updates | Possible | Prevented |
| Bulk processing | Governor-limit risk | Successful |

The complete execution used two SOQL queries and two DML
statements, including the application retrieval and update.

## ✅ Final Test Results

| Test Method | Result |
|---|---|
| blocksASecondApplicationForTheSameJob() | ✅ Passed |
| hiringClosesTheJob() | ✅ Passed |
| handles200ApplicationsAtOnce() | ✅ Passed |
| hiring150AtOnceClosesTheJob() | ✅ Passed |

| Test Summary | Result |
|---|---:|
| Total Tests | 4 |
| Passed | 4 |
| Failed | 0 |
| Success Rate | 100% |

## 📈 Code Coverage

| Apex Component | Coverage |
|---|---:|
| ApplicationTrigger | 100% |
| ApplicationTriggerHandler | 96% |
| Overall Org Coverage | 39% |

## 📝 Bonus Challenge — Incident Report

**Incident:** TalentBridge's bulk hiring workflow encountered
a failure while testing 150 application updates.

**Root Cause:** The faulty implementation contained SOQL
and DML operations inside a loop, creating governor-limit
risks. Regression testing also exposed a field-access issue.

**Resolution and Prevention:** Restored bulkified Apex logic,
restricted updates to the required fields and introduced a
150-record regression test.

## 💡 Key Learnings

- Avoid SOQL queries inside loops.
- Avoid DML statements inside loops.
- Use Apex collections for efficient record processing.
- Use Set to eliminate duplicate IDs.
- Use Trigger.oldMap to detect field changes.
- Understand Salesforce governor limits.
- Test bulk insert and bulk update scenarios separately.
- Use Test.startTest() and Test.stopTest() effectively.
- Use debug logs to investigate execution failures.
- Update only the required fields.
- High code coverage alone does not guarantee scalable code.
- Regression testing helps prevent previously fixed bugs
  from returning.

## 🧰 Tools and Technologies Used

- Salesforce Developer Edition
- Salesforce Developer Console
- Apex Triggers
- Apex Trigger Handlers
- Apex Test Classes
- SOQL
- DML
- Apex Collections
- Execute Anonymous
- Debug Logs
- Salesforce Tooling API


## 🏆 Outcome

- Successfully processed 150 applications in one transaction.
- Used only 2 SOQL queries and 2 DML statements.
- Achieved 100% ApplicationTrigger coverage.
- Achieved 96% ApplicationTriggerHandler coverage.
- Successfully passed all four test methods.
- Improved the scalability and reliability of TalentBridge.

## 🌟 Biggest Takeaway

My Apex test handled 200 application inserts successfully,
but bulk hiring exposed a testing gap.

This challenge taught me the importance of testing realistic
business scenarios, understanding governor limits and
writing scalable Apex code.


#PermiesIntelliSF30
<img width="766" height="571" alt="image" src="https://github.com/user-attachments/assets/f0621c82-cf03-4923-b65e-148f9bef24d8" />
<img width="563" height="690" alt="image" src="https://github.com/user-attachments/assets/bf7ea862-2a9c-4658-9a41-fc1fcf3bba1b" />
<img width="1656" height="883" alt="image" src="https://github.com/user-attachments/assets/716b0db1-5c63-4c54-99f8-732d654e6fa2" />
<img width="512" height="194" alt="image" src="https://github.com/user-attachments/assets/cc80e361-0a9f-449b-a0f7-60eb37bf98d3" />
<img width="1884" height="333" alt="image" src="https://github.com/user-attachments/assets/3490a0fe-d1c7-4bdb-a9e1-046f5e823ff0" />



