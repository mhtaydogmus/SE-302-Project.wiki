# Design Considerations

This section explains the main ideas and decisions used while designing the Student
Exam Scheduling System. The purpose is to show why certain design choices were made
and how we planned for system needs such as reliability, scalability, and easy
maintenance.

Even though the main focus of the project is the scheduling engine and the data
structures, the user interface must be easy to understand and use. The system includes a
simple interface for administrators, where they can upload data, set rooms and time slots,
and generate the schedule. Navigation should be clear, and the interface should show
results such as exam sessions, conflicts, and room assignments in an organized way.

Error handling is very important in scheduling systems because wrong data or impossible
rules can happen often. The system checks data carefully at every stage of the scheduling
process. The system collects all rule violations and returns them using the
Schedule.validate() method.

The Student Exam Scheduling System must create schedules quickly, even when there is
a lot of data. A scheduling method that sorts exams by the number of students, so the
biggest courses are placed first. Checking rules step-by-step while creating each exam
session instead of waiting until the end.

The system uses an object-oriented design with main entities such as Student, Course,
Exam, Room, and TimeSlot, along with management classes like Scheduler and
Constraint classes. Constraints like NoOverlapConstraint and MaxExamsPerDayConstraint
inherit from a single abstract base class. Basic and clear algorithm was selected instead of
more complex methods.

Students cannot have exams at the same time. Students cannot take more exams per day
than the allowed limit. Room capacity must not be exceeded. The system works as a
standalone application without an external database.

The system checks constraints continuously while creating the schedule. If a rule is
broken, the system shows clear error messages. The system is easy to maintain because
data entities and scheduling logic are clearly separated and the constraint system makes it
simple to add new rules.
