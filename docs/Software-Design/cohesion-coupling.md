# CheckIn — Cohesion and Coupling Analysis

## Meaning
**Cohesion** describes how closely the responsibilities inside one class or module belong together. Higher cohesion is preferred. **Coupling** describes how strongly one module depends on the internal details of another. Lower coupling is preferred.

## Before: problematic design
A single `UserManager` or `AttendancePage` performs sign-in, attendance operations, timetable updates, user administration, database queries and role checks. These responsibilities change for different reasons, creating low cohesion. If the page directly accesses database tables, presentation code becomes tightly coupled to storage details.

## After: proposed improvement
- `AuthenticationService`: sign-in and session-related operations.
- `AttendanceService`: attendance use cases and business rules.
- `TimetableService`: timetable and class-information operations.
- `UserAccessService`: role and access administration.
- Repository/data-access interfaces: isolate services from a particular database implementation.
- Presentation pages call application services rather than querying database tables directly.

## Benefits
Focused services are easier to understand and test. A storage implementation can be changed behind a repository interface without rewriting business rules. Authorization checks remain in the application/service boundary and must be enforced server-side.

## Traceability
The separation supports maintainability and access control, especially REQ_09–REQ_13, REQ_17–REQ_23, REQ_29–REQ_33 and REQ_37–REQ_41.

This is a design proposal, not evidence of implemented or tested software.
