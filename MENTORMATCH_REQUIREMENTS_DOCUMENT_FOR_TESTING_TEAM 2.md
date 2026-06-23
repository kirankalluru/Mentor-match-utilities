# MentorMatch Requirement Document for Testing Team

Prepared on: 2026-06-23

## 1. Purpose

This document defines the testable requirements for the MentorMatch project. It is intended for manual testers, automation testers, API testers, database testers, and the QA lead. Test cases, scenarios, RTM entries, defect reports, and automation scripts should be prepared against the requirement IDs in this document.

## 2. Project Overview

MentorMatch is a mentor-student connection platform. Students can register, complete a profile, browse mentors, request mentoring sessions, track session status, receive notifications, and submit reviews after completed sessions. Mentors can maintain their profile, manage availability, respond to session requests, complete sessions, view reviews, and receive notifications. Admin users can monitor the platform, manage users, manage sessions, review feedback, and send broadcast notifications.

## 3. User Roles

| Role | Description | Main Access |
| --- | --- | --- |
| Unauthenticated user | User who has not logged in. | Login, registration, and public mentor/review pages only. |
| Student | Learner looking for mentor support. | Student dashboard, profile, mentor browsing, session booking, reviews, notifications. |
| Mentor | Expert who provides mentoring sessions. | Mentor dashboard, profile, availability, sessions, reviews, notifications. |
| Admin | Platform administrator. | Admin dashboard, user management, session management, review management, broadcasts, reports. |

## 4. Test Environment Requirements

| Area | Requirement |
| --- | --- |
| Frontend local URL | Application should run at `http://localhost:4200`. |
| Backend local URL | Backend should run at `http://localhost:8081`. |
| API base URL | Local API base should be `http://localhost:8081/api`. |
| Database | MySQL/MariaDB-compatible database should be available. |
| Authentication | JWT-based authentication should be used for protected APIs. |
| API documentation | Swagger/API documentation should be available through `/swagger-ui.html` and `/api-docs`. |
| Seed users | Admin, student, and mentor seed users should be available for testing if database initialization is enabled. |

Seed user credentials:

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@mentormatch.com` | `Admin@1234` |
| Student | `student@mentormatch.com` | `Student@1234` |
| Mentor | `mentor@mentormatch.com` | `Mentor@1234` |

## 5. Functional Requirements

### 5.1 Authentication and Authorization

| Req ID | Requirement | Priority | Acceptance Criteria |
| --- | --- | --- | --- |
| REQ-AUTH-001 | The system shall allow a user to register as a student. | P0 | Student registration creates an active user and a student profile. |
| REQ-AUTH-002 | The system shall allow a user to register as a mentor. | P0 | Mentor registration creates an active user and a mentor profile. |
| REQ-AUTH-003 | The system shall reject public admin registration. | P0 | Registration with admin role is blocked and no admin user is created. |
| REQ-AUTH-004 | The system shall reject duplicate email registration. | P0 | Duplicate email registration returns an error and does not create a second user. |
| REQ-AUTH-005 | The system shall allow valid users to log in with email and password. | P0 | Valid credentials return access token, refresh token, and user data. |
| REQ-AUTH-006 | The system shall reject invalid login attempts. | P0 | Invalid email/password displays or returns an authentication error. |
| REQ-AUTH-007 | The system shall redirect users after login based on role. | P0 | Student goes to student area, mentor to mentor dashboard, admin to admin dashboard. |
| REQ-AUTH-008 | The system shall protect role-specific routes. | P0 | Users cannot access another role's frontend pages through direct URL entry. |
| REQ-AUTH-009 | The system shall protect role-specific backend APIs. | P0 | Non-authorized users receive forbidden/unauthorized responses for restricted APIs. |
| REQ-AUTH-010 | The system shall clear authentication data on logout. | P1 | Access token, refresh token, and user data are removed from browser storage. |
| REQ-AUTH-011 | The system shall refresh expired access tokens using refresh tokens. | P1 | A valid refresh token produces a new access token without forcing logout. |
| REQ-AUTH-012 | The system shall block login for inactive users. | P0 | Disabled users cannot log in even with valid credentials. |

### 5.2 Student Module

| Req ID | Requirement | Priority | Acceptance Criteria |
| --- | --- | --- | --- |
| REQ-STU-001 | The system shall show a student dashboard after student login. | P0 | Dashboard loads profile data, session counts, and recent sessions. |
| REQ-STU-002 | The system shall allow students to view their profile. | P0 | Student profile fields are loaded from the backend. |
| REQ-STU-003 | The system shall allow students to update profile details. | P0 | Headline, current role, goals, and interests are saved and reloaded correctly. |
| REQ-STU-004 | The system shall redirect students with incomplete profiles to profile completion. | P1 | A student with blank required profile details is directed to profile page. |
| REQ-STU-005 | The system shall allow students to browse mentors. | P0 | Mentor list loads available active mentors. |
| REQ-STU-006 | The system shall allow students to filter mentors by industry. | P1 | Mentor results match the selected industry. |
| REQ-STU-007 | The system shall allow students to filter mentors by skill. | P1 | Mentor results match the selected skill. |
| REQ-STU-008 | The system shall allow students to filter mentors by minimum rating. | P1 | Mentor results have ratings greater than or equal to the selected rating. |
| REQ-STU-009 | The system shall allow students to view mentor details. | P0 | Mentor bio, industry, skills, availability, rating, and rate are displayed. |
| REQ-STU-010 | The system shall allow students to view their session list. | P0 | Student sees only their own sessions. |
| REQ-STU-011 | The system shall allow students to filter sessions by status. | P1 | Session tabs/counts correctly reflect pending, accepted, completed, rejected, and cancelled sessions. |
| REQ-STU-012 | The system shall allow students to cancel eligible sessions. | P1 | Pending or accepted sessions are changed to cancelled and the mentor is notified if required. |
| REQ-STU-013 | The system shall allow students to view notifications. | P1 | Student notification list loads read and unread notifications. |
| REQ-STU-014 | The system shall allow students to mark notifications as read. | P1 | Selected notification or all notifications become read. |
| REQ-STU-015 | The system shall allow students to delete their profile/account if supported. | P2 | Student data is removed or deactivated according to backend behavior, and user is logged out. |

### 5.3 Mentor Module

| Req ID | Requirement | Priority | Acceptance Criteria |
| --- | --- | --- | --- |
| REQ-MEN-001 | The system shall show a mentor dashboard after mentor login. | P0 | Dashboard loads mentor profile, session data, review data, and notification count. |
| REQ-MEN-002 | The system shall allow mentors to view their profile. | P0 | Mentor profile data loads from the backend. |
| REQ-MEN-003 | The system shall allow mentors to update profile details. | P0 | Bio, industry, hourly rate, skills, and availability are saved and reloaded correctly. |
| REQ-MEN-004 | The system shall allow mentors to update availability. | P0 | Available mentors appear in search; unavailable mentors do not appear in available mentor results. |
| REQ-MEN-005 | The system shall allow mentors to view assigned session requests. | P0 | Mentor sees only sessions assigned to them. |
| REQ-MEN-006 | The system shall allow mentors to accept pending sessions. | P0 | Session status changes to accepted and meeting link is saved. |
| REQ-MEN-007 | The system shall allow mentors to reject pending sessions with a reason. | P1 | Session status changes to rejected and reason is saved. |
| REQ-MEN-008 | The system shall allow mentors to cancel eligible sessions with a reason. | P1 | Session status changes to cancelled and reason is saved. |
| REQ-MEN-009 | The system shall allow mentors to mark accepted sessions as completed. | P0 | Session status changes to completed and student can submit review. |
| REQ-MEN-010 | The system shall allow mentors to view reviews received. | P1 | Mentor sees only reviews submitted for them. |
| REQ-MEN-011 | The system shall allow mentors to view and mark notifications as read. | P1 | Mentor notifications update read/unread status correctly. |
| REQ-MEN-012 | The system shall allow mentors to delete their profile/account if supported. | P2 | Mentor profile is removed or deactivated according to backend behavior. |

### 5.4 Session Management

| Req ID | Requirement | Priority | Acceptance Criteria |
| --- | --- | --- | --- |
| REQ-SES-001 | The system shall allow students to request a mentoring session. | P0 | A pending session is created for the selected mentor and student. |
| REQ-SES-002 | The session request shall include topic, message, plan type, occurrence count, scheduled date/time, and duration. | P0 | Submitted values are stored correctly in the session record. |
| REQ-SES-003 | The system shall support session statuses. | P0 | Status can be pending, accepted, rejected, cancelled, or completed. |
| REQ-SES-004 | The system shall notify the mentor when a student books a session. | P1 | Mentor receives a notification after booking. |
| REQ-SES-005 | The system shall notify the student when a mentor accepts, rejects, cancels, or completes a session. | P1 | Student receives the correct notification for each mentor action. |
| REQ-SES-006 | The system shall prevent users from modifying sessions they do not own. | P0 | Student/mentor cannot update another user's session through UI or API. |
| REQ-SES-007 | The system shall prevent invalid status transitions. | P0 | Completed, rejected, or cancelled sessions cannot be incorrectly accepted or completed again. |
| REQ-SES-008 | The system shall save meeting links for accepted sessions. | P1 | Student can see meeting link after mentor accepts the session. |
| REQ-SES-009 | The system shall save rejection or cancellation reasons. | P1 | Reason is visible where the UI/API exposes session details. |
| REQ-SES-010 | The system shall handle recurring session data if plan type and occurrence count are provided. | P2 | Total occurrence count is stored and occurrence behavior is documented or implemented. |

### 5.5 Reviews and Ratings

| Req ID | Requirement | Priority | Acceptance Criteria |
| --- | --- | --- | --- |
| REQ-REV-001 | The system shall allow students to review completed sessions. | P0 | Review can be submitted only after session completion. |
| REQ-REV-002 | The system shall require a rating between 1 and 5. | P0 | Ratings outside 1-5 are rejected. |
| REQ-REV-003 | The system shall allow optional review comments. | P1 | Comment is saved when provided. |
| REQ-REV-004 | The system shall prevent duplicate reviews for the same session by the same student. | P0 | Second review attempt is rejected. |
| REQ-REV-005 | The system shall recalculate mentor average rating after review submission. | P1 | Mentor rating reflects the average of all valid reviews. |
| REQ-REV-006 | The system shall notify mentors when a review is submitted. | P1 | Mentor receives notification after student review. |
| REQ-REV-007 | The system shall allow mentors to view their own reviews. | P1 | Mentor cannot see unrelated mentor reviews in their private view. |
| REQ-REV-008 | The system shall allow public or student-facing mentor review viewing where supported. | P2 | Mentor detail/review API returns the correct reviews for that mentor. |

### 5.6 Notifications

| Req ID | Requirement | Priority | Acceptance Criteria |
| --- | --- | --- | --- |
| REQ-NOT-001 | The system shall create notifications for session booking. | P1 | Mentor receives notification when a student books a session. |
| REQ-NOT-002 | The system shall create notifications for mentor session actions. | P1 | Student receives notifications for accept, reject, cancel, and complete actions. |
| REQ-NOT-003 | The system shall create notifications for review submission. | P1 | Mentor receives notification after review submission. |
| REQ-NOT-004 | The system shall show unread notification count. | P1 | Count matches unread notifications in the database. |
| REQ-NOT-005 | The system shall allow users to mark a notification as read. | P1 | Notification read status changes to true. |
| REQ-NOT-006 | The system shall allow users to mark all notifications as read. | P1 | All notifications for the logged-in user become read. |
| REQ-NOT-007 | The system shall prevent users from updating another user's notifications. | P0 | Unauthorized notification access/update is rejected. |
| REQ-NOT-008 | The system shall support real-time notification delivery where WebSocket configuration is correct. | P2 | WebSocket connects successfully and notification appears without page refresh. |

### 5.7 Admin Module

| Req ID | Requirement | Priority | Acceptance Criteria |
| --- | --- | --- | --- |
| REQ-ADM-001 | The system shall show admin dashboard overview. | P0 | Admin can view platform stats, top mentors, and recent sessions. |
| REQ-ADM-002 | The system shall allow admin to view users. | P0 | Admin can view student and mentor users with role filtering. |
| REQ-ADM-003 | The system shall allow admin to view user details. | P1 | Admin can open a selected user's details. |
| REQ-ADM-004 | The system shall allow admin to activate or deactivate users. | P0 | Inactive users cannot log in, and inactive mentors do not appear in available mentor search. |
| REQ-ADM-005 | The system shall allow admin to update user roles where supported. | P1 | Role update is saved and access behavior follows the new role. |
| REQ-ADM-006 | The system shall allow admin to list sessions. | P0 | Admin can view all sessions and filter by status. |
| REQ-ADM-007 | The system shall allow admin to view session details. | P1 | Admin can inspect selected session information. |
| REQ-ADM-008 | The system shall allow admin to cancel eligible sessions. | P1 | Session status becomes cancelled unless the session is not eligible. |
| REQ-ADM-009 | The system shall allow admin to force-complete eligible sessions. | P1 | Session status becomes completed and review eligibility follows completed status. |
| REQ-ADM-010 | The system shall allow admin to delete sessions where supported. | P2 | Session is removed and related data behavior is consistent with database rules. |
| REQ-ADM-011 | The system shall allow admin to view reviews. | P0 | Admin can view all submitted reviews. |
| REQ-ADM-012 | The system shall allow admin to delete reviews. | P1 | Review is removed and mentor rating is recalculated. |
| REQ-ADM-013 | The system shall allow admin to broadcast notifications. | P1 | Notifications are created for selected target audience: students, mentors, or all non-admin users. |
| REQ-ADM-014 | The system shall restrict all admin APIs to admin users only. | P0 | Student and mentor tokens cannot access `/api/admin/**` endpoints. |

## 6. Non-Functional Requirements

| Req ID | Requirement | Priority | Acceptance Criteria |
| --- | --- | --- | --- |
| REQ-NFR-001 | The application shall be usable on common desktop browser sizes. | P1 | Pages do not overlap, break, or hide key controls on desktop viewport. |
| REQ-NFR-002 | The application shall provide basic responsive behavior. | P2 | Core screens are usable on tablet/mobile widths where supported. |
| REQ-NFR-003 | The application shall show meaningful validation or error messages. | P1 | Invalid actions display understandable feedback. |
| REQ-NFR-004 | Protected APIs shall require valid JWT tokens. | P0 | Missing, expired, or tampered tokens are rejected. |
| REQ-NFR-005 | The system shall avoid exposing unauthorized user data. | P0 | Users can access only their own profile, sessions, notifications, and private reviews unless admin. |
| REQ-NFR-006 | The application shall persist data correctly in the database. | P0 | User, profile, session, review, rating, and notification changes are saved and reload correctly. |
| REQ-NFR-007 | The application shall maintain acceptable response behavior for normal QA usage. | P2 | Login, mentor search, session list, and admin views respond without unreasonable delay in test environment. |
| REQ-NFR-008 | The application shall not show blocking browser console errors during major flows. | P1 | Smoke flows complete without uncaught runtime errors. |

## 7. Business Rules

| Rule ID | Business Rule |
| --- | --- |
| BR-001 | Only students and mentors can register publicly. |
| BR-002 | Email address must be unique for each user. |
| BR-003 | Inactive users must not be able to log in. |
| BR-004 | A student should see and manage only their own profile and sessions. |
| BR-005 | A mentor should see and manage only their own profile and assigned sessions. |
| BR-006 | Only completed sessions should be reviewable. |
| BR-007 | A student can submit only one review per session. |
| BR-008 | Review rating must be between 1 and 5. |
| BR-009 | Mentor average rating should update after review creation or deletion. |
| BR-010 | Available and active mentors should appear in student mentor search. |
| BR-011 | Unavailable or inactive mentors should not appear as bookable mentors. |
| BR-012 | Admin-only operations must not be available to students or mentors through UI or API. |
| BR-013 | Session status changes should trigger notifications to the affected user. |
| BR-014 | Broadcast notifications should not be sent to users outside the selected audience. |

## 8. Main End-to-End Requirements

### E2E-001 Student Registration to Profile Completion

The system shall allow a new student to register, log in, complete profile details, and reach the student dashboard.

Expected result:

- Student user and profile are created.
- Tokens are stored after login.
- Profile data is saved.
- Dashboard loads without blocking errors.

### E2E-002 Student Books Session With Mentor

The system shall allow a student to browse mentors, open mentor details, and create a pending session request.

Expected result:

- Mentor list and detail page load correctly.
- Session is created with `PENDING` status.
- Mentor receives notification.

### E2E-003 Mentor Accepts Session

The system shall allow a mentor to accept a pending session and provide a meeting link.

Expected result:

- Session status becomes `ACCEPTED`.
- Meeting link is saved.
- Student receives notification.

### E2E-004 Mentor Completes Session and Student Reviews

The system shall allow a mentor to complete an accepted session and allow the student to submit a review.

Expected result:

- Session status becomes `COMPLETED`.
- Student submits one valid review.
- Mentor rating is recalculated.
- Mentor receives notification.

### E2E-005 Admin Manages Platform

The system shall allow admin users to view dashboard stats, manage users, manage sessions, manage reviews, and send broadcasts.

Expected result:

- Admin actions update the database.
- Non-admin users cannot perform admin actions.
- Notifications and rating recalculation work after admin operations.

## 9. Data Requirements

| Data Entity | Required Test Verification |
| --- | --- |
| User | Unique email, encoded password, role, active status, created date. |
| Student Profile | One profile per student user, profile fields save and reload. |
| Mentor Profile | One profile per mentor user, industry, bio, hourly rate, availability, skills, rating. |
| Session | Student, mentor, topic, message, status, plan type, scheduled date/time, duration, meeting link, reason. |
| Review | Session, reviewer, reviewee, rating, comment, duplicate prevention. |
| Notification | User, title, message, link, read status, created date. |

## 10. Validation Requirements

| Area | Validation Requirement |
| --- | --- |
| Registration | Required full name, email, password, and role should be validated. Duplicate email should be rejected. Admin role should be rejected. |
| Login | Required email/password should be validated. Invalid credentials should be rejected. |
| Student profile | Required profile fields and max lengths should be validated where applicable. |
| Mentor profile | Required bio/industry, hourly rate, skills, and availability should be validated where applicable. |
| Session booking | Topic, plan type, occurrence count, scheduled date/time, and duration should be validated. |
| Mentor accept | Meeting link should be required by UI and stored by backend. |
| Reject/cancel | Reason should be captured where required by UI/business flow. |
| Review | Rating must be required and between 1 and 5. Duplicate reviews should be rejected. |
| Admin broadcast | Title/message/target audience should be required. |

## 11. API and Security Requirements

| Req ID | Requirement | Priority | Acceptance Criteria |
| --- | --- | --- | --- |
| REQ-API-001 | Public auth APIs shall be accessible without token. | P0 | Register, login, and refresh-token behavior matches design. |
| REQ-API-002 | Protected APIs shall reject requests without token. | P0 | API returns unauthorized response. |
| REQ-API-003 | Protected APIs shall reject invalid or expired tokens. | P0 | API returns unauthorized response and frontend logs out or refreshes token as appropriate. |
| REQ-API-004 | Student APIs shall be restricted to student users where applicable. | P0 | Mentor/admin cannot modify student-only data unless explicitly supported. |
| REQ-API-005 | Mentor APIs shall be restricted to mentor users where applicable. | P0 | Student/admin cannot perform mentor-only session actions unless explicitly supported. |
| REQ-API-006 | Admin APIs shall be restricted to admin users. | P0 | Student and mentor tokens cannot access admin APIs. |
| REQ-API-007 | Ownership checks shall be enforced for sessions. | P0 | Users cannot view or change sessions belonging to other users. |
| REQ-API-008 | Ownership checks shall be enforced for notifications. | P0 | Users cannot mark another user's notifications as read. |
| REQ-API-009 | API responses shall return useful status codes and messages. | P1 | Validation, not found, unauthorized, and forbidden responses are clear enough for debugging. |

## 12. Known Risk Areas for Testing

The testing team should prioritize these areas because they may contain defects or requirement gaps:

| Risk ID | Risk | Suggested Test Action |
| --- | --- | --- |
| RISK-001 | Admin backend APIs may not be restricted to admin users. | Test every `/api/admin/**` endpoint with student and mentor tokens. |
| RISK-002 | Session ownership checks may be incomplete. | Attempt session actions using wrong student and wrong mentor accounts. |
| RISK-003 | WebSocket endpoint mismatch may break real-time notifications. | Test notification delivery with page refresh and without page refresh. |
| RISK-004 | Occurrence cancellation API may be missing. | Test any UI/API flow that cancels recurring occurrences. |
| RISK-005 | Registration validation may rely heavily on frontend checks. | Test invalid registration payloads directly through API. |
| RISK-006 | Student login fallback may route to an invalid URL in some error cases. | Test profile API failure and first-login route behavior. |
| RISK-007 | Direct `/mentor` route may not redirect to dashboard. | Test direct URL entry and refresh behavior. |
| RISK-008 | Recurring sessions may store occurrence count but not create occurrence records. | Verify database behavior for weekly/monthly session booking. |
| RISK-009 | Role update may not create matching profile records. | Change roles through admin and verify login/profile behavior. |
| RISK-010 | Review deletion must recalculate mentor rating. | Delete review and verify mentor average rating in DB and UI. |

## 13. Requirement Traceability Guidance

Testing team should map every test case to at least one requirement ID.

Example:

| Requirement ID | Suggested Test Case IDs |
| --- | --- |
| REQ-AUTH-005 | TC_AUTH_001, TC_API_AUTH_001 |
| REQ-STU-005 | TC_STU_MENTOR_001, TC_UI_MENTOR_SEARCH_001 |
| REQ-SES-001 | TC_SESSION_001, TC_API_SESSION_001, TC_E2E_002 |
| REQ-REV-004 | TC_REVIEW_004, TC_API_REVIEW_DUP_001 |
| REQ-ADM-014 | TC_ADMIN_SECURITY_001, TC_API_ADMIN_NEG_001 |

## 14. Entry Criteria for Testing

- Frontend application is running.
- Backend application is running.
- Database is available and resettable.
- Required environment variables are configured.
- Seed users or equivalent test users are available.
- Testers have the frontend URL, API base URL, and database access details if DB validation is in scope.
- Smoke test can be started without environment blockers.

## 15. Exit Criteria for Testing

- P0 requirements have test cases mapped in RTM.
- Smoke testing is completed.
- Functional testing is completed for Auth, Student, Mentor, Sessions, Reviews, Notifications, and Admin.
- API security testing is completed for protected and admin endpoints.
- Critical database side effects are verified.
- All blocker and critical defects are fixed or formally accepted as known issues.
- Regression testing is completed after fixes.
- Final test execution summary, defect report, RTM, automation report, and closure report are submitted.

## 16. Deliverables Expected from Testing Team

| Deliverable | Description |
| --- | --- |
| Requirement Traceability Matrix | Maps requirements to test cases, automation, and defects. |
| Test scenarios | High-level scenarios by module and role. |
| Test cases | Detailed test steps, expected results, data, priority, and status. |
| Test data sheet | Users, mentor profiles, sessions, reviews, and notification data. |
| API collection | Postman collection for auth, student, mentor, session, review, notification, and admin APIs. |
| Automation scripts | Selenium/TestNG/Cucumber scripts for stable smoke and regression flows. |
| Defect log | Defects with severity, priority, steps, evidence, and status. |
| Test execution report | Module-wise execution summary with pass/fail/blocked counts. |
| Test closure report | Final QA summary, open risks, defect metrics, and release recommendation. |

## 17. Recommended Test Priority

P0 testing must cover:

- Login and logout.
- Registration for student and mentor.
- Admin registration rejection.
- Student dashboard/profile.
- Mentor search and mentor detail.
- Session booking.
- Mentor accept and complete session.
- Student review submission.
- Admin dashboard access.
- Admin API authorization checks.
- Session ownership security checks.
- Notification creation for major flows.

P1 testing should cover:

- Mentor reject/cancel flows.
- Student cancel flow.
- Review duplicate validation.
- Notification read/unread behavior.
- Admin user toggle.
- Admin review delete and rating recalculation.
- Mentor availability behavior.
- Token refresh behavior.

P2 testing should cover:

- Responsive layout.
- WebSocket real-time behavior.
- Recurring session occurrence behavior.
- Profile/account deletion.
- Performance sanity checks.
- Accessibility sanity checks.

