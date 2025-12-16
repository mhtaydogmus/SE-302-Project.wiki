# System Overview

The Student Exam Scheduling System will be implemented using Java, in a modular
object-oriented fashion to guarantee clarity and maintainability. In particular, it is a
desktop-based standalone application where administrators can define students, courses,
rooms, exams, and time slots, then automatically generate exam schedules based on this
information.

The main entities are Student, Course, Exam, Room, TimeSlot, Enrollment, and
ExamSession, respectively, overseen by higher-level components such as Scheduler and
Constraint classes.

Provided that all information is available, Scheduler shall come up with a complete
schedule of exams by creating the exam sessions, allocating rooms, and distributing
students according to their enrollments.
