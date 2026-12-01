# CheckIn — AI Use Record and Verification

## 1. AI Assistance Record

This record is a template of areas where AI-assisted drafting may be used in preparing the assignment. The team must edit the review/status column to reflect what actually happened. It must not be used to claim manual review, execution, or testing that has not occurred.

| Area | Possible AI assistance | Team review / evidence | Status |
|---|---|---|---|
| API contract design | Draft endpoint names, methods, request/response examples, errors and role rules from the SRS. | Record the reviewer and the exact SRS clauses checked. | Pending team review |
| Authentication and authorization | Identify session, role and privacy checks. | Confirm against final role permissions and implementation design. | Pending team review |
| Input validation | Suggest required-field, format and conflict checks. | Confirm fields and rules with the project team. | Pending team review |
| Requirement traceability | Map each API to original SRS requirement IDs. | Compare every ID with the submitted SRS. | Pending team review |
| Verification checklist | Generate test ideas and evidence requirements. | Mark only checks actually performed; attach test evidence where available. | Pending execution |

## 2. Verification Checklist

Use the status values **Not tested**, **Pass**, **Fail**, or **Not applicable**. Do not mark Pass without evidence.

| # | Verification item | Suggested evidence / method | Status |
|---|---|---|---|
| 1 | Sign-in accepts valid credentials and rejects invalid credentials. | Execute positive and negative authentication tests. | Not tested |
| 2 | Invalid sign-in displays a clear error without exposing whether an account exists. | Inspect response and UI message. | Not tested |
| 3 | A student can retrieve only their own attendance. | Sign in as Student A and attempt to access Student B's records. | Not tested |
| 4 | A student cannot mark or modify attendance. | Attempt attendance write operation using student role. | Not tested |
| 5 | A teacher can mark attendance only for an authorized class. | Test authorized and unauthorized class cases. | Not tested |
| 6 | Missing or invalid attendance fields are rejected. | Submit incomplete and malformed requests. | Not tested |
| 7 | Duplicate attendance entries are handled consistently. | Submit the same student/class/date combination twice. | Not tested |
| 8 | Timetable is visible only to permitted signed-in users. | Test signed-out and role-restricted requests. | Not tested |
| 9 | Only authorized users can add or update timetable/class information. | Test each role against create/update operations. | Not tested |
| 10 | Invalid timetable data and scheduling conflicts are rejected or handled according to the agreed rule. | Submit invalid time/class data and conflicting entries. | Not tested |
| 11 | Class information endpoint validates the class identifier and permissions. | Test valid, unknown and restricted class IDs. | Not tested |
| 12 | Sign-out ends the session and protected resources require authentication again. | Sign out, then retry a protected page/API. | Not tested |
| 13 | API errors do not expose passwords, tokens, stack traces or private student data. | Inspect error responses and logs. | Not tested |
| 14 | API contract operations map to the correct original SRS requirement IDs. | Cross-check against the submitted SRS. | Not tested |
| 15 | API contracts are consistent with the architecture and proposed class design. | Review service names, roles and data flow across documents. | Not tested |
| 16 | Documentation clearly distinguishes proposed contracts from implemented APIs. | Review wording and status labels. | Not tested |

## 3. Requirement Traceability

| API / verification area | Original SRS requirement IDs |
|---|---|
| Sign in | REQ_01–REQ_04 |
| View own attendance | REQ_05–REQ_08 |
| Mark attendance | REQ_09–REQ_13 |
| View timetable | REQ_14–REQ_16 |
| Add/update timetable and class information | REQ_17–REQ_23 |
| View class information | REQ_24–REQ_25 |
| Sign out and session control | REQ_26–REQ_28 |
| Role permissions | REQ_29–REQ_33 |
| Performance and usability checks | REQ_34–REQ_36 |
| Security/access control checks | REQ_37–REQ_41 |

## 4. Important Limitations
- The API contracts are design sketches, not implemented endpoints.
- The original SRS does not finalize API framework, authentication mechanism, database product, exact class/timetable fields, or attendance status vocabulary.
- Performance targets should be tested only after the system and a suitable test environment exist.
- The team must replace all pending statuses with evidence-based results after review/testing.
