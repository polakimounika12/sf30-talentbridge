TalentBridge is growing: today 150 candidates arrive at once. Salesforce shares its servers, so every transaction has limits, e.g. 100 SOQL queries. Code that works for 3 records can fail for 150. Today you see it fail, then fix it.
11.1 Load 150 candidates
Account client = [SELECT Id FROM Account WHERE Name = 'Orbit Fintech' LIMIT 1];
Job_Opening__c job = new Job_Opening__c(Name = 'Bulk Test Job', Client__c = client.Id,
                                        Status__c = 'Open', Min_Experience__c = 0);
insert job;
List<Candidate__c> people = new List<Candidate__c>();
for (Integer i = 1; i <= 150; i++) {
    people.add(new Candidate__c(Name = 'Load Test ' + i,
        Email__c = 'load' + i + '@example.com', Total_Experience__c = Math.mod(i, 8)));
}
insert people;
List<Application__c> apps = new List<Application__c>();
for (Candidate__c c : people) {
    apps.add(new Application__c(Job_Opening__c = job.Id, Candidate__c = c.Id));
}
insert apps;
<img width="1553" height="959" alt="image" src="https://github.com/user-attachments/assets/0021c44d-933c-4aef-8ca1-a54314ea5394" />
for (Application__c a : [
    SELECT Id, Candidate__c
    FROM Application__c
    WHERE Job_Opening__r.Name = 'Bulk Test Job'
]) {
    Candidate__c c = [
        SELECT Total_Experience__c
        FROM Candidate__c
        WHERE Id = :a.Candidate__c
    ];
    System.debug(c.Total_Experience__c);
}
after entering this code in debug-ananomous window it throws an error
<img width="1513" height="964" alt="image" src="https://github.com/user-attachments/assets/dacb9540-f175-4d9b-9c20-b590353d3b26" />
11.3 — Fix the query
Integer processed = 0;

for (Application__c a : [
    SELECT Id, Candidate__r.Total_Experience__c
    FROM Application__c
    WHERE Job_Opening__r.Name = 'Bulk Test Job'
]) {
    System.debug(a.Candidate__r.Total_Experience__c);
    processed++;
}

System.debug('Applications processed = ' + processed);
System.debug('Queries used: ' + Limits.getQueries() +
    ' of ' + Limits.getLimitQueries());
<img width="1517" height="953" alt="image" src="https://github.com/user-attachments/assets/f403a301-c51f-4adb-a247-6ffe0cd3049e" />
By using map and set
List<Application__c> applications = [
    SELECT Id, Candidate__c
    FROM Application__c
    WHERE Job_Opening__r.Name = 'Bulk Test Job'
];

Set<Id> candidateIds = new Set<Id>();
for (Application__c application : applications) {
    candidateIds.add(application.Candidate__c);
}

Map<Id, Candidate__c> candidatesById = new Map<Id, Candidate__c>([
    SELECT Id, Total_Experience__c
    FROM Candidate__c
    WHERE Id IN :candidateIds
]);

Integer processed = 0;
Decimal totalExperience = 0;

for (Application__c application : applications) {
    Candidate__c candidate = candidatesById.get(application.Candidate__c);
    totalExperience += candidate.Total_Experience__c;
    processed++;
}

System.debug('Unique candidate IDs = ' + candidateIds.size());
System.debug('Applications processed = ' + processed);
System.debug('Total experience = ' + totalExperience);
System.debug('Queries used: ' + Limits.getQueries() +
    ' of ' + Limits.getLimitQueries());
    <img width="1521" height="785" alt="image" src="https://github.com/user-attachments/assets/e4285df6-36b0-4efa-9000-3945f61d417c" />
    If you loaded the test records once, expect 150 unique candidate IDs, 150 applications processed, 525 total years of experience, and Queries used: 2 of 100.
- Set<Id> collects each candidate ID once. If three applications belong to the same candidate, the set still holds that ID only once.
- Map<Id, Candidate__c> stores the candidate records by ID. When the loop calls .get(application.Candidate__c), it looks up a record already in memory.
- 
Here are the Day 11 challenges and how to fix them, including what to watch for in the Set and Map version.

Challenge	Why it happens	How to fix it
Too many SOQL queries: 101	The first query loads the applications, then the loop runs another query for each candidate.	For this report, fetch Candidate__r.Total_Experience__c in the application query. That uses one query. With the Set and Map approach, fetch all candidates in a single query outside the loop. That uses two queries total.
The final counts are hard to find in the log	System.debug() inside the loop prints a line for every application.	Move the debug output outside the loop. Print the application count, unique candidate count, and queries used at the end.
The Set count is lower than the application count	One candidate can have several applications. A Set<Id> keeps each candidate ID only once.	Track candidateIds.size() and applications.size() separately. Loop through applications for the report, and use candidatesById.get(application.Candidate__c) to reuse the same candidate record when needed.
More than 150 applications show up	The query filters by the name Bulk Test Job. If you ran the load more than once, several job records can have that name.	Filter by the exact job record ID using Job_Opening__c = :jobId. Rerun th
<img width="1181" height="669" alt="image" src="https://github.com/user-attachments/assets/6b8d10fe-901c-4182-a3e6-c4dd2e39286a" />



