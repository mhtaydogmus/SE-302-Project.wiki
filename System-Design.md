# System Design

The class model defines the system’s structure, attributes, operations, responsibilities and
the relationships between classes.

Core Entity Classes
 Student
 Course
 Enrollment
 Exam
 ExamSession
 Room
 TimeSlot
 Schedule

Logic / Management Classes
 Scheduler
 Constraint (abstract)
o NoOverlapConstraint
o MaxExamsPerDayConstraint
