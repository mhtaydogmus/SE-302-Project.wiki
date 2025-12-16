# Requirements

## Functional Requirements
- R1: The system shall be developed in Java and shall follow object-oriented design principles.
- R2: The system shall allow administrators to enter or import student, course, room, exam, and time slot information.
- R3: The system shall maintain relationships between students and courses via enrollment information.
- R4: The system shall create exam sessions automatically depending on the provided course and student information.
- R5: The scheduling process shall ensure that no student is assigned to overlapping exam sessions.
- R6: The system shall implement constraint-based configuration for the maximum number of exams per student per day.
- R7: Room assignments shall respect room capacity limits during the scheduling process.
- R8: The system shall support a modular constraint architecture so new academic rules can be added later.
- R9: The system shall validate the final schedule and report detected conflicts or rule violations before approval.
- R10: The system shall display schedules and conflict reports in an administrator-friendly interface.

## Non-Functional Requirements
- Maintainability
- Reduce human error
- Usable by administrators
- Efficient schedule generation
