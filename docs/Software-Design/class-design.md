# CheckIn — Proposed Class Design

This is a proposed conceptual model reconstructed from the submitted CheckIn SRS. The original Week 6 CheckIn class diagram was not available. The model is not a claim that these classes or fields have already been implemented.

## Main classes
- **User:** common identity and role information; sign-in/sign-out behavior.
- **Student:** views own attendance, timetable and class information.
- **Teacher:** marks attendance for authorized classes and updates permitted class information.
- **Administrator:** manages user access and general website information.
- **AttendanceRecord:** represents an attendance entry for a student in a class on a date.
- **Class:** represents a university class/course grouping.
- **TimetableEntry:** represents a scheduled class entry.
- **AttendanceService:** coordinates attendance use cases and delegates persistence/calculation as appropriate.

## Relationships
Student and Teacher are specialized user roles; Administrator is also a user role. AttendanceRecord is associated with one student and one class. TimetableEntry refers to a class and its assigned teacher. AttendanceService coordinates authorized attendance operations.

## Scope and assumptions
Exact attributes, multiplicities, account provisioning, attendance status vocabulary and percentage rules are not fully specified by the SRS. Confirm them before implementation. Student attendance retrieval must be restricted to the authenticated student's own records. Teachers may mark attendance only for classes they are authorized to manage.

## Requirement traceability
- View own attendance: REQ_05–REQ_08
- Mark attendance and authorization: REQ_09–REQ_13
- Timetable: REQ_14–REQ_16
- Timetable/class information management: REQ_17–REQ_23
- Class information viewing: REQ_24–REQ_25
- Sign-in/sign-out and roles: REQ_01–REQ_04, REQ_26–REQ_33
