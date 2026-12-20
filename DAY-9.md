## Day 9/30 — Questions the Client Asks

### Topics Covered
- SOQL relationship queries
- Child-to-parent queries
- Parent-to-child subqueries
- Aggregate functions
- GROUP BY
- Apex bind variables

### Tasks Completed
- Queried open job openings with zero applicants.
- Retrieved applications in the Interview stage.
- Retrieved job openings with related applications.
- Counted applications by stage using AggregateResult.
- Filtered candidates with at least two years of experience.

### Key Learnings
- Custom relationships use __r for traversal.
- Parent-to-child queries use nested SOQL.
- COUNT() and GROUP BY summarize records.
- Bind variables help prevent SOQL injection.

### Tools Used
- Salesforce Developer Console
- Query Editor
- Execute Anonymous Window
- Debug Logs



SELECT Name, Client__r.Name
FROM Job_Opening__c
WHERE Status__c = 'Open'
AND Applicant_Count__c = 0
<img width="1253" height="902" alt="image" src="https://github.com/user-attachments/assets/8ddea0bd-2ae0-4906-bfa5-4df2e9619e12" />
SELECT Name, Candidate__r.Name,
       Job_Opening__r.Name,
       Job_Opening__r.Client__r.Name
FROM Application__c
WHERE Stage__c = 'Interview'
<img width="1239" height="895" alt="image" src="https://github.com/user-attachments/assets/c9429272-7a5d-4f5c-b329-752138e404dd" />
SELECT Name,
       (SELECT Name, Stage__c, Candidate__r.Name
        FROM Applications__r)
FROM Job_Opening__c
<img width="1238" height="949" alt="image" src="https://github.com/user-attachments/assets/fb5a1b1b-7198-429e-8ac4-eb0653bfb546" />
<img width="685" height="550" alt="image" src="https://github.com/user-attachments/assets/29989447-5676-419a-9768-db91cdabf77d" />
<img width="1519" height="865" alt="image" src="https://github.com/user-attachments/assets/ae2c9b50-0aa1-4472-9b10-c47cfdd9db31" />
Decimal minYears = 2;

List<Candidate__c> candidates = [
    SELECT Name, Total_Experience__c
    FROM Candidate__c
    WHERE Total_Experience__c >= :minYears
];

for (Candidate__c candidate : candidates) {
    System.debug(
        candidate.Name + ' - ' +
        candidate.Total_Experience__c + ' years'
    );
}

System.debug('Total Candidates: ' + candidates.size());
<img width="1544" height="880" alt="image" src="https://github.com/user-attachments/assets/63f66c9c-0b2d-4e89-aecb-d9f8c8fa0a04" />





