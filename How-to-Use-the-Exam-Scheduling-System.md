# How to Use the Exam Scheduling System

## Quick Start Guide

### 1) Import Data
Go to **File → Import** and load your data from CSV files in the following order:
- **Students** (required for enrollments)
- **Courses** (required for exams)
- **Rooms** (required for scheduling)
- **Time Slots** (optional – the system can work without them, but providing them gives better control)
- **Exams** (required to generate the schedule)

Use **File → Re-Import** to quickly reload the same files after modifications.  
Use **File → Clear All Data** if you want to start from scratch.

### 2) Manage Data
Navigate through the **Data** menu to access management views for each entity.  
Use **Add / Edit / Delete** buttons to modify records.  
In the **Enrollment Management** tab, assign students to courses (this is essential for correct scheduling).

### 3) Generate Schedule
Open **Schedule → Schedule Generation**.  
Adjust the **Max Exams/Day** setting (default: 2, recommended range: 2–4 depending on your constraints).  
Click **Generate Schedule**.  

The system will attempt to assign rooms and time slots to all exams.  
If some exams cannot be scheduled, a diagnostic report with suggestions will appear.

**Additional tools in the Schedule tab:**
- **Bulk Generate Slots** – quickly create a range of time slots if you have few or none.
- **Generate & Export CSV** – creates the schedule and immediately saves it as a CSV file.

### 4) Understanding the Results
The main table shows all scheduled exam sessions with:
- Course name
- Exam name
- Date
- Time slot
- Assigned room
- Number of assigned students / room capacity

Unscheduled exams are highlighted and explained in the diagnostic report.  
Use the date filter to view only exams on a specific day.

## CSV Format Examples

Below are example CSV files you can copy and save as `.csv` to test import.

### students.csv Example
You can copy the content below and save it as `students.csv`.

```csv
ID,FirstName,LastName,Email
1001,Ahmet,Yılmaz,ahmet.yilmaz@ieu.edu.tr
1002,Ayşe,Kaya,ayse.kaya@ieu.edu.tr
1003,Mehmet,Özdemir,mehmet.ozdemir@ieu.edu.tr
1004,Fatma,Çelik,fatma.celik@ieu.edu.tr
1005,Ali,Demir,ali.demir@ieu.edu.tr
1006,Zeynep,Şahin,zeynep.sahin@ieu.edu.tr
1007,Emre,Doğan,emre.dogan@ieu.edu.tr
1008,Elif,Arslan,elif.arslan@ieu.edu.tr
1009,Can,Koç,can.koc@ieu.edu.tr
1010,Deniz,Yıldız,deniz.yildiz@ieu.edu.tr
```

### courses.csv Example
You can copy the content below and save it as `courses.csv`.

```csv
ID,Code,Name,Credits
501,CS101,Introduction to Programming,4
502,MATH101,Calculus I,4
503,SE302,Software Engineering,4
504,ENG101,Academic English,3
505,PHYS101,Physics I,4
```

### rooms.csv Example
You can copy the content below and save it as `rooms.csv`.

```csv
ID,Name,Capacity
101,Amfi A,120
102,Amfi B,80
103,Sınıf C101,50
104,Lab 201,30
```

### timeslots.csv Example
You can copy the content below and save it as `timeslots.csv`.

```csv
Date,StartTime,EndTime
2025-12-20,09:00,11:00
2025-12-20,13:00,15:00
2025-12-21,09:00,11:00
2025-12-21,13:00,15:00
2025-12-22,09:00,11:00
```

### exams.csv Example
You can copy the content below and save it as `exams.csv`.

```csv
ID,CourseID,Name,Duration
1,501,CS101 Final Exam,120
2,502,MATH101 Final Exam,120
3,503,SE302 Final Exam,150
4,504,ENG101 Final Exam,90
5,505,PHYS101 Final Exam,120
```

Enrollments (Attendance)
Enrollments are created via the Enrollment Management tab.
CSV import for enrollments is not supported directly, but you can manually link students to courses in the UI.
Required fields: studentId and (courseId or courseCode).
Tips for Successful Scheduling

Only IDs and numeric values are strictly required – names and other fields are optional.
Provide as many time slots as possible to increase scheduling success.
Start with Max Exams/Day = 2; increase to 3 or 4 only if needed.
Large classes are automatically split across multiple rooms/sessions when necessary.
If scheduling fails, follow the diagnostic suggestions (add more rooms, time slots, or relax the max exams/day constraint).

Enjoy using the Exam Scheduling System!
If you encounter any issues, check the console output for detailed logs.
