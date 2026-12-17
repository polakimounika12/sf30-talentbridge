## Day 6/30 — Interview Reminders with Flow

I built and activated **Interview Reminder**, a record-triggered Salesforce Flow in TalentBridge. When an application enters the **Interview** stage, the flow creates a **High** priority task called **Schedule interview**.

### What I built

- The flow runs on Application records and checks whether `Stage__c` equals `Interview`. On updates, it runs only when the record changes to meet that condition.
- The task is linked to the triggering application and assigned to the job opening’s owner.
- A Date formula, `TODAY() + 2`, sets the task due date two calendar days out.
- <img width="1899" height="895" alt="image" src="https://github.com/user-attachments/assets/ec592c81-8a61-4418-b5e9-94bb066341a8" />

- <img width="1868" height="724" alt="image" src="https://github.com/user-attachments/assets/9c26293a-dfe6-4cc6-bb55-65de0181f538" />


### What I debugged

The task initially didn’t appear. Flow Debug showed that my Start condition was comparing `Stage__c` to `true`. I changed the value to `Interview` and reran Debug. It reached Create Records and resolved the task’s owner, related application, priority, and due date.

After activating the corrected version, I verified that the test application showed one **Schedule interview** task in Activity, due December 19, 2026.
<img width="652" height="801" alt="image" src="https://github.com/user-attachments/assets/da3aabdb-369e-4967-87b7-1f73903e527c" />


### What I learned

The “Only when a record is updated to meet the condition requirements” setting makes the flow run when an application enters Interview. Saving it again while it’s already in Interview won’t trigger another task.

