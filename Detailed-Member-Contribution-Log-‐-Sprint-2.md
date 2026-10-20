# Here is the detailed member contribution log - Sprint 2:

## Team member: Thanh Samdara Thach

**Tasks Completed:**

- I worked on **SCRUM-187 – UI, Database & Server Integration Updates**, where I updated the UI to match recent implementations, modified the database by adding missing fields and removing unused ones, and fixed the project directory structure.
- I worked on **SCRUM-179 – Fix Connection Issue (Server and Frontend)**, where I resolved connection problems related to missing dependencies and frontend configuration.
- I worked on **SCRUM-45 – User Profile and Resume Management**, implementing features that allow users to create and edit their profiles, manage their resumes, and display their information.
- I worked on **SCRUM-146 – Recruiter Dashboard and Posting Management**, including recruiter/job seeker role selection, authentication routing, and the recruiter dashboard for creating and managing job postings. Here are the subtasks I worked on: I completed **SCRUM-170 and SCRUM-171**, which involved implementing role selection during registration and developing the recruiter dashboard and job posting features.

**Peer Review & Collaboration:**

- I collaborated with team members to make sure the frontend, backend, and database were properly connected.
- I helped fix integration issues caused by recent implementations and changes to the project structure.
- I worked with other team members to ensure the new features were compatible with the existing application.
- I helped identify and resolve issues related to missing dependencies, file paths, and server connections.

**Meetings & Administration:**

- I attended team meetings and participated in discussions about Sprint 2 tasks and our progress.
- I worked on **SCRUM-227 – Create and Link GitHub User Stories and Assigned Tasks**, alongside **Hind Houfaidi**. We created GitHub issues for Sprint 2 stories, assigned implementation tasks, and linked them to the corresponding Jira issues. I helped manage the team's Jira board by organizing stories, assigning tasks, and tracking their progress.
- I worked on **SCRUM-244 – Compile and Submit the One-Page Sprint 2 Summary Report**, which is currently in progress.
- I helped keep the Jira board and GitHub issues organized to make it easier for the team to track development progress.
- Did the whole website testing **SCRUM-147 – Test whole sprint 2 implementations**

**Capacity**

- Worked for 21h/week.

## Team member: Kavya Patel
**Tasks Completed:**

- I worked heavily on SCRUM-142 – Job Search & Job Listing Interface. This epic included implementing the frontend job listing page UI (SCRUM-155), the job detail view and navigation (SCRUM-157), and the search and filter controls (SCRUM-156).   
- I developed the JobList.jsx component using React to fetch live job postings from the MongoDB database and integrated keyword, location, and category filters. I also built the JobDetail.jsx component and wired up state-based navigation from the Navbar to smoothly transition between the job board and specific job descriptions. I finalized the backend architecture for the job board by defining the Mongoose JobPosting schema and creating the Express API routes (/api/jobs and /api/jobs/:id) to handle dynamic MongoDB queries.
- I worked extensively on SCRUM-105 – Job application submission & tracking. For this epic, I implemented the backend Express POST route and database queries to securely store applications (SCRUM-161), and built the frontend React form and submit flow with a conditional success confirmation UI (SCRUM-162).   
- I completed end-to-end tests for the job application submission and tracking flow (SCRUM-167).
- I worked on calculating and planning the Team Capacity and Effort Estimation for the sprint deliverables.

**Peer Review & Collaboration:**

- I conducted multiple peer code reviews for the team, logging them under SCRUM-182 (DEV - REVIEW 1) and SCRUM-192 (DEV - REVIEW 2).
- I collaborated closely with Nazila to test the job search filters end-to-end by having her seed the database with a mock "Aerospace Engineer" job, ensuring the UI correctly filtered and rendered data.
- I addressed code review feedback from Hind, creating a separate PR to implement loading states, error handling for failed API requests, and disabling the 'Apply Now' button until Sprint 3 functionality is ready.
- I resolved various integration issues, including fixing ESLint errors that failed the CI pipeline and resolving Git merge conflicts by cherry-picking commits to maintain a clean branch history.

**Meetings & Administration:**

- I attended team meetings and participated in discussions about Sprint 2 tasks and our progress.
- I worked on compiling and updating my individual Sprint 2 AI usage log and validation evidence (SCRUM-234).
- I am currently preparing my section for the Sprint 2 feature demonstration (SCRUM-243).   
- I finalized my individual contribution log, detailing the time spent and my specific tasks for the sprint (SCRUM-249).

**Capacity**

- Worked for 15h/week.


## Team Member: Hind Houfaidi

**Tasks Completed:**

  - **User Registration & Login Validation (SCRUM-196):** Enhanced the existing authentication functionality by implementing separate Login and Sign Up modes (SCRUM-197), email format validation and normalization (SCRUM-198), password complexity and confirmation validation (SCRUM-199), improved registration and login error handling (SCRUM-200), and frontend authentication context and API integration (SCRUM-201). Also completed manual authentication and security testing (SCRUM-202) and verified backend syntax and frontend production build (SCRUM-203).
  - **Recruiter Dashboard & Posting Management (SCRUM-146):** Implemented recruiter job posting deletion (SCRUM-172), improved job posting API validation and error handling (SCRUM-173), added the recruiter application inbox (SCRUM-174), and implemented first-come, first-served application handling (SCRUM-175). Completed overall implementation testing (SCRUM-216), application inbox testing (SCRUM-217), and MongoDB integration testing (SCRUM-218), including 40 passing backend integration tests and 35 passing frontend unit tests.
  - **Frontend Bug Fix (SCRUM-219):** Identified and corrected a failing Recruiter Dashboard unit test by updating the expected posting date text comparison. Kept the existing frontend functionality unchanged and verified that all 35 frontend unit tests passed. Merged the correction through GitHub PR #35.
  - **Sprint 2 Project Planning (SCRUM-229):** Updated the Jira project board, backlog, sprint plan, task assignments, and statuses to reflect the team's progress.
  - **GitHub User Stories & Task Organization (SCRUM-227):** Worked with Thanh to organize Sprint 2 user stories, break them into assigned tasks, and maintain links between Jira and GitHub.
  - **AI Usage Documentation (SCRUM-230 / SCRUM-231):** Prepared the individual Sprint 2 AI Usage Log, documenting AI-assisted development, technical questions, validation, and decisions.
  - **Contribution Documentation (SCRUM-237 / SCRUM-246):** Prepared the individual Sprint 2 contribution log, including completed tasks, collaboration, testing, and supporting evidence.

**Supporting Evidence – Sprint 2**

- SCRUM-173 | PR #34 – Job API validation
https://github.com/Hinduino/CareerConnect/pull/34

- SCRUM-174 | PR #31 – Application inbox
https://github.com/Hinduino/CareerConnect/pull/31

- SCRUM-175 | PR #33 – Application ordering
https://github.com/Hinduino/CareerConnect/pull/33

- SCRUM-219 | PR #35 – Frontend test bug fix
https://github.com/Hinduino/CareerConnect/pull/35

- SCRUM-196 | Registration and login validation
https://hinduino.atlassian.net/browse/SCRUM-196

- SCRUM-146 | Recruiter dashboard and posting management
https://hinduino.atlassian.net/browse/SCRUM-146

- SCRUM-229 | Sprint board and backlog updates
https://hinduino.atlassian.net/browse/SCRUM-229

- SCRUM-246 | Individual contribution log
https://hinduino.atlassian.net/browse/SCRUM-246

**Peer Review & Collaboration:**

  - **SCRUM-211 – Cleanup Codebase:** Completed DEV Review 2 (SCRUM-215), reviewing the codebase cleanup changes.
  - **SCRUM-45 – User Profile and Resume Management:** Completed DEV Review 1 (SCRUM-47), reviewing the profile creation, editing, display, and resume management implementation.
  - **SCRUM-142 – Job Search & Job Listing Interface:** Completed DEV Review 2 (SCRUM-153), reviewing the job listing interface, search and filtering functionality, and job detail navigation.
  - **SCRUM-24 – Test Implementation:** Completed DEV Review 2 (SCRUM-207), reviewing the testing implementation and related pipeline changes.
  - **SCRUM-158 – Fix Database Issue:** Completed DEV Review 2 (SCRUM-184), reviewing the changes related to database integration and user/resume data storage.
  - **SCRUM-179 – Fix Connection Issue (Server and Frontend):** Completed DEV Review 2 (SCRUM-183), reviewing the changes related to frontend and backend connectivity.

During peer reviews, checked code structure, functionality, integration, error handling, and consistency with the project's requirements. Participated in the team's pull request review and approval process and helped verify changes before merging.

**Meetings & Administration:**

  - Participated in Sprint 2 planning, team meetings, development coordination, and task assignments.
  - Worked with Thanh on Jira and GitHub user story organization and task distribution.
  - Updated the sprint board, backlog, task statuses, and development progress.
  - Coordinated pull request reviews and communicated implementation and testing progress through Microsoft Teams.
  - Helped prepare and organize Sprint 2 documentation, including AI usage logs, contribution records, and validation evidence.
  - Started preparing the Sprint 2 feature demonstration (SCRUM-238 / SCRUM-239).

**Capacity:**

  - Worked for 25h/week.

### Team Member: Nazila Hoche Abdi

* Tasks Completed: 
 * Fixed the database issue by embedding each resume inside its User document instead of a separate resumes collection (SCRUM-158). Delivered the job application submission and tracking story (SCRUM-105) through its four subtasks: extended the Application model with the “Under Review” status, a status history, and a rule preventing duplicate applications (SCRUM-163); built the endpoints for applying to jobs, listing a job seeker’s applications, and letting the owning recruiter update an application’s status (SCRUM-164); connected the Apply button to the backend and added a submission confirmation (SCRUM-165); and built a My Applications page where job seekers see each application’s current status and its history over time (SCRUM-166). Cleaned up the codebase by putting two unused variables to proper use and strengthening the CI pipeline so lint warnings fail the build and every pull request is checked (SCRUM-211). Fixed the pipeline failure on main caused by two conflicting lint fixes from separate merges.

* Code Delivered:
 * server/src/models/User.js, server/src/queries/resumeQueries.js, server/src/routes/resumeRoutes.js: embedded resume; removed models/Resume.js (SCRUM-158)
server/src/models/Application.js and Application.test.js: statuses, status history, unique index (SCRUM-163)
server/src/routes/applicationRoutes.js and server/tests/applicationRoutes.integration.test.js: apply, my applications, and status update endpoints, with 17 integration tests (SCRUM-164)
client/src/api/applicationApi.js, client/src/components/JobDetail.jsx and JobDetail.test.jsx: apply flow and confirmation (SCRUM-165)
client/src/components/MyApplications.jsx and MyApplications.test.jsx, plus updates to Navbar.jsx, App.jsx, and index.css (SCRUM-166)
server/src/middleware/auth.js and auth.test.js, server/src/server.js, client/src/context/AuthContext.jsx, both package.json lint scripts, and .github/workflows/test-pipeline.yaml (SCRUM-211)

* Peer Review & QA: 
 * Reviewed and approved the recruiter dashboard and job posting PR (SCRUM-146, PR #28): ran the full server lint and test suite, and manually tested recruiter and job seeker sign-up, posting, editing, and permissions in the browser, confirming the stored data in MongoDB Atlas. Tested my own features end to end, including applying to jobs, changing statuses as a recruiter, and confirming the results in the frontend and in Atlas. Identified that SCRUM-161/162 and SCRUM-164/165 overlapped and coordinated with the team on combining them.

* Administration: 
 * [Meeting minutes or other team duties this sprint.] Uploaded my Sprint 2 AI Usage Log to my AI_Log folder. Organized my SCRUM-105 subtasks into one subtask branch merged into the SCRUM-105 story branch, following the team’s branching structure.

* Capacity: Worked for 15h/week

## Team Member: Johnny Quach

**### Tasks Completed:**
* (SCRUM-24 – Test implementation) Implemented and properly configured the pipeline. Created scripts for lint checking, unit testing and integration testing. Created an integration test for the server. Defined a proper project structure to follow (client directory and server directory). Fixed some errors for the pipeline to work. 
* (SCRUM-111 – AI Chatbox) Implemented an AI chatbox for the web app. Created the UI and style for the chatbox on the client-side. On the server-side, created necessary routes and API for the server to communicate with Kilo. Implemented functionalities that allow the server to send data from the database to the AI chatbot. Implemented the functionality that allow users to share documents with the AI chatbot. Created unit tests and integration tests for the chatbot.  Verified the output generated by the AI chatbot. 

### **Peer Review & Collaboration:**
* Reviewed and approved many pull requests:
    * Pull Request # 26
    * Pull Request # 27 
    * Pull Request # 35
    * Pull Request # 30
    * Pull Request # 33
    * Pull Request # 34
    * Pull Request # 37
* (SCRUM-154) Tested the Job Search and Listing implementation for (SCRUM-142 – Job Seach & Job Listing Interface). 
* (SCRUM-211 – Cleanup codebase) Helped investigate warnings occurring during the pipeline. 

### **Meetings & Administration:**
* Attended all team meetings and participated in some of the discussions during the meetings. 
* Assisted in producing the October 14 meeting minutes document.
* Wrote individual contribution log. 
* Wrote the whole description for the following user story: SCRUM-111 – AI Chatbox. Created acceptance tests and subtasks for that user story. 
* Posted AI Usage Logs. 

### **Capacity**
•	18 hours/week 


