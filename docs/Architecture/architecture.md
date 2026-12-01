# CheckIn Architecture

## 1. Project Scope
CheckIn is a proposed university web application for students, teachers, and administrators. Based on the submitted SRS, students can view their own attendance, timetable, and class information. Authorized teachers can mark attendance and update timetable or class information. Administrators can manage timetable and class information, subject to the permissions defined in the SRS.

## 2. Selected Architecture Style
**Proposed style: Three-Tier Architecture**

The system is organized into three logical layers:

1. **Presentation Layer**
   - Provides the web pages and user interface for students, teachers, and administrators.
   - Displays attendance, timetable, and class information.
   - Collects user input for sign-in, attendance marking, and authorized updates.
   - Shows success, validation, and error messages.

2. **Application Layer**
   - Applies the system's business rules and role permissions.
   - Checks sign-in credentials.
   - Ensures students can view only their own attendance.
   - Allows attendance marking only for authorized teachers.
   - Validates and processes timetable and class-information updates.
   - Handles sign-out and session-related operations.

3. **Data Layer**
   - Stores and retrieves user, attendance, timetable, and class information.
   - Protects records through controlled access from the application layer.
   - The specific database product and final schema have not been confirmed in the SRS.

## 3. Rationale
A three-tier structure separates the user interface, application rules, and data storage. This separation supports maintainability, testing, and controlled access to information. A single-layer design would mix responsibilities. A microservices architecture is not proposed because the current SRS does not establish a need for that additional complexity.

## 4. Requirement Traceability
The architecture supports the following original SRS requirements:

- **Sign-in and authentication:** REQ_01–REQ_04
- **Viewing attendance:** REQ_05–REQ_08
- **Marking attendance:** REQ_09–REQ_13
- **Viewing timetable:** REQ_14–REQ_16
- **Managing timetable and class information:** REQ_17–REQ_23
- **Viewing class information:** REQ_24–REQ_25
- **Sign-out and session handling:** REQ_26–REQ_28
- **Role permissions:** REQ_29–REQ_33
- **Performance expectations:** REQ_34–REQ_36
- **Security and access restrictions:** REQ_37–REQ_41

These links indicate architectural support; they do not claim that implementation or testing has already been completed.

## 5. Architecture Diagrams
The accompanying diagrams are proposed reconstructions based on the submitted SRS because the original Week 6 class diagram and deployment sketch were not supplied:

- `context-diagram.png`
- `component-diagram.png`
- `deployment-diagram.png`

## 6. Deployment Note
The deployment diagram is a logical proposal only. The SRS does not specify a hosting provider, server environment, programming language, framework, or deployment platform. These decisions must be confirmed by the project team before implementation.

## 7. Open Design Decisions
The following details remain unconfirmed by the SRS and must not be treated as final project facts:

- Programming language and web framework
- Database product and final database schema
- Hosting provider and deployment infrastructure
- Account creation and role-assignment process
- Exact attendance statuses and any attendance percentage calculation
- Exact timetable and class-information fields
