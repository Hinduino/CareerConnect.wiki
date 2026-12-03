### CareerConnect centralizes the recruitment lifecycle for both **Job Seekers** and **Recruiters**, combining core job-tracking workflows with Generative AI assistance. Here are all the Feature Descriptions:


## 1. User Authentication, Profiles & Resume Management
* **Secure Registration & Login:** Separate Login and Sign Up modes with email normalization, format validation, password complexity and confirmation checks, `bcryptjs` hashing, and JWT-based session management. Users select their role (**Job Seeker** or **Recruiter**) during registration and receive a tailored workspace.
* **Professional Profiles:** Both job seekers and recruiters can create, view, and update their profile information. Recruiters can also view an applicant's professional profile directly from submitted applications (restricted to authorized applications).
* **Resume Management (Job Seekers Only):** Job seekers can upload, view, download, replace, and delete resumes (PDF, DOC, DOCX) stored securely within their user profile. Resume UI and API endpoints are strictly restricted from recruiter accounts.



## 2. Job Search & Listing Interface
* **Public & Authenticated Browsing:** Visitors and logged-in job seekers can browse open postings in the **Find Jobs** feed (`JobList`) and open detailed job descriptions (`JobDetail`). Unauthenticated visitors clicking **Apply Now** are guided to log in first.
* **Dynamic Search & Filtering:** Supports keyword search across job title, company, description, and requirements, combined with location filtering and a dynamic category dropdown generated from existing postings.
* **Lifecycle & Usability Enhancements:** Automatically hides archived and expired postings (`dueDate` passed), displays **"Apply by"** deadlines on job cards, and provides distinct empty states ("no matching results" vs. "no open jobs") with a one-click **Clear filters** button.



## 3. Job Application Submission & Status Tracking
* **Application Submission:** Job seekers can apply directly from a job posting using their uploaded resume, receiving immediate confirmation. Duplicate applications to the same active posting are blocked.
* **Full Status Lifecycle:** Applications progress through `Applied`, `Under Review`, `Interview`, `Offered`, `Rejected`, `Offer Declined`, and `Cancelled`, with full status history recorded in MongoDB. Once an interview is scheduled, status transitions enforce forward-only progression past `Interview`.
* **Candidate Controls:** Job seekers can view all submissions in reverse chronological order in **My Applications**, inspect full job details and scheduled interview dates, withdraw active applications, or decline a job offer (`Offer Declined` is tracked separately from `Rejected` for accurate reporting).



## 4. Recruiter Dashboard & Job Posting Management
* **Centralized Posting Management:** Recruiters can create, edit, delete, and archive/unarchive their own job postings from a unified table displaying location, category, optional application **Due Date**, live applicant counts, and Active/Archived status badges.
* **Archive Enforcement & Ownership Protection:** Archiving a posting hides it from public search and blocks new applications (`400 Bad Request`) while preserving existing applicant records. Strict ownership authorization ensures recruiters can only manage their own postings and candidates.
* **Applications Inbox & Candidate Review:** Recruiters can review candidates in a centralized **Applications** view or per-posting drilldown, search by applicant name/email/job title, filter by status and application date, sort submissions (including first-come, first-served), download candidate resumes, view applicant profiles, and update statuses—including scheduling interview dates/times via an interactive modal.



## 5. Saved Jobs & Favourites
* **One-Click Bookmarking:** Logged-in job seekers can toggle **☆ Save Job / ★ Saved** on both the job search feed and job detail pages, persisted atomically in MongoDB.
* **Dedicated Saved Jobs Workspace:** A **Saved Jobs** tab in the Job Seeker sidebar lists all bookmarked roles with quick links to view details, apply, or remove saved postings, and integrates with upcoming deadline reminders.



## 6. Notifications, Reminders & Analytics Dashboard
* **In-App Notification Center:** A real-time notification bell in the navigation bar displays unread badge counts and supports marking individual alerts or all notifications as read.
  * **Job Seeker Alerts:** Status updates, dedicated **Interview Invitation** notifications containing the scheduled date and time, and automated **7-, 3-, and 1-day** reminders for upcoming application deadlines (including saved jobs) and scheduled interviews.
  * **Recruiter Alerts:** New application received, candidate offer declined, and candidate application withdrawn.
* **Job Seeker Analytics Dashboard:** Embedded in **My Applications**, providing:
  * **KPI Cards:** *Total Applications*, *Active in Pipeline*, *Offers Extended*, and *Recruiter Response Rate*.
  * **Visual Status Breakdown:** Segmented breakdown across all application states (distinguishing `Offer Declined` from `Rejected`).
  * **Activity Over Time Chart:** Tracks application submission volume across time buckets and updates dynamically as candidates apply or respond to offers.



## 7. AI-Enhanced Features
Powered by the backend Kilo AI integration with graceful error handling and fallback states:
* **AI Career Assistant Chatbot:** An in-app conversational assistant that helps users navigate CareerConnect, answer job-search questions, and analyze shared resume documents or database context directly within the chat interface.
* **AI-Powered Resume Feedback:** Extracts text from a job seeker's uploaded PDF/DOC/DOCX resume and generates actionable improvement recommendations without modifying the original file. Safely rejects unreadable or image-only scanned PDFs with clear user feedback.
* **AI Job Matching & Recommendations:** Evaluates a job seeker's profile and resume against active, non-expired job postings to surface tailored job cards supporting direct view, save, and apply workflows.



## 8. Iterative Delivery Across Sprints

| Sprint | Key Focus & Delivered Capabilities |
| :--- | :--- |
| **Sprint1** | Repository & Agile setup (GitHub + Jira), React/Vite frontend shell, Node/Express server & health route, MongoDB/Mongoose models & `queries/` architecture, initial JWT/bcrypt auth, and initial resume upload. |
| **Sprint2** | Enhanced login/signup validation, User Profile & embedded Resume management, Job Search & Listing interface, initial Application submission & tracking, initial Recruiter Dashboard, CI testing pipeline, and initial AI Chatbot. |
| **Sprint3** | Full Recruiter Posting Management (create/edit/archive/drilldown), Application History & Analytics Dashboard, Saved Jobs/Favourites, In-App Notifications, AI Resume Feedback, and AI Job Recommendations. |
| **Sprint4** | Refactoring & hardening across all modules, SonarQube Cloud CI integration & security fixes (NoSQL/regex/log injection), non-blocking notifications with deduplication, posting due dates & 7/3/1-day deadline reminders, interview scheduling modal, recruiter view of applicant profiles, and expanded unit/integration test suites. |