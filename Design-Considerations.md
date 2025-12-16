# Design Considerations

## User Interface
The interface is designed to be clear and easy for administrators. It supports uploading/entering data, setting rooms and time slots, generating schedules, and viewing exam sessions, conflicts, and assignments. It also provides feedback for missing requirements or incorrect data.

## Error Handling
The system validates data during import (e.g., incorrect CSV, missing links such as unknown student IDs). During scheduling, it reports issues such as insufficient room capacity or unavoidable conflicts. All violations are collected and returned using `Schedule.validate()`.

## Performance
- Exams are sorted by number of students so large courses are placed first.
- Data access is optimized through object links (e.g., Student → ExamSession).
- Constraints are checked step-by-step during construction.

## Design Decisions and Rationale
- **Object-Oriented Entity Model:** Clear separation of entities like Student, Course, Exam, Room, TimeSlot with Scheduler/Constraint logic for modularity.
- **Modular Constraint Architecture:** Constraints inherit from an abstract base class so new rules can be added easily.
- **Scheduling Algorithm:** A simple, fast algorithm was chosen to balance speed and schedule quality.
