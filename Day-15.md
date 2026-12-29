
Client brief: “Nimbus Software’s hiring manager must never see Orbit Fintech’s jobs. Clients compete for the same people.” Today you make Job Openings private and share each job, in Apex, only with that client’s hiring manager.
Setup > Sharing Settings > Edit. Job Opening: Default Internal Access = Private. Save and wait for the recalculation email.
<img width="1508" height="359" alt="image" src="https://github.com/user-attachments/assets/304fbcc2-b89a-428d-8eb9-0f6a2d57e7c9" />
Application has no setting of its own: it is Controlled by Parent, because it is a detail record.
Object Manager > Job Opening > Apex Sharing Reasons > New: label Hiring Manager, name Hiring_Manager. Shares with this reason survive an owner change; manual ones do not.
<img width="1858" height="881" alt="image" src="https://github.com/user-attachments/assets/81e9340c-65df-4f0b-a1d1-ce7c3b4fceb3" />
<img width="1849" height="818" alt="image" src="https://github.com/user-attachments/assets/d1865ee9-bb01-4e7d-9c47-7f31d1b7e90d" />
Object Manager > Job Opening > Apex Sharing Reasons > New: label Hiring Manager, name Hiring_Manager. Shares with this reason survive an owner change; manual ones do not.<img width="890" height="436" alt="image" src="https://github.com/user-attachments/assets/182d8fdd-10eb-4549-9fbd-f9c8d7bbbfc6" />
15.2 Who manages each client
On Account add a field Hiring Manager: Lookup to User (Hiring_Manager__c).
<img width="1543" height="199" alt="image" src="https://github.com/user-attachments/assets/ced8a061-a112-4095-8d81-cc60c522e4a5" />
<img width="1276" height="562" alt="image" src="https://github.com/user-attachments/assets/892fc6cc-a8b6-44e4-a328-6a9cbb9d9c18" />
public with sharing class JobSharing {
    public static void shareWithHiringManagers(List<Job_Opening__c> jobs) {
        Set<Id> clientIds = new Set<Id>();
        for (Job_Opening__c job : jobs) {
            clientIds.add(job.Client__c);
        }
        Map<Id, Account> clients = new Map<Id, Account>(
            [SELECT Id, Hiring_Manager__c FROM Account WHERE Id IN :clientIds]);
        List<Job_Opening__Share> shares = new List<Job_Opening__Share>();
        for (Job_Opening__c job : jobs) {
            Account client = clients.get(job.Client__c);
            if (client == null || client.Hiring_Manager__c == null) {
                continue;
            }
            shares.add(new Job_Opening__Share(
                ParentId = job.Id,
                UserOrGroupId = client.Hiring_Manager__c,
                AccessLevel = 'Read',
                RowCause = Schema.Job_Opening__Share.RowCause.Hiring_Manager__c));
        }
        Database.insert(shares, false);
    }
}




