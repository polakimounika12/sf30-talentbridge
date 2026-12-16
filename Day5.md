## Day 5/30 — Recruiters and Hiring Managers

Today I set up Salesforce access for two job responsibilities. Hiring managers need to view applications for their jobs, and recruiters need to update the Application Stage.

### What I configured

I created one test user named **Hiring Manager** with the Salesforce license and the **Standard User** profile. Then I created two permission sets.

 Permission set | Object access | Application Stage |
| --- | --- | --- |
| **TB Hiring Manager** | Read on Job Opening, Candidate, and Application | Visible and read-only through the Standard User profile |
| **TB Recruiter** | Read, Create, and Edit on Job Opening, Candidate, and Application | Read and Edit Access |
### How I tested it

I assigned **TB Hiring Manager** first so the user could view Application records with read access. Then I temporarily assigned **TB Recruiter** to the same user. When I logged in as Hiring Manager and opened `APP-0003`, the edit pencil appeared next to Stage.

After the recruiter test, I removed the **TB Recruiter** assignment and kept **TB Hiring Manager** assigned. The expected result is that Stage still shows **Applied** and the edit pencil disappears.
<img width="2541" height="640" alt="image" src="https://github.com/user-attachments/assets/b6f9509c-d7cf-4fb5-8816-7535d2ce8b02" />
<img width="2544" height="632" alt="image" src="https://github.com/user-attachments/assets/82f9b80e-ea0d-4014-ad0e-74888854d267" />
after enabling login user
<img width="678" height="216" alt="image" src="https://github.com/user-attachments/assets/781ea8cd-88b6-4b27-a49c-7215775dbae6" />

### Challenges I ran into

- I couldn't find **Set Field-Level Security** on the Stage field page. I clicked **View Field Accessibility**, selected **Stage**, and clicked **Editable** next to **Standard User**. From there, I set the field to **Visible** and **Read-Only** under Field-Level Security.
- I needed to log in as the test user to see the permissions in action. I went to **Setup → Login Access Policies** and enabled **Administrators Can Log in as Any User**. Then I used the **Login** link next to Hiring Manager in Setup → Users.
- I still saw the edit pencil while both permission sets were assigned. That helped me understand that Salesforce permissions are additive. **TB Recruiter** granted edit access while it was assigned.

### What I'd do better next time

I'd test with two Application records tied to different jobs. The hiring manager should be able to open the Application for their own job, and the Application for the other job should be inaccessible. I'd test record sharing as well as Stage permissions, because Read access on the Application object alone doesn't determine which records a user can see.

### What I learned

I can give one person extra access with a permission set without changing the profile everyone else uses.
### Why I chose permission sets

The **Standard User** profile gives users a common starting point. I used permission sets to give each person the access they need for their job. **TB Hiring Manager** gives read access, and **TB Recruiter** adds the ability to create and edit records and update the Application Stage.

The test made the benefit clear to me. I gave one user recruiter access by assigning **TB Recruiter**. When I removed that assignment, the user went back to read-only access. I kept the same profile throughout, so the test didn't affect anyone else using the Standard User profile.

This is easier to maintain as a team grows. If a new recruiter joins, I can assign the existing **TB Recruiter** permission set. If someone moves out of recruiting, I can remove that assignment. I can reuse the same permission set across users and avoid creating a separate profile for every combination of job duties.

My biggest takeaway was that Salesforce permissions are additive. Before removing access, I need to check whether the user's profile or another permission set still grants it.
