# CareerConnect: Sprint 3 Summary Report
## Sprint Objectives
Our Sprint 3 objectives were to finalize core CareerConnect functionalities, enhance software quality
via rigorous CI/CD testing, and introduce Generative AI. Key goals included deploying robust user
dashboards, establishing real-time notifications, and integrating AI-powered resume feedback and job
matching.
## Features and Functionality Implemented
* Recruiter Dashboard: Full CRUD operations for job postings, archive lifecycle management, application filtering, and resume downloads. 
* Application Analytics: Dedicated job seeker dashboard featuring a reverse-chronological history, status badges, withdrawal options, and KPI metric cards.
* Notifications & Favorites: Real-time alerts for application updates and interactive "Save Job" bookmarks managed in a dedicated view.
* AI Insights: Deployed an AI Chatbot providing tailored resume feedback and intelligent, profilebased job matching recommendations.
* Public Browsing: Fixed public job browsing flows and enforced clean authentication redirects prior to application submission.

## Team Innovation and Original Features
We built an Advanced Job Seeker Analytics Dashboard directly into the candidate workspace, featuring visual status breakdowns and dynamic application timeline charts that sync with database records. Additionally, our Generative AI feature provides instant, context-aware job matching and resume tailoring directly within the user's profile, boosting candidate competitiveness.

## Challenges and Resolutions
Meeting strict Continuous Integration (CI) test coverage thresholds while merging complex frontend and backend features caused temporary pipeline  failures. We resolved this by collaboratively writing comprehensive Jest unit and integration test suites (covering Mongoose queries and API endpoints)
and refactoring React components to eliminate ESLint errors, achieving a cleanly passing pipeline. 

## Team Contributions
#### Everyone: 
Performed testing, PR reviews and pipeline validation.
#### Thanh Samdara Thach (Scrum Master): 
Managed Jira & planning, resolved many bugs, removed deprecated UI, refactored databases and code, and implemented test coverage in pipeline.
#### Hind Houfaidi: 
Developed application tracking, role-based navigation, and recruiter dashboards; fixed UI issues, performed testing and PR reviews, and managed GitHub, team coordination, and documentation.
#### Kavya Patel: 
Developed Applicant History, Recruiter dashboards, Advanced Analytics, Saved Jobs, and Notifications. Fixed schemas, and wrote Summary Report.
#### Johnny Quach: 
Led CI testing with extensive unit and integration tests. Implemented core AI Chatbot, resume feedback, and job matching features, contribution management.
#### Nazila Hoche Abdi: 
Led QA testing with 150+ automated tests. Resolved critical AI API bugs and regressions, secured CI pipeline stability & data refactor. Contribution management & meeting minutes.

### Repository Reference
* GitHub Repository: https://github.com/Hinduino/CareerConnect
* JIRA Board: https://soen341.atlassian.net/jira/software/projects/SCRUM/boards/