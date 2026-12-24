# Day 13/30 – Prove It Works with Apex Test Classes

**TalentBridge · PermiesIntelli Salesforce 30-Day Challenge**

On [Day 12](../Day-12/README.md), I tested two recruitment rules manually. Today I automated those checks in `ApplicationTriggerTest` and added a 200-record bulk test. **All three tests passed.**

## 13.1 – Apex test class and shared data

I used `@TestSetup` to create a candidate, an open job and one application linking them. Each test starts with the same data, so hiring the candidate in one test won't change the starting job status in another.

### ApplicationTriggerTest.cls

The following example combines the setup and corrected hiring test with reconstructed duplicate and bulk tests.

```apex
@IsTest
private class ApplicationTriggerTest {
    @TestSetup
    static void makeData() {
        Account client = new Account(Name = 'Test Client');
        insert client;

        Job_Opening__c job = new Job_Opening__c(
            Name = 'Test Job', Client__c = client.Id,
            Status__c = 'Open', Min_Experience__c = 1
        );
        insert job;

        Candidate__c cand = new Candidate__c(
            Name = 'Test Candidate', Email__c = 'test@example.com',
            TotalExperience__c = 2
        );
        insert cand;
        insert new Application__c(Job_Opening__c = job.Id, Candidate__c = cand.Id);
    }

    @IsTest
    static void blocksASecondApplicationForTheSameJob() {
        Application__c first = [
            SELECT Job_Opening__c, Candidate__c FROM Application__c LIMIT 1
        ];
        Application__c again = new Application__c(
            Job_Opening__c = first.Job_Opening__c,
            Candidate__c = first.Candidate__c
        );

        Test.startTest();
        Database.SaveResult result = Database.insert(again, false);
        Test.stopTest();

        Assert.isFalse(result.isSuccess(), 'A duplicate must be blocked');
        Assert.isTrue(result.getErrors()[0].getMessage().contains('already applied'));
    }

    @IsTest
    static void hiringClosesTheJob() {
        Application__c app = [
            SELECT Id, Job_Opening__c FROM Application__c LIMIT 1
        ];

        Test.startTest();
        update new Application__c(Id = app.Id, Stage__c = 'Hired');
        Test.stopTest();

        Job_Opening__c job = [
            SELECT Status__c FROM Job_Opening__c WHERE Id = :app.Job_Opening__c
        ];
        Assert.areEqual('Closed', job.Status__c);
    }

    @IsTest
    static void handles200ApplicationsAtOnce() {
        Id jobId = [SELECT Id FROM Job_Opening__c LIMIT 1].Id;
        List<Candidate__c> people = new List<Candidate__c>();
        for (Integer i = 0; i < 200; i++) {
            people.add(new Candidate__c(
                Name = 'Candidate ' + i,
                Email__c = 'candidate' + i + '@example.com',
                TotalExperience__c = 2
            ));
        }
        insert people;

        List<Application__c> applications = new List<Application__c>();
        for (Candidate__c c : people) {
            applications.add(new Application__c(
                Job_Opening__c = jobId, Candidate__c = c.Id
            ));
        }

        Test.startTest();
        insert applications;
        Test.stopTest();

        Integer total = [SELECT COUNT() FROM Application__c WHERE Job_Opening__c = :jobId];
        Assert.areEqual(201, total, 'Expected one setup record and 200 new applications');
    }
}
```

### 📸 Screenshot 1 – Test class, shared data and initial coverage

<!-- Paste screenshot 1 here -->

## 13.2 – What each test should prove

| Scenario | Action | Expected result |
| --- | --- | --- |
| Duplicate application | Insert a second application for the same candidate and job. | The insert fails with “This candidate has already applied for this job.” |
| Hiring | Change the existing application’s stage to `Hired`, then query the related job again. | The job status changes from `Open` to `Closed`. |
| Bulk insert | Insert 200 applications for distinct new candidates in one DML statement. | The job has 201 applications, including the one from setup. |

For the duplicate test, checking the error message matters. An unrelated validation error could also block the insert and make a test that only checks for failure pass.

## 13.3 – Run the tests and review coverage

In Salesforce Developer Console, choose **Test → New Run**, select the test class and click **Run**. Review each method in the **Tests** tab and record coverage for both `ApplicationTrigger` and `ApplicationTriggerHandler`.

### 📸 Screenshot 2 – All three methods selected in Developer Console

<!-- Paste screenshot 2 here -->

### Debugging the hiring test

The first four runs each showed one failure. Trigger coverage was 75% and handler coverage was 54%.

### 📸 Screenshot 3 – Earlier runs with one failure out of three

<!-- Paste screenshot 3 here -->

The earlier test set the stage to `Offered`. An offer should leave the job open, so that setup didn't match the assertion expecting `Closed`.

### 📸 Screenshot 4 – Original hiring test using Offered

<!-- Paste screenshot 4 here -->

### The correction

```apex
update new Application__c(Id = app.Id, Stage__c = 'Hired');
```

The existing ID tells Salesforce which application to update. The fresh Apex object sends only the ID and stage. I kept the job ID on the original `app` variable so I could query the job after the trigger ran and check its saved status.

## 13.4 – Final results

The 8:11:40 PM run showed **3 tests, 0 failures**. The earlier runs each showed one failure.

| Component | Earlier coverage | Latest coverage | Lines covered |
| --- | ---: | ---: | ---: |
| `ApplicationTrigger` | 75% | 100% | 4/4 |
| `ApplicationTriggerHandler` | 54% | 95% | 23/24 |

The console also showed 36% overall coverage across the org, including other Apex classes and triggers.

### 📸 Screenshot 5 – Three passing tests and final code coverage

<!-- Paste screenshot 5 here -->

## Bonus challenge – Can the test catch a broken rule?

In a practice org, temporarily change the handler’s hiring condition from `Hired` to `Offered`. Run the tests again. The hiring assertion should report **Expected: Closed, Actual: Open**. Restore `Hired` and rerun the suite.

Keep the test unchanged throughout. This checks whether the assertion catches a change to the business rule.

## Key takeaway

Coverage tells me which lines ran. Assertions tell me whether a duplicate was rejected for the right reason, the related job closed and every valid application was saved.
