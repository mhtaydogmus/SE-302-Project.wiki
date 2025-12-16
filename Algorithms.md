# Algorithms

## TimeSlot.overlaps(other)
**Purpose:** Detect time conflicts between two exam sessions.  
**Algorithm:**
1. If dates differ, return false.
2. Overlap exists if:
   - startTime < other.endTime AND other.startTime < endTime
3. Return result.

## Student.getDailyExamCount(date)
**Purpose:** Used by MaxExamsPerDayConstraint.  
**Algorithm:**
1. Get all ExamSessions assigned to the student.
2. Filter sessions by the given date.
3. Count and return.

## Student.hasExamOverlap(session)
**Purpose:** Detect if adding a session creates a conflict.  
**Algorithm:**
1. For each assigned session S:
   - If S.timeSlot.overlaps(session.timeSlot) return true
2. Otherwise return false.

## Schedule.validate()
**Purpose:** Validate schedule against constraints.  
**Algorithm:**
1. Create empty violation list.
2. For each constraint:
   - violations += constraint.validate(schedule)
3. Return violations.

## NoOverlapConstraint.validate(schedule)
**Purpose:** Ensure no student is double-booked.  
**Algorithm:**
1. For each student:
2. Compare assigned session pairs for overlap.
3. Record violations and return.

## MaxExamsPerDayConstraint.validate(schedule)
**Purpose:** Enforce maximum exams per day.  
**Algorithm:**
1. For each student and each date:
2. Count exams on that date.
3. If count > maxExamsPerDay, record violation.

## Scheduler.generateSchedule(courses, exams)
**Purpose:** Construct a schedule satisfying capacity and conflict rules.  
**High-Level Algorithm:**
1. Initialize empty schedule.
2. For each exam:
   - Get enrolled students
   - Select time slot and room
   - Create sessions based on capacity
   - Assign students
3. Validate schedule.
4. If violations exist, adjust (move/split/change room).
5. Return final schedule.
