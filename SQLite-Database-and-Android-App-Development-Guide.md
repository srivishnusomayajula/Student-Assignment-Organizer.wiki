# SQLite Database and Android App Development Guide

## 1. Introduction

This guide explains how Android applications can use SQLite databases to save and manage information.

I will use my Student Assignment Organizer as an example. The application is designed to help college students organize assignments, deadlines, and reminders.

## 2. Understanding App Architecture

Android Developers recommends separating an application's user interface from its data layer.

The UI layer displays information, while the data layer manages and provides information.

For my Student Assignment Organizer, the Home, Add Assignment, and Calendar screens would display or collect information. A database would store the assignment records.

This separation would help make the application easier to maintain and test.

## 3. What Is SQLite?

SQLite is a database system that can store structured information locally on an Android device.

A database contains tables. Each table has columns and rows.

For my project, I would create an Assignments table with the following fields:

| Field | Purpose |
|---|---|
| ID | Unique number for each assignment |
| Title | Assignment name |
| Course | Course name |
| Due Date | Assignment deadline |
| Reminder | Whether a reminder is requested |
| Completed | Whether the assignment is finished |

This is a proposed database structure for my application.

## 4. Basic Steps for Creating a SQLite Database

The Android Developers SQLite training explains how to create and manage a database.

### Step 1: Plan the database

Identify what information the application needs to store.

For my project, I need assignment titles, courses, due dates, and completion information.

### Step 2: Create a database helper

In Android Studio, a Java class can extend `SQLiteOpenHelper`.

The helper manages database creation and version changes.

### Step 3: Create the table

The following is an example SQL statement for my proposed application:

```sql
CREATE TABLE Assignments (
    id INTEGER PRIMARY KEY,
    title TEXT NOT NULL,
    course TEXT,
    due_date TEXT,
    reminder INTEGER DEFAULT 0,
    completed INTEGER DEFAULT 0
);
```

The ID identifies each assignment. The title stores the assignment name. The completed field uses 0 for incomplete and 1 for completed.

### Step 4: Insert information

When a student selects Save on the Add Assignment screen, the application would insert a record into the database.

Example:

```sql
INSERT INTO Assignments
(title, course, due_date)
VALUES
('Math Homework', 'Math', '2026-11-25');
```

### Step 5: Retrieve information

The Home screen could retrieve upcoming assignments.

Example:

```sql
SELECT * FROM Assignments
WHERE completed = 0
ORDER BY due_date;
```

This query selects incomplete assignments and organizes them by due date.

### Step 6: Update information

When a student completes an assignment, the database could update its status.

```sql
UPDATE Assignments
SET completed = 1
WHERE id = 1;
```

### Step 7: Delete information

If a student chooses to remove an assignment, the application could delete the selected record.

```sql
DELETE FROM Assignments
WHERE id = 1;
```

These examples demonstrate SQL operations. They are not evidence that the database has already been implemented in my Android project.

When writing Java code, I would use Android's database APIs with selection arguments for user-provided values instead of directly combining user input into SQL statements.

## 5. Understanding SQLiteOpenHelper

The `SQLiteOpenHelper` class helps Android developers manage databases.

Important methods include:

- `onCreate()` — Creates the database tables.
- `onUpgrade()` — Handles changes to the database structure.
- `getWritableDatabase()` — Opens a database for writing.
- `getReadableDatabase()` — Opens a database for reading.

Database operations can take time, so Android Developers recommends performing potentially long-running operations away from the main UI thread.

Google also recommends Room for many applications because it provides a higher-level way to work with SQLite.

## 6. Connecting the Database to My Wireframes

In my earlier discussions, I created hand-drawn and digital wireframes for three screens.

**Home Screen:** Would retrieve upcoming assignments from the database.

**Add Assignment Screen:** Would collect information and save it as a new database record.

**Calendar Screen:** Would retrieve assignments based on the selected date.

For example, when a student enters Math Homework with a due date of November 25, the database would store that record. The Home and Calendar screens could then display it.

The wireframes help me understand what information each screen needs from the database.

My original wireframe images are available in the Discussion 4 Wiki page, *App Design and Wireframe Instructional Guide*.

## 7. Testing the Database

After implementing SQLite, I would test whether the application can:

1. Save a new assignment.
2. Display the saved assignment.
3. Update an assignment's due date.
4. Mark an assignment as completed.
5. Delete an assignment.
6. Keep saved assignments after the application closes and reopens.

I would also test how the application handles missing titles, invalid dates, and unexpected errors.

## 8. Digital Forensics and Database Records

Digital forensics involves collecting and examining information from digital devices during an investigation.

Grover (2013) discusses automated collection and reporting of Android device information for security monitoring and investigations.

Databases may contain records that help investigators understand application activity.

For my application, I would want stored assignment records to remain accurate and protected.

If I later add an activity history, I could use it to investigate unexpected changes to assignments. However, a normal SQLite table does not automatically provide a complete audit history.

## 9. Considering Google Cloud Platform

I could use available GCP credits to explore cloud database services with sample data.

For example, I could compare storing assignments locally with storing records in a cloud database.

Cloud storage might eventually allow students to access assignments across multiple devices.

Before doing this, I would need to consider access permissions, security, network availability, and costs.

I would begin with SQLite because local storage is simpler for my initial application.

## 10. Conclusion

This guide helped me understand how databases support Android applications.

Wireframes show how students interact with an application, while databases help save and retrieve the information displayed on those screens.

I plan to use what I learned about SQLite, Android architecture, database testing, and security as I continue developing my Student Assignment Organizer.

## References

Android Developers. (n.d.-a). *Guide to app architecture*. https://developer.android.com/topic/architecture

Android Developers. (n.d.-b). *Save data using SQLite*. https://developer.android.com/training/data-storage/sqlite

Dhaduk, H. (2022, May 19). *How to choose the right mobile app database for your application*. Simform. https://www.simform.com/blog/mobile-app-developers-database-selection/

Grover, J. (2013). Android forensics: Automated data collection and reporting from a mobile device. *Digital Investigation, 10*(Supplement), S12–S20. https://doi.org/10.1016/j.diin.2013.06.002
