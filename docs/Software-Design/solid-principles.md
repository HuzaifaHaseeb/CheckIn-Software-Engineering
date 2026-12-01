# CheckIn — SOLID Principles

The examples below focus on principles that address clear design risks in CheckIn. They are proposed design guidance, not claims about existing source code.

## 1. Single Responsibility Principle (SRP)
**Violation example:** One `UserManager` class handles authentication, attendance marking, timetable changes and user administration. These responsibilities have different reasons to change.

**Improvement:** Separate `AuthenticationService`, `AttendanceService`, `TimetableService` and `UserAccessService`. Each class has one focused responsibility.

**Benefit:** Changes to timetable management are less likely to affect authentication or attendance logic.

## 2. Open/Closed Principle (OCP)
**Potential design risk:** If attendance calculation rules are likely to vary, repeatedly editing one large conditional method for every policy can increase regression risk.

**Improvement:** Define an `AttendanceCalculationStrategy` interface and add a new implementation only when a genuinely different, approved calculation policy is required.

**Caution:** If the university has only one fixed calculation rule, a simple method is preferable; do not add abstraction without need.

## 3. Liskov Substitution Principle (LSP)
**Application:** Any role-specific user subtype used through a common `User` reference must preserve the behavior promised by that abstraction. Avoid making a subtype override a common operation in a way that breaks callers' expectations.

**Design note:** Keep role permissions in authorization policies/services rather than assuming every user subtype can perform every operation.

## 4. Interface Segregation Principle (ISP)
**Potential violation:** A single large interface forces Student, Teacher and Administrator classes to depend on operations they do not use.

**Improvement:** Use small role-appropriate interfaces or service contracts, such as `AttendanceViewer`, `AttendanceMarker` and `TimetableManager`, only if the implementation benefits from them.

## 5. Dependency Inversion Principle (DIP)
**Violation example:** `AttendanceService` directly creates a concrete MySQL connection/repository. Business logic then depends on a specific storage implementation.

**Improvement:** Make the service depend on an `AttendanceRepository` abstraction. A concrete database adapter implements that interface. MySQL remains only a candidate unless confirmed by the team.

## Requirement links
SRP/DIP support maintainability and separation of concerns. Authorization-related design supports REQ_09–REQ_13 and REQ_29–REQ_41. Do not claim a particular database or framework is finalized by the SRS.
