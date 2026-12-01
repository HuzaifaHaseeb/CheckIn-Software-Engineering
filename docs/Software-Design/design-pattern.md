# CheckIn — Design Pattern: Strategy (Conditional)

## Problem
If the university later approves more than one attendance-percentage calculation policy, placing all calculation rules inside one large method can make the code harder to maintain.

## Proposed pattern
The Strategy Pattern defines a common `AttendanceCalculationStrategy` interface. `AttendancePercentageStrategy` implements the currently approved calculation. `AttendanceService` obtains the relevant attendance records and delegates calculation to the selected strategy.

## Participants
- `AttendanceCalculationStrategy`: declares `calculatePercentage(attendanceRecords)`.
- `AttendancePercentageStrategy`: implements the standard approved percentage calculation.
- `AttendanceService`: coordinates attendance retrieval and uses the strategy.

## Flow
1. An authorized user requests an attendance summary.
2. `AttendanceService` retrieves the relevant records for the authenticated student.
3. The service passes the records to the selected strategy.
4. The strategy calculates the percentage according to the approved rule.
5. The service returns the result to the presentation layer.

## Benefits and limitations
The calculation policy can be changed or extended without placing multiple formulas in the service. However, if CheckIn needs only one fixed formula, a simple method is sufficient and Strategy should be omitted. The SRS does not define an attendance percentage formula, so the exact rule must be confirmed before implementation.

## Traceability
Related to viewing attendance (REQ_05–REQ_08) and maintainability. The Strategy pattern is conditional on a real need for multiple or changeable policies.
