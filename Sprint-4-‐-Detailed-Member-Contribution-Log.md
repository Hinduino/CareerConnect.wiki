# Team Member: Nazila Hoche Abdi

## 1. Tasks Completed:

- **Job Search and Listings Improvements (SCRUM-365, parent SCRUM-338):** Improved job search and the Find Jobs page. Moved the search logic into a new `jobSearch.js` query builder that hides archived and expired postings, searches keywords across title, company, description and requirements, and filters by location and category. Secured the search against NoSQL and regular expression injection by accepting only text values, escaping special characters and limiting input length. On the Find Jobs page, added an "Apply by" deadline on job cards, a category list built from existing postings, separate empty states for "no results" and "no open jobs" with a Clear filters button, and accessible labels on the search fields.
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-365
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-338
  - **PR #73:** https://github.com/Hinduino/CareerConnect/pull/73

- **Unit and Integration Tests for Job Search (SCRUM-366, parent SCRUM-338):** Added 68 tests: 27 server unit tests for the query builder, 27 server integration tests for the job search API (17 of which failed on the old code, confirming the bugs were fixed) and 14 client tests for the Find Jobs page. Converted the known-bug test for expired postings appearing in Find Jobs into a regular passing test. Raised `JobList.jsx` coverage from 0% to 97.6%. Total tests went from 666 to 734, all passing with ESLint clean.
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-366
  - **PR #73:** https://github.com/Hinduino/CareerConnect/pull/73

- **SonarQube Fixes for Job Search (SCRUM-368, parent SCRUM-338):** Fixed the SonarCloud Reliability C rating on PR #73 by handling an unhandled promise when loading jobs, and replaced nested ternaries and conditional renders flagged by SonarCloud. The quality gate passed and PR #73 was merged.
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-368
  - **PR #73:** https://github.com/Hinduino/CareerConnect/pull/73

- **Unit and Integration Tests for Notifications and Reminders (SCRUM-373, parent SCRUM-341):** Wrote tests for the notification, interview invitation and deadline reminder features in PR #71. Added 38 server integration tests covering the interview date in invitations, a failed notification never blocking applying, status updates, declining, withdrawing or job creation, duplicate handling (a double click sends one notification, while Interview to Offered to Interview sends three), deadline reminders for applicants, saved-job seekers and other job seekers at 7, 3 and 1 days only, interview reminders, due date validation, and notification permissions. Added client tests for the due date field (`JobPostingForm.test.jsx`, `dateUtils.test.js`, and new tests in `RecruiterPostings.test.jsx`). Found and fixed a bug where due dates displayed one day early for users in Montreal. Raised coverage on `notificationQueries.js` from 88% to 97%, `applicationReminderService.js` from 96.9% to 98.4%, and `JobPostingForm.jsx` from 0% to 100%, with `jobRoutes.js` and `notificationRoutes.js` at 100%. Server 665 tests and client 285 tests passing.
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-373
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-341
  - **PR #71:** https://github.com/Hinduino/CareerConnect/pull/71

- **SonarQube Fixes for Notification Code (SCRUM-375, parent SCRUM-341):** Checked all notification code in PR #71 against SonarCloud rules and fixed the 4 remaining maintainability issues in `NotificationBell.jsx` and `RecruiterDashboard.jsx` (nested ternaries and functions nested too deeply), with no change in behaviour.
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-375
  - **PR #71:** https://github.com/Hinduino/CareerConnect/pull/71

- **Merge Conflict Resolution (SCRUM-338 and SCRUM-341):** After PR #73 was merged, PR #71 conflicted with main in `jobRoutes.js`. Merged main into the PR #71 branch, kept both the new job search and the due date changes, and updated the affected unit test. All checks passed after the merge.
  - **PR #71:** https://github.com/Hinduino/CareerConnect/pull/71

- **Recruiter Resume Database Cleanup (SCRUM-352, parent SCRUM-350):** Fixed the database side of the bug where recruiter accounts showed a resume section. Removed the resume documents belonging to recruiter accounts from MongoDB so that only job seekers have resumes stored, complementing the PR #67 fix that hides the resume interface and blocks the resume API for recruiters.
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-352
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-350
  - **PR #67:** https://github.com/Hinduino/CareerConnect/pull/67

- **Sprint 4 Contribution Documentation ([SCRUM-398]):** Prepared the individual contribution log documenting development, testing, peer reviews, and supporting evidence.
  - **Jira:** https://soen341.atlassian.net/jira/browse/[SCRUM-398]

- **Sprint 4 AI Usage Documentation ([SCRUM-401]):** Worked on the individual AI usage log covering AI-assisted development, test writing, debugging, and validation activities.
  - **Jira:** https://soen341.atlassian.net/jira/browse/[SCRUM-401]

## 2. Testing & Validation

- **Testing Implementation of Job Search and Listings (SCRUM-367, parent SCRUM-338):** Manually tested keyword, location and category search, combined filters, empty states, Clear filters, expired postings hidden from Find Jobs, and the "Apply by" deadline on job cards. The last two were completed after the due date field was added in PR #71. Final result: 6/6 passed.
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-367
  - **PR #73:** https://github.com/Hinduino/CareerConnect/pull/73

- **Testing Implementation of Notifications and Reminders (SCRUM-374, parent SCRUM-341):** Manually tested 13 scenarios across job seeker and recruiter accounts: notifications for applying, status updates, interview invitations with a date, offers, declined offers and withdrawals; the due date field in create and edit; deadline reminders on job creation, for saved jobs and for applicants; the "Apply by" date; expired postings hidden; and marking notifications as read. All 13 passed. 
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-374
  - **PR #71:** https://github.com/Hinduino/CareerConnect/pull/71

## 3. Peer Reviews & Collaboration

* I reviewed [SCRUM-337](https://soen341.atlassian.net/jira/browse/SCRUM-337) – User Authentication and Profile Management via subtask [SCRUM-346](https://soen341.atlassian.net/jira/browse/SCRUM-346) (DEV - REVIEW 2) (PR: https://github.com/Hinduino/CareerConnect/pull/68), verifying the refactored authentication, profile and resume code, the new recruiter view of applicant profiles, and the SonarQube fixes for NoSQL injection, floating promises and regular expression backtracking.
* I reviewed [SCRUM-342](https://soen341.atlassian.net/jira/browse/SCRUM-342) – AI-Enhanced Features via subtask [SCRUM-364](https://soen341.atlassian.net/jira/browse/SCRUM-364) (DEV - REVIEW 2) (PR: https://github.com/Hinduino/CareerConnect/pull/70), verifying the refactored AI resume feedback, job recommendation and chatbot code, the NoSQL injection fix in the chat service, and the increased client and server test coverage.
* I reviewed [SCRUM-340](https://soen341.atlassian.net/jira/browse/SCRUM-340) – Recruiter Dashboard and Job Posting Management via subtask [SCRUM-386](https://soen341.atlassian.net/jira/browse/SCRUM-386) (DEV - Review 2) (PR: https://github.com/Hinduino/CareerConnect/pull/69), verifying the modularized recruiter posting queries, the new date filter for applications, and the expanded unit tests.
* I reviewed [SCRUM-339](https://soen341.atlassian.net/jira/browse/SCRUM-339) – Job Application Submission and Tracking via subtask [SCRUM-395](https://soen341.atlassian.net/jira/browse/SCRUM-395) (DEV - EXTRA Reviewer) (PR: https://github.com/Hinduino/CareerConnect/pull/72), verifying the refactored application submission and tracking code and its regression tests, and identifying the cause of the SonarCloud Security E failure (a NoSQL injection risk in `cancelApplication`) with the fix (`$eq` with `String()` on the IDs) and the matching test updates.
* I collaborated with Kavya Patel on [SCRUM-341](https://soen341.atlassian.net/jira/browse/SCRUM-341) – Notifications and Analytics (PR: https://github.com/Hinduino/CareerConnect/pull/71), merging main into her branch to resolve the conflict with my job search changes from [SCRUM-338](https://soen341.atlassian.net/jira/browse/SCRUM-338) (PR: https://github.com/Hinduino/CareerConnect/pull/73), and adding the tests and SonarQube fixes for her notification code.

**Meetings & Administration:**

- Participated in team meetings and planned the subtasks for SCRUM-338 and SCRUM-341 following the Sprint 4 guidelines.
- Coordinated the merge order of PR #71 and PR #73 and resolved the conflict between them.
- Informed the team that after PR #70 the server reads `server/.env` instead of the root `.env`.
- Updated Jira task statuses and documented testing results, findings and review comments.
- Prepared test accounts, test data and screenshots supporting the Sprint 4 deliverables.
- Worked on individual contribution and AI usage logs.

## Capacity

- **20 hours/week.**

# **Team Member: Johnny Quach**

## **Tasks Completed :** 
* **[SCRUM-342: AI-Enhanced Functionalities]( https://soen341.atlassian.net/browse/SCRUM-342)** Made a few changes to the UI for the **Recommendations** section, and the AI chatbot. Refactored the code for the three functionalities on both the client-side and server-side. Increased the test coverage on all 4 metrics for the three functionalities (AI Resume Feedback, AI Job Suggestions, and AI chatbot) on both the client-side and server-side. Improved the reliability of the system by including new unit and integration tests. 
* * **Pull Request:** [#70]( https://github.com/Hinduino/CareerConnect/pull/70) 

## **Peer Review & Collaboration :**
* Reviewed and approved many pull requests: 
    * [SCRUM-377 : DEV – REVIEW 2](https://soen341.atlassian.net/jira/browse/SCRUM-377) 
        * [Pull Request #71]( https://github.com/Hinduino/CareerConnect/pull/71) 
    * [SCRUM-381 : DEV – REVIEW 1](https://soen341.atlassian.net/jira/browse/SCRUM-381) 
        * [Pull Request #72](https://github.com/Hinduino/CareerConnect/pull/72) 
    * [SCRUM-345 : DEV – REVIEW 1](https://soen341.atlassian.net/jira/browse/SCRUM-345) 
        * [Pull Request #74](https://github.com/Hinduino/CareerConnect/pull/74) 

## **Meetings & Administration :**
* Attended all team meetings and participated in some of the discussion during the meetings.
* Wrote individual contribution log. 
* [SCRUM-349]( https://soen341.atlassian.net/browse/SCRUM-349): Made sure all members did post their AI usage logs to the repository. 
* Posted AI Usage Logs. 

## **Capacity** 
* 17 hours/week 



# Team Member: Kavya Patel

## Tasks Completed: 
- I worked on [SCRUM-371](https://soen341.atlassian.net/jira/browse/SCRUM-371) – **DEV - Improve notifications (non-blocking, withdraw and interview notifications, de-duplication fix)** (under Epic [SCRUM-341](https://soen341.atlassian.net/jira/browse/SCRUM-341)), where I improved non-blocking notification delivery for application submissions, offer declines, candidate withdrawals, and interview invitations, added ObjectId string validation/sanitization to resolve SonarCloud NoSQL injection  findings in `applicationRoutes.js`, and aligned unit and integration tests (`applicationRoutes.test.js`, `applicationTracking.test.js`, and `applicationTracking.integration.test.js`) (PR: https://github.com/Hinduino/CareerConnect/pull/71).
- I worked on [SCRUM-394](https://soen341.atlassian.net/jira/browse/SCRUM-394) – **DEV - Implement missing feature from last sprint** and [SCRUM-372](https://soen341.atlassian.net/jira/browse/SCRUM-372) – **DEV - Add due date to job postings for deadline reminders** (under Epic [SCRUM-341](https://soen341.atlassian.net/jira/browse/SCRUM-341)), where I added application due date support across job posting creation/editing, formatted due date rendering, deadline reminder triggers, and interview scheduling modal workflows (`RecruiterPostings.jsx` and `RecruiterDashboard.test.jsx`) (PR: https://github.com/Hinduino/CareerConnect/pull/71).
- I worked on [SCRUM-383](https://soen341.atlassian.net/jira/browse/SCRUM-383) – **DEV - Refactoring**, [SCRUM-393](https://soen341.atlassian.net/jira/browse/SCRUM-393) – **TEST - Unit & Integration tests**, and [SCRUM-384](https://soen341.atlassian.net/jira/browse/SCRUM-384) – **TEST - Testing** (under Epic [SCRUM-340](https://soen341.atlassian.net/jira/browse/SCRUM-340)), where I refactored `RecruiterPostings.jsx` and `RecruiterPostings.test.jsx` to extract repeated form state/styles, replace blocking alerts with non-blocking inline feedback banners, support status and application-date filtering/sorting, revoke object URLs after resume downloads, and resolve merge conflicts across `jobRoutes.js`, `jobRoutes.test.js`, `RecruiterPostings.jsx`, and `RecruiterPostings.test.jsx` (PR: https://github.com/Hinduino/CareerConnect/pull/69).
- I worked on [SCRUM-351](https://soen341.atlassian.net/jira/browse/SCRUM-351) – **DEV - Fix UI** and [SCRUM-353](https://soen341.atlassian.net/jira/browse/SCRUM-353) – **TEST - Testing** (under bug [SCRUM-350](https://soen341.atlassian.net/jira/browse/SCRUM-350)), resolving recruiter-side resume viewing/download UI and testing issues.
- I also verified **ESLint and Jest unit/integration test suites** across both frontend and backend workspaces so that all linters, unit tests, integration tests, and SonarCloud Quality Gate checks passed cleanly.

## Peer Review & Collaboration:
- I reviewed [SCRUM-339](https://soen341.atlassian.net/jira/browse/SCRUM-339) – Job Application Submission and Tracking via subtask [SCRUM-382](https://soen341.atlassian.net/jira/browse/SCRUM-382) (DEV - Reviewer 2) (PR: https://github.com/Hinduino/CareerConnect/pull/72), verifying application submission refactoring, status tracking, and regression test suites.
- I reviewed [SCRUM-347](https://soen341.atlassian.net/jira/browse/SCRUM-347) – Integrate SonarQube for Continuous Code Quality Inspection via subtask [SCRUM-362](https://soen341.atlassian.net/jira/browse/SCRUM-362) (DEV - REVIEW 2) (PR: https://github.com/Hinduino/CareerConnect/pull/66), verifying SonarCloud CI integration, security vulnerability rules, and code quality checks.
- I coordinated pull request reviews and branch conflict resolutions in Microsoft Teams following the Team Process Definition, linking Jira stories and subtasks with GitHub PRs (#66, #69, #71, and #72).
- I worked with team members to test cross-role workflows end-to-end (candidate application submission, withdrawal, and offer decline flows; recruiter interview scheduling, due date reminders, status updates, and resume downloads) and verified compatibility across the frontend, backend, database, CI pipeline, and SonarCloud.

## Meetings & Administration:
- I attended team meetings and participated in discussions regarding Sprint 4 refactoring tasks, branch consolidation, unit/integration test coverage, and SonarCloud Quality Gate compliance.
- I updated Jira subtask progress, maintained traceability between Jira stories and GitHub pull requests, and resolved merge conflicts across feature branches (`feat/scrum-341-notifications-deadlines-interviews`, `refactor/SCRUM-340-recruiter-dashboard`, and `main`).
- I compiled and maintained my individual Sprint 4 AI Usage Logs with prompts, validation evidence, and reflections, and prepared my personal Sprint 4 PDF report in my AI_Log subdirectory.
- I prepared and verified my implemented features for the Sprint 4 demonstration and contributed to the Sprint 4 Contribution Log ([SCRUM-396](https://soen341.atlassian.net/jira/browse/SCRUM-396) under [SCRUM-348](https://soen341.atlassian.net/jira/browse/SCRUM-348)) and final deliverables.

## Capacity:
- Worked for 20h/week.

# Team Member: Thanh Samdara Thach

## Tasks Completed

* [SCRUM-357](https://soen341.atlassian.net/jira/browse/SCRUM-357) – Create SonarQube Account: Created and configured the SonarQube Cloud account to enable continuous code quality analysis for the project.

* [SCRUM-347](https://soen341.atlassian.net/jira/browse/SCRUM-347) – Integrate SonarQube for Continuous Code Quality Inspection: Integrated SonarQube into the CI/CD pipeline to automatically detect bugs, code smells, security vulnerabilities, and monitor code coverage and quality gates across branches. [PR LINK](https://github.com/Hinduino/CareerConnect/pull/68)

* [SCRUM-337](https://soen341.atlassian.net/jira/browse/SCRUM-337) – User Authentication and Profile Management: Refactored authentication, profile, and resume management functionalities to improve security, maintainability, and reusability. Implemented the missing feature allowing recruiters to view applicants' professional profiles directly from their applications. Added unit and integration tests and addressed SonarQube coverage issues. 1. [PR LINK](https://github.com/Hinduino/CareerConnect/pull/68) 2. [PR LINK](https://github.com/Hinduino/CareerConnect/pull/74)

## Peer Review & Collaboration

* [SCRUM-350](https://soen341.atlassian.net/jira/browse/SCRUM-350) – Fix Resume for Recruiter: Reviewed the removal of resume management functionalities for recruiters and verified the corresponding frontend and backend access restrictions. [PR LINK](https://github.com/Hinduino/CareerConnect/pull/67)

* [SCRUM-338](https://soen341.atlassian.net/jira/browse/SCRUM-338) – Job Search and Listings: Reviewed improvements to job search, keyword and location filtering, input validation, job listings, and automated testing. [PR LINK](https://github.com/Hinduino/CareerConnect/pull/73)

* [SCRUM-341](https://soen341.atlassian.net/browse/SCRUM-341) – Notifications and Analytics: Reviewed notification functionalities, including application status updates, interview invitations, deadline reminders, and frontend/backend integration. [PR LINK](https://github.com/Hinduino/CareerConnect/pull/71)

* Collaborated with team members to identify bugs, address code quality issues, improve test coverage, and ensure compatibility between existing functionalities.

## Meetings & Administration

* Served as Scrum Master, overseeing sprint planning, task distribution, and development progress.

* Backend, Frontend, DevOps, QA

* Attended team meetings and participated in discussions regarding Sprint 4 deliverables, refactoring, automated testing, and SonarQube quality requirements.

* Maintained the Jira board and GitHub issues by tracking assignments, reviewing completed stories, and updating task statuses.

* Supported quality assurance through functional testing, peer reviews, continuous code inspection, and CI/CD improvements.

## Capacity

* 21 hours per week.


# Team Member: Hind Houfaidi

## 1. Tasks Completed

- **Job Application Submission and Tracking (SCRUM-339):** Completed frontend and backend refactoring (SCRUM-379) of application submission, resume selection, cancellation, status tracking, and application history. Improved maintainability, error handling, input validation, authorization, and frontend/backend consistency. Corrected application history retrieval, improved asynchronous API handling, and strengthened duplicate application prevention. Resolved two blocker-level NoSQL injection vulnerabilities in `applicationqueries.js` through strict MongoDB ObjectId validation.
  - **Jira:** [[SCRUM-339]https://soen341.atlassian.net/browse/SCRUM-339
  - **Jira:** [[SCRUM-379]https://soen341.atlassian.net/jira/browse/SCRUM-379
  - **PR #72:** https://github.com/Hinduino/CareerConnect/pull/72

- **SonarQube Account Creation (SCRUM-357):** Completed SCRUM-359 by creating a SonarQube account to support continuous code quality inspection, security analysis, and test coverage monitoring.
  - **Jira:** https://soen341.atlassian.net/jira/browse/SCRUM-359 [Parent[SCRUM-357]]

- **Sprint 4 Contribution Documentation (SCRUM-348):** Coordinated contribution log preparation and documented individual development, testing, security improvements, and peer reviews.
  - **Jira:** [[SCRUM-348]https://soen341.atlassian.net/browse/SCRUM-348

- **Sprint 4 Submission (SCRUM-336):** Responsible for coordinating the final sprint submission, reviewing deliverables, and ensuring submission requirements are satisfied.
  - **Jira:** [[SCRUM-336] https://soen341.atlassian.net/browse/SCRUM-336

## 2. Testing & Validation

- **Job Application Unit and Integration Testing (SCRUM-392):** Added 50 automated tests covering application submission, cancellation, resume association, status tracking, invalid inputs, unauthorized access, duplicate applications, and error handling.
  - **Test results:** 716/716 passed (233 frontend and 483 backend).
  - **Frontend coverage:** Statements 77.37%, branches 66.72%, functions 75.70%, lines 77.77%.
  - **Backend coverage:** Statements 90.36%, branches 84.04%, functions 97.14%, lines 90.26%.
  - **Application-specific coverage:** `applicationqueries.js` 100% across all metrics; line coverage of `applicationRoutes.js` 93.46%, `JobDetail.jsx` 92.76%, and `ApplicationHistory.jsx` 97.87%.
  - **ESLint:** Passed on both frontend and backend.
  - **Jira:** [[SCRUM-392] https://soen341.atlassian.net/jira/browse/SCRUM-392
  - **PR #72:** https://github.com/Hinduino/CareerConnect/pull/72

- **Functional, Acceptance, and Regression Testing (SCRUM-380):** Validated application submission, resume selection and downloading, duplicate prevention, cancellation, reapplication, application history, status updates, and offer decline using job seeker and recruiter accounts. All 14 manual testing scenarios passed.
  - **Jira:** [[SCRUM-380] https://soen341.atlassian.net/jira/browse/SCRUM-380
  - **PR #72:** https://github.com/Hinduino/CareerConnect/pull/72

- **SonarQube Security and Code Quality Validation (SCRUM-339):** Resolved two blocker-level NoSQL injection vulnerabilities. Verified a passing Quality Gate with zero new issues, security hotspots, and code duplication at the last confirmed analysis. Added targeted tests to improve new-code coverage.
  - **Jira:** [[SCRUM-339] https://soen341.atlassian.net/browse/SCRUM-339
  - **PR #72:** https://github.com/Hinduino/CareerConnect/pull/72

## 3. Peer Reviews Completed

- **SonarQube Integration (SCRUM-347):** Completed DEV Review 1 (SCRUM-361), reviewing SonarQube integration into the GitHub Actions CI/CD pipeline and automated code quality validation.
  - **Jira:** [[SCRUM-361] https://soen341.atlassian.net/jira/browse/SCRUM-361
  - **PR #66:** https://github.com/Hinduino/CareerConnect/pull/66

- **Fix Resume for Recruiter (SCRUM-350):** Completed DEV Review 2 (SCRUM-355), reviewing recruiter resume UI corrections, database cleanup, and access restrictions.
  - **Jira:** [[SCRUM-355] https://soen341.atlassian.net/jira/browse/SCRUM-355
  - **PR #67:** https://github.com/Hinduino/CareerConnect/pull/67

- **AI-Enhanced Features (SCRUM-342):** Completed DEV Review 1 (SCRUM-363), reviewing AI resume feedback, job matching, and chatbot refactoring. Assisted in addressing three SonarQube log injection vulnerabilities in `aiResponseUtils.js` and `chatService.js`.
  - **Jira:** [[SCRUM-363] https://soen341.atlassian.net/jira/browse/SCRUM-363
  - **PR #70:** https://github.com/Hinduino/CareerConnect/pull/70

- **Recruiter Dashboard and Job Posting Management (SCRUM-340):** Completed DEV Review 1 (SCRUM-385), reviewing refactoring, application filtering, automated testing, and SonarQube results. Provided technical feedback regarding Vite environment variables and API URL configuration.
  - **Jira:** [[SCRUM-385] https://soen341.atlassian.net/browse/SCRUM-385
  - **PR #69:** https://github.com/Hinduino/CareerConnect/pull/69

- **Job Search and Listings (SCRUM-338):** Completed DEV Review 2 (SCRUM-370), reviewing seven modified frontend and backend files covering expired job filtering, dynamic categories, keyword search, input sanitization, error handling, and automated tests.
  - **Jira:** [[SCRUM-370] https://soen341.atlassian.net/jira/browse/SCRUM-370
  - **PR #73:** https://github.com/Hinduino/CareerConnect/pull/73

**Meetings & Administration:**

- Participated in team meetings and coordinated Sprint 4 development, testing, and integration activities.
- Updated Jira task statuses, acceptance criteria, and testing requirements.
- Coordinated GitHub pull request reviews and communicated testing results and technical findings.
- Assisted teammates in resolving SonarQube security vulnerabilities and code quality issues.
- Prepared testing evidence, coverage reports, and individual contribution and AI usage documentation.
- Coordinated final sprint documentation and submission preparation (SCRUM-348 and SCRUM-336).

## Capacity

- **23 hours/week.**