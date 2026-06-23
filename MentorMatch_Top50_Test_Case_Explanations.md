# MentorMatch Top 50 Test Case Explanations

This document explains the selected Top 50 test cases from `MentorMatch_Top50_Functional_Testing_Report.xlsx`. These cases were chosen because they cover the most important business flows, role-based access controls, session lifecycle, review flow, admin visibility, and all logged defects.

## Authentication and Access Control

1. **TC_AUTH_001 - Student registration with valid details**  
   This verifies that a new student can register successfully with a unique name, email, password, and Student role. It is important because student onboarding is the entry point for the platform. If this fails, students cannot access mentor discovery, booking, sessions, or reviews. Status: Pass.

2. **TC_AUTH_002 - Mentor registration with valid details**  
   This verifies that a new mentor can register with valid details and the Mentor role. It confirms that the platform can onboard mentors who will later appear in search and receive booking requests. This is a core supply-side workflow for MentorMatch. Status: Pass.

3. **TC_AUTH_004 - Malformed email and short password validation**  
   This checks whether the registration form blocks invalid email formats and weak passwords. It protects data quality and prevents bad user records from entering the system. This is an important negative test because weak frontend validation can create downstream authentication and security issues. Status: Pass.

4. **TC_AUTH_005 - Duplicate email registration rejection**  
   This verifies that the same email cannot be registered more than once. Unique email enforcement is critical for identity, login, profile ownership, and notification routing. This case was retained in the Top 50 even though not executed live because duplicate registration is a high-priority authentication rule. Status: Not Executed.

5. **TC_AUTH_006 - Public admin registration is blocked**  
   This confirms that users cannot create admin accounts from the public registration page. Only Student and Mentor roles should be available publicly. This prevents privilege escalation and protects admin-only platform functions. Status: Pass.

6. **TC_AUTH_007 - Valid admin login routes to admin dashboard**  
   This verifies that a valid admin can log in and reach the admin overview page. It confirms admin authentication, role routing, and access to platform metrics. This is essential because admin users manage users, sessions, reviews, and broadcasts. Status: Pass.

7. **TC_AUTH_008 - Invalid login attempt is rejected**  
   This validates that invalid credentials are rejected with a safe error response. During testing, the login screen could remain stuck on "Signing in..." without showing a timeout or error. This is a serious usability and reliability issue because users do not know whether authentication failed or is still processing. Status: Fail. Defect: DEF-MM-001.

8. **TC_AUTH_009 - Mentor login routes to mentor dashboard**  
   This verifies that a registered mentor can log in and reach the mentor dashboard. It confirms role-specific routing and access to mentor-only functions like session requests, reviews, profile, and notifications. Status: Pass.

9. **TC_AUTH_010 - Student login routes to profile completion or dashboard**  
   This checks that a new student is redirected to complete the profile before normal dashboard use. It verifies both authentication and profile-completion enforcement. This matters because bookings and recommendations rely on useful student profile data. Status: Pass.

10. **TC_AUTH_011 - Protected routes redirect unauthenticated users**  
    This verifies that unauthenticated users cannot directly access student, mentor, or admin dashboards. It is a core security test for frontend route protection. Status: Pass.

11. **TC_AUTH_012 - Student cannot access admin dashboard**  
    This validates role-based authorization by attempting to open an admin route as a logged-in student. The student should be redirected back to the student area. This protects admin data and administrative actions from non-admin users. Status: Pass.

12. **TC_AUTH_014 - Inactive user cannot log in**  
    This verifies that deactivated users are blocked from logging in even with valid credentials. It is important for admin account control and security enforcement. It was not executed because deactivating shared live users would be destructive. Status: Not Executed.

13. **TC_AUTH_016 - Required form semantic validation attributes**  
    This checks whether important form controls expose native attributes such as `required` and useful names. Custom validation messages worked, but inputs did not expose native required/name semantics. This is a defect because it weakens accessibility, browser validation, and automation reliability. Status: Fail. Defect: DEF-MM-003.

## Student Module

14. **TC_STU_001 - Student dashboard loads after profile completion**  
    This verifies that a student with a completed profile can access the dashboard and see session counters, recent sessions, and profile summary. It proves that login, profile completion, and dashboard data loading work together. Status: Pass.

15. **TC_STU_003 - Student profile update and persistence**  
    This validates that a student can save headline, current role, interests, and learning goals. The saved values should persist and appear on the dashboard/profile. This matters because matching and mentor context depend on profile data. Status: Pass.

16. **TC_STU_005 - Student can browse mentors**  
    This verifies that the student can open the Browse Mentors page and see available mentors. Mentor discovery is a primary student workflow and a prerequisite for booking. Status: Pass.

17. **TC_STU_009 - Mentor detail page loads correctly**  
    This checks that a student can open a mentor profile and view rating, hourly rate, industry, bio, skills, reviews, and booking option. It confirms that mentor cards lead to meaningful detail pages. Status: Pass.

18. **TC_STU_010 - Student session list shows only own sessions**  
    This verifies that the student session list is scoped to the logged-in student. It protects user privacy and prevents students from viewing unrelated session data. Status: Pass.

19. **TC_STU_013 - Student notifications list**  
    This validates that student notifications display titles, timestamps, messages, and meeting-link information after mentor actions. Notifications are important because they inform students about accepted and completed sessions. Status: Pass.

20. **TC_STU_014 - Student can mark all notifications as read**  
    This verifies that the unread notification count clears when the student clicks "Mark all as read." It confirms notification state management and improves usability by keeping the badge count accurate. Status: Pass.

## Mentor Module

21. **TC_MEN_001 - Mentor dashboard loads after login**  
    This verifies that the mentor dashboard loads with request counts, active sessions, completed sessions, average rating, and recent requests. It confirms that the mentor workspace is available after authentication. Status: Pass.

22. **TC_MEN_002 - Mentor profile view/edit form**  
    This checks whether the mentor can open profile editing fields such as industry, hourly rate, bio, skills, availability, save, and delete controls. Mentor profile completeness affects search visibility and student booking decisions. Status: Pass.

23. **TC_MEN_005 - Mentor sees assigned requests only**  
    This verifies that a mentor sees only session requests assigned to them. It protects student/mentor privacy and enforces ownership in the mentor workflow. Status: Pass.

24. **TC_MEN_006 - Mentor accepts pending session with meeting link**  
    This validates that a mentor can accept a session only after adding a meeting link. It confirms the accepted status transition, meeting-link persistence, and notification to the student. Status: Pass.

25. **TC_MEN_009 - Mentor completes accepted session**  
    This verifies that an accepted session can be marked completed by the mentor. Completion is critical because it unlocks student review submission. Status: Pass.

26. **TC_MEN_011 - Mentor notifications and unread count**  
    This validates that the mentor receives a notification and count after a student books a session. It confirms that booking events reach the mentor side. Status: Pass.

## Session and Booking Flow

27. **TC_SES_001 - Student can request a mentoring session**  
    This verifies that the student can submit a session request from the mentor detail page. It covers the core booking workflow and creates the pending session that drives mentor actions. Status: Pass.

28. **TC_SES_002 - Booking form required fields and disabled submit**  
    This checks that the Send Session Request button remains disabled until required booking data is entered. It prevents incomplete session records and improves form reliability. Status: Pass.

29. **TC_SES_003 - Session record stores submitted data**  
    This verifies that the submitted topic, date, time, duration, plan type, mentor, and status display correctly in session views. It confirms that booking data persists and appears consistently across student/admin screens. Status: Pass.

30. **TC_SES_005 - Student notification on mentor accept and complete**  
    This validates that a student receives notifications when the mentor accepts and completes a session. It checks the event-driven communication between mentor actions and student alerts. Status: Pass.

31. **TC_SES_006 - Session ownership restrictions**  
    This verifies that users cannot view or modify sessions they do not own. This is a high-priority security test, especially for APIs and direct-route access. It was retained as a Top 50 case even though direct API ownership testing was not executed. Status: Not Executed.

32. **TC_SES_007 - Invalid session status transitions are blocked**  
    This checks that completed sessions do not continue exposing actions such as accept, reject, or complete again. It protects workflow integrity and avoids duplicate or impossible state changes. Status: Pass.

33. **TC_SES_008 - Meeting link visible after acceptance**  
    This verifies that the meeting link entered by the mentor is saved and visible to the correct users. It is important because the accepted session is not useful unless the student can access the meeting link. Status: Pass.

## Reviews and Ratings

34. **TC_REV_001 - Review allowed only after completed session**  
    This verifies that "Leave a Review" appears only for completed sessions and not for pending sessions. It enforces the business rule that only completed sessions are reviewable. Status: Pass.

35. **TC_REV_002 - Rating is required**  
    This checks that the review cannot be submitted until a rating is selected. It protects review data quality and ensures ratings are always available for mentor average calculation. Status: Pass.

36. **TC_REV_004 - Rating value 5 and optional comment**  
    This validates the upper boundary of the rating scale and confirms that an optional comment can be submitted. It proves that a normal positive review can be saved successfully. Status: Pass.

37. **TC_REV_005 - Ratings outside 1 to 5 are rejected**  
    This verifies the lower and upper invalid boundaries such as rating 0 or 6. The UI limits visible choices, but direct API validation is still important. This was not executed because it requires direct API testing. Status: Not Executed.

38. **TC_REV_006 - Duplicate review prevention**  
    This verifies that once a completed session is reviewed, the action changes to "Reviewed" and the student cannot submit another review for the same session. This protects rating accuracy and prevents duplicate feedback. Status: Pass.

39. **TC_REV_007 - Mentor average rating recalculates after review**  
    This validates that the mentor average rating updates after a student submits a review. It matters because rating affects mentor ranking, discovery, and trust. Status: Pass.

40. **TC_REV_008 - Admin can view submitted reviews**  
    This verifies that the admin Reviews page shows reviewer, reviewed mentor, rating, comment, and session ID. It confirms that admins can monitor platform feedback. Status: Pass.

41. **TC_REV_009 - Review star controls are accessible**  
    This checks whether star rating controls are accessible using semantic roles, labels, and keyboard support. The stars were clickable spans without role or aria-label, requiring coordinate clicking. This is an accessibility and automation defect. Status: Fail. Defect: DEF-MM-002.

## Notifications

42. **TC_NOT_001 - Booking creates mentor notification**  
    This verifies that when a student books a session, the mentor receives a notification and request count. It confirms that the mentor is alerted to new work. Status: Pass.

43. **TC_NOT_002 - Mentor action creates student notification**  
    This validates that mentor accept and complete actions generate student notifications. It ensures students are informed when session status changes. Status: Pass.

## Admin Module

44. **TC_ADM_001 - Admin overview dashboard metrics**  
    This verifies that admin overview metrics display total users, mentors, students, sessions, completed sessions, and pending sessions. It confirms that the admin dashboard gives platform-level visibility. Status: Pass.

45. **TC_ADM_003 - Admin student list and search**  
    This verifies that admin can open the Students page and see/search student records. It is important for managing student accounts and checking active/inactive status. Status: Pass.

46. **TC_ADM_004 - Admin mentor list and search**  
    This verifies that admin can open the Mentors page and see/search mentor records. It supports mentor management, availability checks, and account control. Status: Pass.

47. **TC_ADM_007 - Admin session list and status filters**  
    This validates that admin can see sessions across the platform with statuses and action controls. It is important for operational monitoring and support. Status: Pass.

48. **TC_ADM_012 - Admin review list and filtering**  
    This verifies that admin can view review records and filter/search them. During testing, the page initially displayed "0 Reviews" while reviews were still loading, then loaded the correct review list after waiting. The misleading transient state is logged as a defect. Status: Fail. Defect: DEF-MM-004.

49. **TC_ADM_014 - Admin broadcast required fields and target audience**  
    This verifies that the Broadcast page has audience options and that the Send button remains disabled when required title/message fields are empty. It protects against accidental blank platform notifications. Status: Pass.

50. **TC_ADM_015 - Admin icon action accessibility**  
    This checks whether admin action buttons have clear descriptive labels. Several buttons appeared as icon-only controls such as trash/check/cross, which can confuse users and screen readers. This is a usability and accessibility defect. Status: Fail. Defect: DEF-MM-005.

## Defect Coverage Summary

- **DEF-MM-001** is covered by TC_AUTH_008 and highlights intermittent loading/no-error behavior during authentication.
- **DEF-MM-002** is covered by TC_REV_009 and highlights inaccessible review star controls.
- **DEF-MM-003** is covered by TC_AUTH_016 and highlights missing native form semantics.
- **DEF-MM-004** is covered by TC_ADM_012 and highlights misleading admin review loading state.
- **DEF-MM-005** is covered by TC_ADM_015 and highlights icon-only admin action buttons.

