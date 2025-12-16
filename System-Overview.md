# System Overview

The Student Exam Scheduling System is a modular, object-oriented Java desktop application.

Administrators can define students, courses, rooms, exams, and time slots, then automatically generate exam schedules.

## Main Entities
- Student
- Course
- Exam
- Room
- TimeSlot
- Enrollment
- ExamSession
- Schedule

## Higher-Level Components
- Scheduler
- Constraint (abstract)
  - NoOverlapConstraint
  - MaxExamsPerDayConstraint

The Scheduler generates a schedule by creating exam sessions, allocating rooms, and distributing students according to their enrollments. Constraints validate that the schedule follows institutional exam rules.
