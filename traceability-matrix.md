# Requirements Traceability Matrix (RTM)

| Req ID | User Story / Requirement | Related System Feature | Verification / Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **REQ-01** | As a student, I want to enroll in available courses and access video lessons, so that I can learn at my own pace. | Course Catalog & Video Lessons | Enrollment adds course to student list within 3s; enrolled users play videos; non-enrolled users are blocked from restricted lessons. |
| **REQ-02** | As a student, I want to submit assignments and track my quiz scores, so that I can monitor my academic progress. | Quizzes, Assignment Submission & Progress Dashboard | Submitted assignments store cleanly with timestamps; quiz scores and completion states update in the learner dashboard. |
| **REQ-03** | As an instructor, I want to upload lectures and create assessments, so that I can deliver structured course content to learners. | Course Materials & Assessments | Uploaded lessons and quizzes publish to the assigned course and appear for enrolled students with expected access rules. |
| **REQ-04** | Enforce role-based access control and authenticated sessions so users only access authorized features and data. | User Authentication & Role Access | Valid logins redirect to the user dashboard; invalid passwords are rejected with an error; unauthorized role requests are blocked. |
