## 🚀 Day 8/30 — Duplicate Candidates

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge  
**Project:** TalentBridge — Recruitment Management System  
**Topic:** Apex Collections, Maps, Sets and Reusable Apex Classes

### 📌 Client Requirement

Recruiters were accidentally creating duplicate candidate records,
sometimes entering the same email address using different capitalization.
This resulted in repeated calls to candidates and an unprofessional
candidate experience.

The requirement was to build a reusable Apex class that groups
candidates by email and identifies duplicate email addresses.

### 🎯 Objectives

- Understand Apex Collections — List, Map and Set.
- Create a reusable Apex class.
- Normalize email addresses using String methods.
- Group candidate records by email.
- Identify and return unique duplicate email addresses.
- Verify the results using Execute Anonymous and Debug Logs.

### 🛠️ Implementation

#### 1. Created a Duplicate Candidate

Created a new candidate named Priya S using Priya Sharma's existing
email address in uppercase.

| Candidate Name | Email Entered |
|----------------|---------------|
| Priya Sharma | priyasharma@gmail.com |
| Priya S | PRIYASHARMA@GMAIL.COM |

#### 2. Created an Apex Class

**Class Name:** `CandidateDuplicates`

Implemented two reusable static methods.

| Method | Description |
|--------|-------------|
| `byEmail()` | Groups candidates by normalized email addresses |
| `duplicateEmails()` | Returns unique email addresses associated with multiple candidates |

### 💻 Apex Code

```apex
public with sharing class CandidateDuplicates {

    public static Map<String, List<Candidate__c>> byEmail(
        List<Candidate__c> candidates
    ) {
        Map<String, List<Candidate__c>> groups =
            new Map<String, List<Candidate__c>>();

        for (Candidate__c c : candidates) {

            if (String.isBlank(c.Email__c)) {
                continue;
            }

            String key = c.Email__c.trim().toLowerCase();

            if (!groups.containsKey(key)) {
                groups.put(key, new List<Candidate__c>());
            }

            groups.get(key).add(c);
        }

        return groups;
    }

    public static Set<String> duplicateEmails(
        List<Candidate__c> candidates
    ) {
        Set<String> result = new Set<String>();

        Map<String, List<Candidate__c>> groups =
            byEmail(candidates);

        for (String email : groups.keySet()) {

            if (groups.get(email).size() > 1) {
                result.add(email);
            }
        }

        return result;
    }
}
```

### ▶️ Execute Anonymous

```apex
List<Candidate__c> everyone = [
    SELECT Id, Name, Email__c
    FROM Candidate__c
];

System.debug(CandidateDuplicates.duplicateEmails(everyone));
```

### ✅ Actual Debug Log Output

```text
19:34:44:016 USER_DEBUG [2]|DEBUG|{priyasharma@gmail.com}
```

The duplicate email was successfully identified and returned
only once.

### ⚡ Problem I Faced Today

While creating the duplicate candidate, I manually entered the
email address in uppercase.

```text
PRIYASHARMA@GMAIL.COM
```

However, when I executed the Apex code, the debug log displayed
the email address in lowercase.

```text
{priyasharma@gmail.com}
```

Initially, I was confused about why the email appeared in lowercase
even though I had entered it in uppercase. I wondered whether
Salesforce had automatically changed the stored email address or
if something was wrong with my Apex code.

### 🔍 How I Resolved It

I reviewed the Apex code and identified the following line:

```apex
String key = c.Email__c.trim().toLowerCase();
```

I understood that:

- `trim()` removes leading and trailing whitespace.
- `toLowerCase()` converts the email into lowercase.
- The normalized email is used as the Map key.
- Both candidate records are grouped under the same key.
- The Set returns the duplicate email only once.

The Apex class performs normalization in memory for comparison.
It does not update the original database record because no DML
update operation is performed.

The lowercase debug output was therefore the expected behaviour.

This helped me understand the difference between data stored
in Salesforce and data processed by Apex during execution.

### 📊 Understanding the Logic

| Candidate | Entered Email | Normalized Map Key |
|-----------|---------------|--------------------|
| Priya Sharma | priyasharma@gmail.com | priyasharma@gmail.com |
| Priya S | PRIYASHARMA@GMAIL.COM | priyasharma@gmail.com |

Both candidate records are grouped under the same email address.

```text
priyasharma@gmail.com
        |
        |--- Priya Sharma
        |--- Priya S

Candidate Count = 2
Duplicate = True
```

### 🧠 Concepts Learned

| Concept | Purpose |
|---------|---------|
| List | Stores multiple candidate records |
| Map | Groups candidate records by email |
| Set | Stores unique duplicate email addresses |
| SOQL | Retrieves records from Salesforce |
| String.isBlank() | Checks for null, empty or whitespace values |
| trim() | Removes surrounding whitespace |
| toLowerCase() | Standardizes email capitalization |
| containsKey() | Checks whether a Map key exists |
| put() | Adds a key-value pair to a Map |
| get() | Retrieves the value associated with a key |
| keySet() | Returns all unique Map keys |
| size() | Returns the number of elements |
| continue | Skips the current loop iteration |
| Static Methods | Enables reusable class-level logic |
| Data Normalization | Ensures consistent data comparison |

### 💡 Bonus Challenge

**1. Why do we use toLowerCase()?**

To ensure email addresses with different capitalization are
treated as the same email during comparison.

**2. Why do we use trim()?**

To remove leading and trailing whitespace that could affect
email comparison.

**3. Why does duplicateEmails() return a Set instead of a List?**

To guarantee that each duplicate email address appears only once.

### 🎓 Interview Preparation

**Q: When would you use a Map instead of a List?**

I would use a Map when I need to group or retrieve records
efficiently using a unique key.

For example, in TalentBridge, I used a Map with email addresses
as keys and Lists of candidate records as values. This allowed
me to identify duplicate candidates without comparing every
record against every other record.

### ✅ Key Takeaways

- Understanding the practical differences between List, Map and Set.
- Writing reusable Apex methods.
- Handling inconsistent data using String methods.
- Understanding how data normalization works in memory.
- Reading and interpreting debug logs.
- Improving data quality through duplicate detection.
- Avoiding unnecessary nested loops.

### 📸 Screenshots

- Duplicate candidate creation with uppercase email
- <img width="1824" height="537" alt="image" src="https://github.com/user-attachments/assets/040947c2-235e-4890-8e63-daa24680473d" />
- CandidateDuplicates Apex class
- <img width="1241" height="769" alt="image" src="https://github.com/user-attachments/assets/c96ee1f7-f2f7-456f-ae9c-cde60414fe50" />
- Execute Anonymous code
- <img width="1158" height="709" alt="image" src="https://github.com/user-attachments/assets/d9b4d384-9cfb-4bf4-866e-5d2fd91a47d1" />
- Debug log showing successful duplicate detection
- <img width="1093" height="563" alt="image" src="https://github.com/user-attachments/assets/365e6fce-22a3-4e45-9d04-3d538b2abc42" />

### 🌱 My Biggest Learning

Debugging is also about understanding why the code produces
a particular result, even when the code is working correctly.

A List collects records.
A Map groups records.
A Set ensures uniqueness.

### 🚀 Next Up

Day 9 of the PermiesIntelli Salesforce 30-Day Challenge.

#PermiesIntelliSF30

---
