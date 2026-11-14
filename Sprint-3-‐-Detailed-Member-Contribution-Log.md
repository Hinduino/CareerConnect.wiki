# Team Member: Thanh Samdara Thach

**Tasks Completed:**

- I worked on **[SCRUM-294](https://soen341.atlassian.net/browse/SCRUM-294) – Remove Unused Feature Button**, where I removed an unnecessary button from the UI to improve the user experience and keep the interface clean.
- I worked on **[SCRUM-266](https://soen341.atlassian.net/browse/SCRUM-266) – Applicants Location Does Not Appear**, where I fixed an issue preventing applicants' locations from being displayed correctly.
- I worked on **[SCRUM-267](https://soen341.atlassian.net/browse/SCRUM-267) – Enhance Job Application Submission and Management**, where I improved the job application process, including application submission, viewing submitted applications, and managing application information.
- I worked on **[SCRUM-320](https://soen341.atlassian.net/browse/SCRUM-320) – Update the Database + Refactoring + Code Coverage**, where I updated the database structure, refactored existing code to improve performance and maintainability, and improved test coverage to meet the project's requirements. I also worked on resolving issues related to branch coverage and ensuring the testing pipeline met the required coverage threshold.

**Peer Review & Collaboration:**

- I reviewed **[SCRUM-106](https://soen341.atlassian.net/browse/SCRUM-106) – Application Status Tracking, Analytics, History Dashboard, and Recruiter Posting Management**, checking the implementation of application status updates, application history, analytics, and recruiter dashboard features.
- I reviewed **[SCRUM-299](https://soen341.atlassian.net/browse/SCRUM-299) – Job Post Not Displayed**, verifying the fix for the issue preventing job postings from appearing correctly.
- I reviewed **[SCRUM-327](https://soen341.atlassian.net/browse/SCRUM-327) – Fix UI**, checking the updated interface for consistency, functionality, and compatibility with existing features.
- I reviewed **[SCRUM-111](https://soen341.atlassian.net/browse/SCRUM-111) – AI Chatbox**, testing and reviewing the AI chatbot implementation and its integration with the application.
- I collaborated with team members to identify bugs, review implementations, and ensure that new features worked properly with the existing frontend, backend, and database.
- I helped identify UI inconsistencies and application management issues during testing and peer reviews.

**Meetings & Administration:**

- I was Scrum Master and in charge of planning and task distribution.
- I attended team meetings and participated in discussions about Sprint 3 tasks, bug fixes, code coverage, and overall development progress.
- I helped keep the Jira board and GitHub issues organized by tracking assigned tasks, reviewing completed stories, and updating their progress.
- I participated in discussions about improving code quality, database performance, and test coverage requirements.
- I helped test and review Sprint 3 implementations to identify bugs and ensure the application worked correctly.

**Capacity**

- Worked for 21h/week.


# Sprint 3 – Individual Contribution Log

**Tasks Completed:**

- **Application Status Tracking, Analytics, and Recruiter Management (SCRUM-106):** Implemented responsive UI and role-based navigation (SCRUM-276), job seeker application status tracking and basic statistics (SCRUM-277), redesigned job seeker job listings and applications interfaces (SCRUM-314), recruiter application status management (SCRUM-315), centralized recruiter applications dashboard (SCRUM-316), and recruiter application search and filtering (SCRUM-317). Integrated these features into the existing React application and submitted the implementation through GitHub PR #50.

- **Job Application Submission and Resume Management (SCRUM-267):** Completed DEV Review 2 (SCRUM-275) and additional functional validation (SCRUM-312). Verified resume upload, viewing, downloading, replacement, and deletion; application submission using uploaded resumes; application cancellation; and application status updates. Confirmed successful frontend production build, frontend and backend connectivity, and MongoDB Atlas connection. Documented test results and supporting screenshots.

- **Public Job Browsing Fix (SCRUM-299):** Fixed job postings not displaying correctly for unauthenticated visitors (SCRUM-300). Updated `JobDetail.jsx` to display an Apply Now button, require authentication before submitting applications, and focus the login email field when authentication is needed. Completed functional testing (SCRUM-301), verifying public job browsing and authenticated application behavior. Submitted the changes through GitHub PR #55.

- **Frontend UI Correction (SCRUM-327):** Fixed excessive footer spacing on the Find Jobs page (SCRUM-328) by adjusting CSS padding and margins. Verified the updated layout visually without affecting job listings or search functionality. Documented screenshot evidence and included the correction in GitHub PR #55.

- **Navigation Cleanup Review (SCRUM-294):** Completed DEV Review 1 (SCRUM-297), verifying that the unused Features button was removed and the remaining navigation buttons displayed correctly. Performed local visual testing and attached screenshot evidence.

- **Sprint 3 Contribution Documentation (SCRUM-254 / SCRUM-256):** Prepared the individual contribution log documenting development activities, testing, peer reviews, collaboration, and supporting evidence.

- **AI Usage Documentation (SCRUM-260 / SCRUM-262):** Organized individual AI usage documentation covering AI-assisted development, troubleshooting, technical validation, and testing activities.

**Supporting Evidence – Sprint 3**

- SCRUM-106 | PR #50 – Application tracking and dashboard improvements: https://github.com/Hinduino/CareerConnect/pull/50
- SCRUM-299 / SCRUM-327 | PR #55 – Public job application flow and footer correction: https://github.com/Hinduino/CareerConnect/pull/55
- SCRUM-267 | PR #48 – Job application submission and management: https://github.com/Hinduino/CareerConnect/pull/48
- SCRUM-109 | PR #57 – Saved Jobs and Notifications review: https://github.com/Hinduino/CareerConnect/pull/57
- SCRUM-282 / SCRUM-291 | PR #59 – Unit and integration tests review: https://github.com/Hinduino/CareerConnect/pull/59
- SCRUM-276 | Responsive UI and role-based navigation: https://hinduino.atlassian.net/browse/SCRUM-276
- SCRUM-312 | Resume management and job application validation: https://hinduino.atlassian.net/browse/SCRUM-312
- SCRUM-300 | Public job browsing fix: https://hinduino.atlassian.net/browse/SCRUM-300
- SCRUM-328 | Footer UI correction: https://hinduino.atlassian.net/browse/SCRUM-328
- SCRUM-256 | Individual contribution log: https://hinduino.atlassian.net/browse/SCRUM-256
- SCRUM-262 | Individual AI usage log: https://hinduino.atlassian.net/browse/SCRUM-262

**Peer Review & Collaboration:**

- **SCRUM-294 – Remove Unused FEATURE Button:** Completed DEV Review 1 (SCRUM-297), reviewing and locally testing the navigation changes. Verified the removal of the unused button, checked the remaining navigation elements, and documented visual evidence.

- **SCRUM-267 – Enhance Job Application Submission and Management:** Completed DEV Review 2 (SCRUM-275) and functional testing (SCRUM-312). Validated resume management, application submission, cancellation, and application status updates. Verified the frontend production build, backend connectivity, and database integration.

- **SCRUM-109 – Saved Jobs, Favourites, Notifications, and Reminders:** Completed DEV Review 2 (SCRUM-284), including local testing of GitHub PR #57. Executed 128 frontend tests and 249 backend tests successfully. Verified basic Saved Jobs functionality and the Notifications panel. Reviewed test coverage and identified insufficient notification route coverage, Jest configuration warnings, and scenarios requiring additional validation.

- **SCRUM-111 – AI Chatbox:** Completed DEV Review 2 (SCRUM-221), reviewing the AI Chatbox implementation and associated functionality and testing.

- **SCRUM-282 / SCRUM-291 – Unit and Integration Testing:** Reviewed GitHub PR #59 and independently executed 298 backend tests across 24 test suites, all passing. Verified 89.43% statement coverage, 82.10% branch coverage, 96% function coverage, and 89.34% line coverage. Confirmed successful ESLint validation and documented the remaining Jest coverage configuration warning.

During peer reviews, evaluated implementation quality, functionality, automated test results, integration, and consistency with project requirements. Performed local testing where applicable, documented observations, and participated in the GitHub pull request review process.

**Meetings & Administration:**

- Participated in Sprint 3 team meetings, development coordination, and task discussions.
- Maintained Jira task updates and documented completed development, testing, and review activities.
- Coordinated feature integration and pull request reviews with teammates.
- Communicated implementation progress, testing results, and identified issues through the team's collaboration channels.
- Prepared supporting evidence, including screenshots, test outputs, and GitHub pull request references.
- Worked on Sprint 3 contribution documentation and AI usage records.

**Capacity:**

- Worked for 25h/week.