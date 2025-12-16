# System Design

## Identified Classes

### Core Entity Classes
- Student
- Course
- Enrollment
- Exam
- ExamSession
- Room
- TimeSlot
- Schedule

### Logic / Management Classes
- Scheduler
- Constraint (abstract)
  - NoOverlapConstraint
  - MaxExamsPerDayConstraint

## UML Relationships Used
**Association**
- Student ↔ Enrollment
- Course ↔ Enrollment
- Student ↔ ExamSession
- ExamSession ↔ Room
- ExamSession ↔ TimeSlot

**Aggregation**
- Course → Exam

**Composition**
- Exam → ExamSession
- Schedule → ExamSession

**Generalization (Inheritance)**
- Constraint → NoOverlapConstraint
- Constraint → MaxExamsPerDayConstraint

**Dependency**
- Scheduler → Course
- Scheduler → Exam
- Scheduler → Constraint
- Scheduler → Schedule
