# GUI Design

The GUI is designed to provide administrators with a clear and easy-to-use environment for managing students, courses, rooms, time slots, and exam sessions.

## Main Window
- Title: Exam Scheduling System
- Menu Bar: File, Data, Schedule, Help
- Left Panel: List of students
- Right Panel: Schedule view area
- Status Bar: System status (e.g., Total Students)

## Add New Student Dialog
Fields:
- Name, Student ID, Email, Gender
Buttons:
- Add, Cancel

## Generate Schedule Window
Selectable constraints:
- No Overlap
- Room Capacity
- Max Exams Per Day
Buttons:
- Generate, Cancel

## Conflict Panel
Shows:
- Overlapping exams
- Exceeding daily limits
- Room capacity violations
Actions:
- Auto-fix Selected
- View Details
- Close

## Exam Session Details Panel
Shows:
- Exam name, date, time, room, student list
Actions:
- Edit Session, Delete Session, Close

## Student Details Panel
Shows:
- Student info, enrollments, upcoming exams
Actions:
- Edit Student, Delete Student, Close
