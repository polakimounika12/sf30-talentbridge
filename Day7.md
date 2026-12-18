GitHub README
Day 7/30 — Import Day: Your First Apex
I imported candidates into TalentBridge using anonymous Apex and created applications for the Salesforce Developer job. I used the Day 4 validation rule to see how Salesforce handles a batch when one candidate has invalid data.
1. Enable Developer Console
In Salesforce Setup, I searched for Web Console, set Enable Developer Console to Active, and reloaded the page. Then I opened Gear → Developer Console → Debug → Open Execute Anonymous Window and selected Open Log so I could review the result of each run.
2. Run the first import and check the error
I built a List<Candidate__c> to send all three candidates to Salesforce in a single insert. Rahul Sharma and Anitha Das had valid experience values. Kiran Kumar had -1 years of experience, which triggered the validation rule from Day 4.
7.2 Run it
Gear icon > Developer Console > Debug > Open Execute Anonymous Window. Tick Open Log. Run:
List<Candidate__c> people = new List<Candidate__c>{
    new Candidate__c(Name = 'Rahul Verma', Email__c = 'rahul@example.com',
                     Total_Experience__c = 2),
    new Candidate__c(Name = 'Anita Das', Email__c = 'anita@example.com',
                     Total_Experience__c = 4),
    new Candidate__c(Name = 'Kiran Kumar', Email__c = 'kiran@example.com',
                     Total_Experience__c = -1)
};
insert people;
<img width="776" height="486" alt="image" src="https://github.com/user-attachments/assets/7a999cba-8b3b-40fb-b914-603480f34580" />
<img width="809" height="189" alt="image" src="https://github.com/user-attachments/assets/63bfda4e-95ed-43e7-85c0-6d1e04fa428c" />
<img width="1052" height="678" alt="image" src="https://github.com/user-attachments/assets/85bd5d7d-1e80-4c51-b3f7-91c36e887015" />
<img width="1365" height="608" alt="image" src="https://github.com/user-attachments/assets/e6af3cd8-99e0-4a30-b931-b3287d75833a" />
<img width="1890" height="639" alt="image" src="https://github.com/user-attachments/assets/1b85dd51-4750-4f85-8f61-064d96c8da03" />
The first run failed with a validation error. I checked the Candidates tab and confirmed that zero candidates from the batch were saved. The insert people; statement uses all-or-none behavior, so Kiran’s invalid value caused the entire insert to fail.
3. Use Database.SaveResult and create two applications
I kept the same candidate list and replaced insert people; with this code:
- Database.insert(people, false) allows partial success, so Rahul and Anitha can save even when Kiran fails validation.
- Database.SaveResult gives one result for each candidate in the same order as the input list. I used that position to log Kiran’s name alongside the validation message.
- The SOQL query gets the job opening’s ID so each application can be linked to Salesforce Developer.
- The c.Id != null check limits application creation to candidates who saved successfully. I collected those applications in a list and inserted them together.
With Debug Only selected, I saw Kiran’s validation error and 2 applications created. The Apex run created applications for Rahul Sharma and Anitha Das. Kiran’s application was skipped because his candidate record had failed validation.
4. Correct the candidate record and verify the job
I manually added Kiran Kumar from the Candidates tab with 1 year of experience. I also verified that the Salesforce Developer job showed an Applicant Count of 3. The debug log shows the two applications created by this Apex run, while the job record shows the total.


