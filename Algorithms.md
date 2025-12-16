# Algorithms

TimeSlot.overlaps(other)

Detect time conflicts between two exam sessions.

If the dates differ, return false.

Student.getDailyExamCount(date)

Retrieve all ExamSessions assigned to this student. Filter by sessions whose
TimeSlot.date equals the input date. Count the filtered sessions.

Schedule.validate()

Runs all constraints and returns a list of violations, if any.

Scheduler.generateSchedule(courses, exams)

Creates exam sessions, assigns rooms, assigns students and applies constraints.
