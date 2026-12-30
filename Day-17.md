Client brief: “We want to limit how many active applications one candidate can have. We are not sure if the right number is 1, 2 or 3, and we will change our minds.” A number in code means a developer every time. Today the number lives in Custom Metadata instead.
17.1 The settings type
Setup > Custom Metadata Types > New: Recruiting Setting (Recruiting_Setting__mdt).
<img width="1784" height="780" alt="image" src="https://github.com/user-attachments/assets/7e5589a6-39c1-47e0-a388-024ffa8182c7" />
Fields: Max Active Applications (Number) and Stale After Days (Number).
<img width="1880" height="670" alt="Screenshot 2026-12-30 184107" src="https://github.com/user-attachments/assets/fcb61cac-57a3-4d59-abb5-3764a972125c" />
Manage Records > New: label Default, Max Active Applications 1, Stale After Days 14.
<img width="1892" height="421" alt="image" src="https://github.com/user-attachments/assets/fa456306-4bb7-4751-85c4-6cd065871e18" />
<img width="1488" height="488" alt="image" src="https://github.com/user-attachments/assets/42faf8b1-2c49-4971-968c-db9a0dc04160" />
public with sharing class RecruitingSettings {
    @TestVisible private static Recruiting_Setting__mdt cached;

    public static Recruiting_Setting__mdt current() {
        if (cached == null) {
            cached = Recruiting_Setting__mdt.getInstance('Default');
        }
        if (cached == null) {   // record missing: fall back to safe defaults
            cached = new Recruiting_Setting__mdt(
                Max_Active_Applications__c = 3, Stale_After_Days__c = 14);
        }
        return cached;
    }
}
created one apex class with name RecruitingSettings 
System.debug('Max Active Applications: ' +
    RecruitingSettings.current().Max_Active_Applications__c);

System.debug('Stale After Days: ' +
    RecruitingSettings.current().Stale_After_Days__c);
    
<img width="675" height="168" alt="Screenshot 2026-12-30 185528" src="https://github.com/user-attachments/assets/f4ead61e-1f0a-4fc7-bedf-e87e418f4798" />
created one method in apex class
<img width="1067" height="761" alt="image" src="https://github.com/user-attachments/assets/5791bc38-5919-4cb0-a034-99bf196dbca3" />
<img width="1152" height="268" alt="image" src="https://github.com/user-attachments/assets/393bda11-8636-4404-9b61-e71ed8f8843f" />
Create an open job Admin Consultant for Orbit Fintech. Apply Arjun: blocked (he is active on QA Engineer). Change the setting to 2 and try again: allowed. No code changed
<img width="1148" height="576" alt="image" src="https://github.com/user-attachments/assets/5755fdd2-2c6e-4506-bc05-75ababaea60d" />
<img width="1149" height="591" alt="image" src="https://github.com/user-attachments/assets/e5dbad00-1d4e-42b9-96ef-90d5eb6b9a0f" />
<img width="691" height="267" alt="Screenshot 2026-12-30 191842" src="https://github.com/user-attachments/assets/1d124179-98ee-4324-8b3c-0fae5f3d109c" />
<img width="821" height="487" alt="Screenshot 2026-12-30 192037" src="https://github.com/user-attachments/assets/3ffe2915-40e7-4b78-9253-7d8b95d6520a" />
## Day 17/30 — Settings the Client Can Change

### 🎯 Objective
Limit the number of active applications per candidate using
Custom Metadata without hardcoding business rules in Apex.

### 🛠️ What I Built

- Created a Recruiting Setting Custom Metadata Type.
- Configured Max Active Applications and Stale After Days.
- Created the RecruitingSettings Apex class with caching and
  fallback values.
- Added limitActiveApplications() to ApplicationTriggerHandler.
- Updated the before-insert trigger to enforce application limits.

### 🧪 Test Scenarios

| Maximum Limit | Expected Result |
|---------------|-----------------|
| 1 | Second active application blocked |
| 2 | Second active application allowed |

### ⚠️ Challenge and Solution

Challenge: Integrating the new validation into my existing
trigger without affecting previous functionality.

Solution: Added a separate handler method and called it
immediately after blockDuplicates() in the before-insert block.

### 🏆 Bonus Challenge

Custom Metadata records can be deployed from a test org to
production, while Custom Setting records require separate
data migration.

Unlike hardcoded constants, Custom Metadata allows administrators
to change business rules without modifying or redeploying Apex code.
The Default Custom Metadata record can be deployed from a test org to production along with the Apex code, while Custom Setting records require separate data migration.

Unlike a hardcoded constant, administrators can change the application limit without modifying or redeploying Apex code.

### 💡 Key Learning

Custom Metadata makes Salesforce applications flexible,
maintainable and easier to deploy.

### 🚀 Next
Day 18 — Continuing my Salesforce learning journey!






