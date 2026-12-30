Today’s client brief
Client brief: “When something fails, users see a red technical error and call us. We want a clear message for the user, and a record of what really happened for you.” Today you add an Error Log object, a Logger class, and a stage service that fails politely
created 3 apex classes
public class ApplicationException extends Exception {}
public without sharing class Logger {
    public static void error(String source, Exception e) {
        insert new Error_Log__c(
            Source__c = source,
            Severity__c = 'ERROR',
            Message__c = e.getTypeName() + ': ' + e.getMessage() + '\n' + e.getStackTraceString());
    }
}
public with sharing class StageService {
    public static final Set<String> STAGES = new Set<String>{
        'Applied', 'Screening', 'Interview', 'Offered', 'Hired', 'Rejected'};

    public static Integer moveAll(Set<Id> applicationIds, String stage) {
        if (!STAGES.contains(stage)) {
            throw new ApplicationException('Unknown stage: ' + stage);
        }
        List<Application__c> apps = new List<Application__c>();
        for (Id appId : applicationIds) {
            apps.add(new Application__c(Id = appId, Stage__c = stage));
        }
        try {
            update apps;
            return apps.size();
        } catch (DmlException e) {
            Logger.error('StageService.moveAll', e);
            return 0;
        }
    }
}
<img width="691" height="179" alt="image" src="https://github.com/user-attachments/assets/2e759b0d-9b1e-47d1-8459-08a7498d314e" />
<img width="1798" height="813" alt="image" src="https://github.com/user-attachments/assets/6adc4cfd-97f5-49da-b5f0-43005ef15c1f" />

<img width="1537" height="731" alt="image" src="https://github.com/user-attachments/assets/1a833ad6-3459-408c-b95a-a21123aa8c5d" />
<img width="590" height="172" alt="image" src="https://github.com/user-attachments/assets/aea34b2f-b063-456d-8aab-fc0a562ea147" />
<img width="1401" height="781" alt="image" src="https://github.com/user-attachments/assets/3062250e-e5bb-4002-ba28-587f6a66e772" />
## Day 16/30 — Apex Exception Handling and Error Logging

### 🎯 Objective
Implement a centralized error logging mechanism in TalentBridge
to handle unexpected failures, validate application stages, and
store error details for future debugging.

### 🛠️ What I Built

- Created a custom Error Log object (Error_Log__c).
- Created custom fields to capture error details.
- Developed three reusable Apex classes.
- Implemented custom exception handling.
- Implemented bulk application stage updates.
- Tested failure scenarios using Execute Anonymous.

### 📋 Error Log Custom Object

| Field Label | API Name | Purpose |
|-------------|----------|---------|
| Error Log Number | Name | Unique auto-generated log number |
| Source | Source__c | Identifies where the error occurred |
| Severity | Severity__c | Stores the error severity |
| Message | Message__c | Stores exception details and stack trace |

### 💻 Apex Classes Created

| Apex Class | Purpose |
|------------|---------|
| ApplicationException | Handles invalid application stages |
| Logger | Stores exception details in Error Log records |
| StageService | Validates and updates application stages in bulk |

### 🔹 Valid Application Stages

- Applied
- Screening
- Interview
- Offered
- Hired
- Rejected

### 🧪 Failure Scenarios

#### Test 1: Invalid Application Stage

Passed 'Interviewing' instead of 'Interview' to the
StageService.moveAll() method.

Expected Output:
`Unknown stage: Interviewing`

Concepts:
- Custom Exceptions
- Input Validation
- Try-Catch Blocks

#### Test 2: Updating a Deleted Application

Deleted a Load Test application and attempted to update
its stage using the deleted record ID.

Expected Return Value:
`Records Updated: 0`

Verified Error Log:

| Field | Result |
|-------|--------|
| Error Log Number | LOG-00001 |
| Source | StageService.moveAll |
| Severity | ERROR |
| Exception | System.DmlException |
| Error | ENTITY_IS_DELETED |

Successfully verified that the exception was captured and
stored in the Error Log custom object.

### ⚠️ Challenges Faced and How I Fixed Them

#### Challenge 1: Invalid ID Value for SObject Type

While testing the deleted application scenario, I encountered:

`System.TypeException: Invalid id value for this SObject type`

I had accidentally used a Candidate record ID instead of
an Application record ID.

Solution:

I used the getSObjectType() method to identify the object
associated with the record ID.

The debug output showed:

`Object Name: Candidate__c`

I then copied the correct Application record ID, deleted the
Load Test application, and executed the test again.

The expected DML exception was successfully captured.

#### Challenge 2: Unexpected Token SELECT

I encountered an "Unexpected token SELECT" error while
executing a standalone SOQL query in Execute Anonymous.

Solution:

I learned to execute standalone SOQL queries in Query Editor
and use SOQL within square brackets in Apex assignments
when working with Execute Anonymous.

#### Challenge 3: Error Logs Missing from App Launcher

I was unable to locate the Error Logs custom object
in the App Launcher.

Solution:

I learned how custom object tabs control navigation and
accessed the Error Log record to verify the stored exception.

### 🏆 Bonus Challenge

- Logger uses `without sharing` to keep error logging independent
  of the running user's record-level sharing restrictions.
- The log survives because the exception is handled and the
  transaction commits. An unhandled rethrown exception would
  roll back the transaction, including the Error Log record.

### 📚 Concepts Learned

- Custom Apex Exceptions
- Try-Catch Exception Handling
- DmlException
- Centralized Error Logging
- Transaction Management and Rollback
- Bulkification
- Stack Trace Analysis
- getSObjectType()
- Execute Anonymous and Query Editor
- Custom Object Tabs

### 💡 Key Takeaways

- Always validate input before performing DML operations.
- Verify the SObject type of record IDs before using them.
- Handle exceptions gracefully to prevent unexpected failures.
- Store meaningful error messages for easier troubleshooting.
- Understand transaction boundaries when implementing logging.
- Avoid DML statements inside loops.

### 🎤 Interview Takeaway

**How do you handle exceptions in Salesforce Apex?**

I use try-catch blocks to handle expected exceptions,
custom exceptions for business validation, and a centralized
logging mechanism to capture exception types, error messages,
sources, and stack traces for troubleshooting.

### 🚀 Next

Day 17 — Continuing my Salesforce development journey!

#PermiesIntelliSF30



