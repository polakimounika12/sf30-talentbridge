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
