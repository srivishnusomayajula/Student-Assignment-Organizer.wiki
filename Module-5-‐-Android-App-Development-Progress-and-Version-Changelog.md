# Student Assignment Organizer – Module 5 Progress

**Student:** Srivishnu Somayajula  
**University:** Saint Leo University  
**Course:** COM 437 – Android Development  
**Project Activity:** Submission 3  
**Current Version:** 1.5  
**Date:** December 9, 2026

## 1. Project Overview

The Student Assignment Organizer is an Android application designed to help students manage assignments, quizzes, projects, and academic deadlines in one place.

As a Computer Information Systems student, I understand the challenges of managing assignments from different courses. My goal is to develop a simple application that helps students organize their responsibilities, monitor their progress, and complete assignments on time.

According to Zimmerman (2002), planning and monitoring progress are important parts of self-regulated learning. My application supports these practices by providing students with a central location to manage their academic responsibilities.

## 2. Previous Project Development

During the previous modules, I focused on developing the application concept, identifying the target audience, planning the user interface, and researching Android development technologies.

My previous Wiki pages documented the following topics:

- Initial project introduction and objectives.
- Application design and wireframe instructions.
- Location-based services in Android.
- SMS messaging in Android.
- SQLite database and Android application development.

These activities helped me understand different mobile application technologies and determine which features would be appropriate for my project.

For the current prototype, I selected TinyDB for local storage because it provides a straightforward method of storing assignment information within MIT App Inventor. Location-based services, SMS messaging, and SQLite were explored during earlier activities but are not implemented in the current prototype.

## 3. Current Development Environment

I am developing the application using MIT App Inventor, which provides a visual programming environment for creating mobile applications.

The development tools and technologies include:

- MIT App Inventor Designer.
- MIT App Inventor Blocks Editor.
- Event-driven programming.
- TinyDB local storage.
- DatePicker component.
- Spinner component.
- ListView component.
- Clock component.
- Notifier component.
- Sound component.
- Canvas component.
- GitHub repository.
- GitHub Wiki.
- Test in Web environment.

MIT App Inventor allows developers to connect user interface components with programming logic through visual blocks (MIT App Inventor, n.d.-a).

## 4. Current Application Design

The application contains a customized logo, a welcome message, and clearly labeled controls.

The main interface includes:

1. Assignment title input.
2. Course selection menu.
3. Due-date selection calendar.
4. Reminder preference checkbox.
5. Save Assignment button.
6. Upcoming Assignments list.
7. Mark as Completed button.
8. Completed and upcoming assignment counters.

I selected blue and purple colors for the main application controls and green for the completion button. These colors help users distinguish between saving and completing assignments.

The interface is designed to reduce unnecessary navigation by displaying the main features on one screen.

## 5. Module 5 Development Updates

During this stage, I progressed from application planning to a working prototype.

### Assignment Management

Students can enter an assignment title, select a course, choose a due date, and save the assignment.

The application supports multiple assignments and displays their information in the Upcoming Assignments list.

### Due-Date Selection

The application includes a calendar that allows students to select assignment deadlines.

The selected date is displayed in month/day/year format and stored with the corresponding assignment.

### Input Validation

The application checks whether required information has been entered before saving an assignment.

Validation messages help prevent incomplete assignment records.

### Persistent Data Storage

TinyDB stores assignment information and the completed assignment counter.

TinyDB provides persistent storage that allows information to remain available between application sessions (MIT App Inventor, n.d.-b).

During web testing, previously saved assignments remained available after reopening the application preview.

### Assignment Completion

Students can select an existing assignment and mark it as completed.

The application removes the selected assignment from the upcoming list and increases the completed assignment counter.

### Progress Tracking

The application displays the number of completed and upcoming assignments.

These counters update automatically when assignments are saved or completed.

### Multimedia Feedback

A completion sound plays when an assignment is successfully marked as completed.

The application also displays a confirmation message to provide visual feedback.

### Reminder Preference

Students can select whether they want a reminder for an assignment.

The reminder preference is stored successfully with the assignment information. However, automatic deadline notifications require additional development and testing.

## 6. Technical Challenges and Solutions

### Challenge 1: Due-Date Selection

During initial testing, the calendar opened correctly, but the selected date was not displayed on the due-date button.

As a result, the application continued to request a due date when I attempted to save an assignment.

The date-selection logic was corrected to retrieve the selected month, day, and year directly from the DatePicker component.

After the correction, the application successfully displayed and saved assignment deadlines.

This experience helped me understand the importance of event-driven programming and communication between application components.

### Challenge 2: Assignment Completion

During testing, the application displayed a message requesting that an assignment be selected before completion.

I verified that selecting an existing assignment and pressing the completion button correctly removed the assignment and updated the progress counters.

This validation helps prevent accidental completion of an unselected assignment.

### Challenge 3: Automatic Deadline Reminders

The reminder preference was successfully stored, but the automatic reminder notification did not appear during testing.

Additional changes to the reminder logic introduced stability problems in the web testing environment.

I decided to preserve the stable application version rather than risk affecting the features that were already working.

Automatic reminder notifications will remain a development priority for the final Module 8 submission.

## 7. Functional Testing Results

I performed functional testing using MIT App Inventor's Test in Web environment.

| Feature | Testing Result |
|---|---|
| Application launch and interface | Passed |
| Assignment title entry | Passed |
| Course selection | Passed |
| Due-date selection | Passed |
| Assignment saving | Passed |
| Multiple assignment storage | Passed |
| Upcoming assignment display | Passed |
| Mark as Completed | Passed |
| Progress counter | Passed |
| Automatic form reset | Passed |
| Reminder preference storage | Passed |
| Persistent storage in web preview | Passed |
| Completion sound | Passed |
| Automatic deadline notification | Pending |

During testing, I successfully saved multiple assignments with different deadlines and reminder preferences.

After completing assignments, the progress display showed two completed assignments and one upcoming assignment.

I also confirmed that the completion sound played successfully.

These results demonstrate that the core assignment management functionality is working in the web testing environment.

## 8. Version Changelog

The following version numbers represent development milestones used to document previous, current, and planned project updates.

### Version 1.0 – Initial Project Concept

**Status: Previous**

- Identified the academic assignment management problem.
- Defined the application purpose.
- Identified the target audience.
- Established the initial project objectives.

### Version 1.1 – Project Planning and Research

**Status: Previous**

- Created the GitHub repository.
- Established the project Wiki.
- Researched Android development technologies.
- Planned application features and components.

### Version 1.2 – Application Design

**Status: Previous**

- Developed the application interface.
- Added the application logo.
- Established the application color scheme.
- Added assignment entry and course selection controls.
- Designed the upcoming assignment display.

### Version 1.3 – Application Functionality

**Status: Previous**

- Implemented assignment-saving functionality.
- Added TinyDB local storage.
- Developed assignment completion logic.
- Added progress tracking.

### Version 1.4 – Troubleshooting and Corrections

**Status: Previous**

- Investigated the due-date selection issue.
- Corrected date-selection and display logic.
- Verified assignment-saving functionality.
- Preserved a stable working application version.

### Version 1.5 – Module 5 Progress

**Status: Current**

- Tested multiple assignment records.
- Verified due-date selection.
- Verified assignment completion.
- Confirmed progress counter updates.
- Tested persistent storage in the web environment.
- Verified completion sound.
- Confirmed reminder preference storage.
- Identified automatic reminders as a remaining improvement.
- Prepared updated project documentation and version history.

### Version 2.0 – Final Application

**Status: Future**

- Improve automatic deadline notifications.
- Perform additional Android device or emulator testing.
- Review application accessibility and usability.
- Verify final application stability.
- Complete GitHub documentation.
- Prepare the final application for Module 8 submission.

## 9. Analysis and Lessons Learned

This project has helped me understand that mobile application development involves more than creating a visually appealing interface.

The due-date selection issue demonstrated that application components must communicate correctly with programming logic. Even when an interface appears complete, individual features may require additional testing.

I also learned the importance of preserving a stable version before introducing new changes. When the reminder modifications affected application stability, maintaining a working backup allowed development to continue without losing previously tested functionality.

Using TinyDB demonstrated how persistent storage improves the practical usefulness of an application. Students need to access their assignments across multiple sessions rather than enter the same information repeatedly.

GitHub provides a structured environment for maintaining project files and documenting development changes (GitHub, n.d.).

These experiences strengthened my understanding of event-driven programming, application testing, troubleshooting, data storage, and version control.

## 10. Future Development Plan

Before the final Module 8 submission, I plan to:

- Improve automatic deadline reminder notifications.
- Test the application on an Android device or emulator.
- Verify functionality outside the web testing environment.
- Review interface accessibility and readability.
- Complete final functional testing.
- Maintain updated project files in GitHub.
- Prepare the final application and documentation.

My priority is to improve the remaining functionality while preserving the stability of the current application.

## 11. Conclusion

The Student Assignment Organizer has progressed from an initial project idea to a functional application prototype.

The current version successfully supports assignment entry, course selection, deadline selection, multiple assignment storage, assignment completion, progress tracking, and audio feedback.

Although automatic deadline reminders require additional development, the core application features have been successfully demonstrated.

This project has provided valuable practical experience in Android application development, systematic troubleshooting, persistent data storage, and software documentation.

I will continue improving the application and preparing the final program for Module 8.

## References

GitHub. (n.d.). *About repositories*. https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories

MIT App Inventor. (n.d.-a). *MIT App Inventor*. https://appinventor.mit.edu/

MIT App Inventor. (n.d.-b). *Storage components*. https://ai2.appinventor.mit.edu/reference/components/storage.html

Zimmerman, B. J. (2002). Becoming a self-regulated learner: An overview. *Theory Into Practice, 41*(2), 64–70. https://doi.org/10.1207/s15430421tip4102_2
