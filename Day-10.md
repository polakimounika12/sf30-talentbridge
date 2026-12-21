1. Make Candidate Email an External ID
Go to Setup → Object Manager → Candidate → Fields & Relationships → Email → Edit. Check External ID and save. Leave Unique unchecked if you plan to do the duplicate-email bonus.
<img width="1847" height="793" alt="image" src="https://github.com/user-attachments/assets/7349637e-1559-4c12-9783-551dd21ba3c2" />
<img width="1527" height="241" alt="image" src="https://github.com/user-attachments/assets/1d375bc0-f857-4e55-85f3-b0e9684c3561" />
<img width="1405" height="759" alt="image" src="https://github.com/user-attachments/assets/30f6819a-ce0c-4909-a388-7d9cfda7e3aa" />
2. Upsert Rahul and Meena
List<Candidate__c> sheet = new List<Candidate__c>{
    new Candidate__c(
        Name = 'Rahul Verma',
        Email__c = 'rahul@example.com',
        TotalExperience__c = 2.5
    ),
    new Candidate__c(
        Name = 'Meena Iyer',
        Email__c = 'meena@example.com',
        TotalExperience__c = 5
    )
};

Database.UpsertResult[] results =
    Database.upsert(sheet, Candidate__c.Email__c, false);

for (Integer i = 0; i < results.size(); i++) {
    if (results[i].isSuccess()) {
        System.debug(sheet[i].Name + ' → ' +
            (results[i].isCreated() ? 'created' : 'updated'));
    } else {
        System.debug(sheet[i].Name + ' → ' +
            results[i].getErrors()[0].getMessage());
    }
}
On the first run, expect Rahul → updated if his Day 8 record has the matching email, and Meena → created if her email is new. If you rerun it, Meena should also show updated

<img width="1309" height="642" alt="image" src="https://github.com/user-attachments/assets/f7fd6cd6-9eb1-486b-9ac3-3ba86955e19f" />
<img width="1312" height="695" alt="image" src="https://github.com/user-attachments/assets/63da6fd4-29ec-4249-9e50-79b74b2d40af" />
10.3 Update, delete, undelete
Move every Applied application for QA Engineer to Screening with one query, one loop and one update statement.
Delete Meena with delete, find her in the Recycle Bin, then bring her back with undelete in Apex. Hint: a normal query skips deleted records; end yours with ALL ROWS.
List<Application__c> applications = [
    SELECT Id, Stage__c
    FROM Application__c
    WHERE Stage__c = 'Applied'
      AND Job_Opening__r.Name = 'QA Engineer'
];

for (Application__c application : applications) {
    application.Stage__c = 'Screening';
}

update applications;

System.debug('Applications moved to Screening: ' + applications.size());
<img width="1373" height="774" alt="image" src="https://github.com/user-attachments/assets/8dd1a265-1e44-4d30-8a95-7f9fee009af2" />
<img width="1774" height="677" alt="image" src="https://github.com/user-attachments/assets/b1b5c5ea-112d-4b26-be55-485af9a67ea9" />
4. Delete and restore Meena
Run this first. Open App Launcher → Recycle Bin, find Meena, and take a screenshot before restoring her.
<img width="773" height="498" alt="image" src="https://github.com/user-attachments/assets/97347afc-c334-45e9-9ccc-9210fd1eaea7" />
<img width="1881" height="629" alt="image" src="https://github.com/user-attachments/assets/3cd49edf-a3b1-4353-9383-a581eb4c4a6d" />
Then run this second block. ALL ROWS lets Apex find the deleted record.
<img width="1517" height="883" alt="image" src="https://github.com/user-attachments/assets/c76cb217-46d4-4a00-b6db-3d2acbc7ee89" />
<img width="1876" height="516" alt="image" src="https://github.com/user-attachments/assets/0dd161ac-87a2-4bbc-9213-52a6e53ca240" />









