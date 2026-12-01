# CheckIn API Contract Sketches

**Status:** Proposed API contracts for design documentation. These endpoints are not evidence of implemented APIs.

## API-01 Sign In
- **Method/path:** `POST /api/auth/sign-in`
- **Purpose:** Authenticate a user.
- **Authorization:** Public endpoint; credentials are required.
- **Request:** `{"username":"user@example.com","password":"<password>"}`
- **Success:** `200 OK` with a generic success message and session/token mechanism to be selected by the implementation team.
- **Errors:** `400` missing/invalid fields; `401` invalid credentials; `429` too many attempts (if rate limiting is implemented).
- **Security:** Do not return passwords or password hashes. Use secure password storage and transport. Avoid revealing whether a username exists.
- **SRS links:** REQ_01–REQ_04.

## API-02 View Own Attendance
- **Method/path:** `GET /api/attendance/me`
- **Purpose:** Retrieve the signed-in student's own attendance.
- **Authorization:** Signed-in student.
- **Request:** No student ID is accepted from the client as the authority for record ownership.
- **Success:** `200 OK`, for example `{"records":[{"classId":201,"date":"2026-11-26","status":"Present"}]}`
- **Errors:** `401` not signed in; `403` role not permitted; `500` unexpected server error.
- **Security/validation:** Determine the student identity from the authenticated server-side session/token. Never trust a client-supplied student ID to select private records.
- **SRS links:** REQ_05–REQ_08, REQ_37–REQ_40.

## API-03 Mark Attendance
- **Method/path:** `POST /api/attendance`
- **Purpose:** Allow an authorized teacher to record attendance for a class.
- **Authorization:** Signed-in teacher authorized for the specified class.
- **Request:** `{"studentId":101,"classId":201,"date":"2026-11-26","status":"Present"}`
- **Success:** `201 Created`, for example `{"success":true,"message":"Attendance recorded"}`
- **Errors:** `400` invalid/missing fields; `401` not signed in; `403` teacher lacks permission; `404` student/class not found; `409` duplicate record conflict.
- **Validation:** Confirm student and class exist, date is valid, status is from the approved set, and teacher is authorized for the class. The SRS does not define the final status vocabulary; confirm it.
- **Security:** Enforce authorization on the server, not only in the user interface.
- **SRS links:** REQ_09–REQ_13, REQ_29–REQ_33, REQ_37–REQ_40.

## API-04 View Timetable
- **Method/path:** `GET /api/timetable`
- **Purpose:** Display timetable information to an authorized signed-in user.
- **Authorization:** Signed-in user; returned data must match the user's permitted scope.
- **Request:** Optional filters such as day/class may be supported only if confirmed by the team.
- **Success:** `200 OK`, for example `{"entries":[{"classId":201,"day":"Monday","time":"09:00"}]}`
- **Errors:** `401` not signed in; `403` role not permitted; `500` server error.
- **Validation:** Validate any optional filters and do not expose restricted information.
- **SRS links:** REQ_14–REQ_16, REQ_37–REQ_40.

## API-05 Add or Update Timetable / Class Information
- **Method/path:** `POST /api/timetable` to add; `PUT /api/timetable/{entryId}` to update.
- **Purpose:** Create or update timetable/class information.
- **Authorization:** Administrator or teacher only where the SRS/team permission rules authorize the action.
- **Request example:** `{"classId":201,"day":"Monday","time":"09:00","room":"Room A"}`
- **Success:** `201 Created` for add; `200 OK` for update.
- **Errors:** `400` invalid fields; `401` not signed in; `403` unauthorized role/action; `404` target record not found; `409` scheduling conflict.
- **Validation:** Required values, valid time/date formats, existing class reference, and duplicate/conflict checks. Exact fields and conflict policy require confirmation.
- **Security:** Check role and permission server-side before saving.
- **SRS links:** REQ_17–REQ_23, REQ_29–REQ_33, REQ_37–REQ_41.

## API-06 View Class Information
- **Method/path:** `GET /api/classes/{classId}`
- **Purpose:** Retrieve class information.
- **Authorization:** Signed-in user with permission to view the requested class information.
- **Success:** `200 OK`, for example `{"classId":201,"className":"Example Class","room":"Room A"}`
- **Errors:** `401` not signed in; `403` access not permitted; `404` class not found; `500` server error.
- **Validation/security:** Validate the class identifier and return only information permitted by the user's role.
- **SRS links:** REQ_24–REQ_25, REQ_29–REQ_33.

## API-07 Sign Out
- **Method/path:** `POST /api/auth/sign-out`
- **Purpose:** End the current authenticated session.
- **Authorization:** Signed-in user.
- **Success:** `200 OK` with a sign-out confirmation; invalidate the server session or revoke the applicable token according to the chosen authentication design.
- **Errors:** `401` no active session; `500` unable to complete sign-out.
- **Security:** After sign-out, protected pages and APIs must require authentication again.
- **SRS links:** REQ_26–REQ_28, REQ_37–REQ_41.

## General API conventions and open decisions
- Use HTTPS in deployment.
- Use consistent JSON error responses, without exposing stack traces or sensitive data.
- Authentication/session technology, exact request fields, database, and hosting are not fixed by the original SRS.
- Endpoint names and example fields are proposed contract sketches; align them with the eventual implementation.
- Do not mark these APIs as implemented or tested until actual implementation and tests exist.
