# Student Assignment Organizer – Final Android Application

**Student:** Srivishnu Somayajula  
**University:** Saint Leo University  
**Course:** COM 437 – Android Development  
**Professor:** Okey Igbonagwam  
**Assignment:** Module 8 – Android App Final Submission  
**Version:** 2.0  
**Date:** December 9, 2026

---

## 1. Project Description

The Student Assignment Organizer is an Android application designed to help college students manage assignments, quizzes, projects, and academic deadlines in one convenient location.

As a Computer Information Systems student, I understand the challenges of managing assignments from multiple courses. My goal was to develop a simple and accessible application that helps students organize their academic responsibilities and monitor their progress.

Planning and monitoring progress are important aspects of self-regulated learning (Zimmerman, 2002). This application supports these practices by providing a centralized assignment management system.

## 2. Problem Addressed

College students often have assignments and deadlines distributed across multiple courses. Managing these responsibilities can become challenging without an organized system.

The application addresses the following problems:

- Difficulty remembering assignment deadlines.
- Managing assignments from multiple courses.
- Limited visibility of upcoming academic responsibilities.
- Difficulty tracking completed assignments.
- The need for a simple reminder system.

The application provides a centralized interface that supports academic organization, time management, and progress tracking.

## 3. Application Platform

The application was developed for the Android platform using MIT App Inventor.

### Development Tools

- MIT App Inventor Designer
- MIT App Inventor Blocks Editor
- TinyDB local storage
- GitHub repository
- GitHub Wiki
- Android APK build system

The application is available as an editable AIA source file and an installable Android APK file.

## 4. Front-End and Back-End Support

### Front-End Components

The user interface includes:

- Application logo
- Welcome label
- Assignment title text box
- Course selection spinner
- Due-date picker
- Reminder checkbox
- Save Assignment button
- Upcoming Assignments list
- Mark as Completed button
- Progress tracking canvas

The interface uses blue, purple, green, and white colors to distinguish important actions and improve readability.

### Back-End Components

The application uses TinyDB for persistent local data storage.

TinyDB stores assignment information and completed assignment counts. Global variables manage the assignment list, completion count, and reminder date.

The application does not require a remote database or external server. TinyDB provides persistent local storage for MIT App Inventor applications (MIT App Inventor, n.d.).

## 5. Required Application Components

| Required Component | Implementation |
|---|---|
| Button | Save Assignment and Mark as Completed |
| Image | Student Assignment Organizer logo |
| Canvas | Displays completed and upcoming assignment counts |
| Sound | Plays audio feedback after assignment completion |
| Arrangement | Organizes the application interface |
| Sensor | Clock component checks assignment deadlines |

All six required component categories are included in the application.

## 6. Block Editor and Programming Logic

The application uses event-driven programming to respond to user interactions.

### Component Behaviors

- Save assignment information.
- Validate required input fields.
- Display upcoming assignments.
- Remove completed assignments.
- Update progress counters.
- Play completion feedback.
- Check assignment deadlines.

### Event Handlers

- Screen1.Initialize
- SaveAssignmentButton.Click
- CompleteAssignmentButton.Click
- DueDatePicker.AfterDateSet
- CourseSpinner.AfterSelecting
- DeadlineClock.Timer

The course-selection event uses the selection argument to update the assignment title input hint.

### Global Variables

- Assignments
- CompletedCount
- LastReminderDate

These variables support assignment management, progress tracking, and reminder processing.

## 7. Application Functionality

### Assignment Management

Students can enter an assignment title, select a course, choose a due date, and save the assignment.

### Due-Date Selection

The DatePicker component allows students to select and display assignment deadlines.

### Course Organization

Students can associate assignments with individual courses.

### Automatic Deadline Reminders

The Clock and Notifier components provide deadline reminder functionality while the application is open. Students can enable reminders when saving assignments.

I observed the automatic reminder notification working during testing.

### Persistent Data Storage

Assignment information and completion counts are retained using TinyDB.

### Assignment Completion

Students can select an upcoming assignment and mark it as completed. The application removes the selected assignment from the upcoming list and updates the completion count.

### Audio Feedback

The application plays a completion sound when an assignment is successfully marked as completed.

### Progress Tracking

The Canvas component displays completed and upcoming assignment counts.

## 8. Application Design and Wireframe

The application follows a single-screen design that organizes assignment entry, upcoming assignments, and progress tracking.

### Interface Layout

    Student Assignment Organizer
                |
             App Logo
                |
         Welcome, Student!
                |
        Assignment Title
                |
          Select Course
                |
         Select Due Date
                |
         Reminder Checkbox
                |
         Save Assignment
                |
       Upcoming Assignments
                |
        Mark as Completed
                |
      Completed / Upcoming

The design minimizes unnecessary navigation and provides direct access to the main application functions.

## 9. Application Testing Results

| Feature | Testing Result |
|---|---|
| Application interface | Passed |
| Assignment title entry | Passed |
| Course selection | Passed |
| Due-date selection | Passed |
| Assignment saving | Passed |
| Multiple assignment management | Passed |
| Persistent data storage | Passed |
| Assignment completion | Passed |
| Progress counters | Passed |
| Completion sound | Passed |
| Course-selection event argument | Passed |
| Automatic deadline reminder | Passed based on my observed test |
| APK compilation | Successful |
| APK download QR code | Successfully opened APK download prompt |

The core application functions were demonstrated using the web testing environment. Earlier browser testing encountered freezing, and native Android runtime verification remains pending because the emulator did not launch.

## 10. Version Changelog

| Version | Development Progress |
|---|---|
| 1.0 | Initial application concept and project objectives |
| 1.1 | Application research and feature planning |
| 1.2 | User interface design and wireframe development |
| 1.3 | Assignment management and local storage |
| 1.4 | Due-date correction and input validation |
| 1.5 | Module 5 development progress and testing |
| 2.0 | Module 8 functionality updates, APK build, QR code, and portfolio publication |

These version numbers represent project development milestones.

## 11. Final Application Portfolio

### Application Name

Student Assignment Organizer

### Android APK

[Download Android Application](https://raw.githubusercontent.com/srivishnusomayajula/Student-Assignment-Organizer/main/StudentAssignmentOrganizer_Module8_Updated.apk)

### Application Source Code

[Download MIT App Inventor Source File](https://raw.githubusercontent.com/srivishnusomayajula/Student-Assignment-Organizer/main/StudentAssignmentOrganizer_Module8_Updated.aia)

### Complete Project ZIP Package

[Download Project ZIP Package](https://raw.githubusercontent.com/srivishnusomayajula/Student-Assignment-Organizer/main/Srivishnu_Module8_Project.zip)

### APK Download QR Code

Scan the following QR code using a mobile device to access the Android application download.

![Student Assignment Organizer APK Download QR Code](https://raw.githubusercontent.com/srivishnusomayajula/Student-Assignment-Organizer/main/Srivishnu_Module8_APK_QR.png)

The QR code was tested using a mobile phone and successfully opened the APK download prompt.

The APK is intended for Android devices.

## 12. Personal Project Reflection

Developing the Student Assignment Organizer was a valuable learning experience that helped me understand the relationship between application design, programming logic, data storage, and user interaction.

One of the challenges I encountered was implementing the due-date selection feature. Although the interface appeared correct, the selected date was initially not being displayed and saved properly. Working through this issue helped me understand the importance of event handlers and component properties.

I also learned how global variables and TinyDB work together to manage and retain application information. Implementing the assignment completion feature helped me understand how user actions can update stored information and provide immediate visual and audio feedback.

Developing the reminder functionality introduced me to time-based events and notification logic. I also learned that testing an application in different environments is important because a successful application build does not necessarily guarantee successful runtime performance.

Using GitHub throughout the project helped me understand the importance of documentation, version control, and preserving previous development milestones.

As a Computer Information Systems student, this project allowed me to apply technical concepts to a practical problem that students experience in their everyday academic lives.

Overall, I am pleased with the progress of my application. This experience has improved my understanding of mobile application development, problem-solving, debugging, and software documentation.

## 13. Investor Opportunity

The Student Assignment Organizer addresses a practical need among college students who manage multiple courses and academic deadlines.

Its potential advantages include:

- Simple and accessible interface.
- Centralized assignment organization.
- Local data storage.
- Progress tracking.
- Deadline reminders.
- Potential for future educational integrations.

Future development could include student pilot testing, calendar integration, cloud synchronization, and additional accessibility features.

These improvements could increase the application's usefulness and support potential adoption within educational environments.

## 14. Future Improvements

Future development priorities include:

- Complete native Android runtime verification.
- Expand reminder scheduling options.
- Add assignment editing functionality.
- Introduce assignment priority levels.
- Add calendar integration.
- Improve accessibility options.
- Explore cloud backup and synchronization.
- Conduct additional usability testing.

## 15. GitHub Project Documentation

[GitHub Repository](https://github.com/srivishnusomayajula/Student-Assignment-Organizer)

[GitHub README](https://github.com/srivishnusomayajula/Student-Assignment-Organizer/blob/main/README.md)

[Complete Project Wiki](https://github.com/srivishnusomayajula/Student-Assignment-Organizer/wiki)

## References

MIT App Inventor. (n.d.). *Storage components*. https://ai2.appinventor.mit.edu/reference/components/storage.html

Zimmerman, B. J. (2002). Becoming a self-regulated learner: An overview. *Theory Into Practice, 41*(2), 64–70. https://doi.org/10.1207/s15430421tip4102_2