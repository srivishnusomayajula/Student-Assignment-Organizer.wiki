# Student Assignment Organizer – App Design Instructional Guide

## 1. Purpose of This Guide

This guide explains how to plan an Android application using user interface (UI) design, user experience (UX) design, and wireframes.

My example project is the Student Assignment Organizer, an Android app I want to develop to help college students manage assignments, deadlines, and reminders.

## 2. Understanding the Users

Before creating an application, developers should identify who will use it and what problems they need to solve.

For my project:

- **Who:** College students managing several courses.
- **What:** An application for assignments, deadlines, and reminders.
- **When:** Students can use it when receiving assignments or planning their week.
- **Where:** At home, on campus, or while traveling.
- **How:** Students can enter assignments, choose due dates, and check upcoming work.
- **Why:** To make organizing coursework easier.

These questions help developers design an application around users' needs.

## 3. Important UI Design Principles

The Mockplus article explains important concepts for Android app design (Mockplus, n.d.).

**Visual hierarchy:** Important information should be easy to notice. I would display upcoming assignments prominently on the Home screen.

**Consistency:** Navigation buttons should appear in familiar locations throughout the application.

**Accessibility:** Text should be readable, buttons should have clear labels, and information should not depend only on color.

**Responsive design:** Screens should display correctly on different Android phone sizes.

**User feedback:** The application should tell students when an action succeeds or when something needs correction.

These principles help developers create applications that are easier to understand.

## 4. Creating Wireframes

A wireframe is a basic drawing of an application's screen layout. It helps developers decide where buttons, text, and other elements will appear before writing code.

For my Student Assignment Organizer, I created hand-drawn and digital wireframes for three screens.

### Home Screen

The Home screen shows upcoming assignments and due dates. Students should be able to find important deadlines quickly.

### Add Assignment Screen

This screen includes an assignment title, course selection, due date, reminder option, and Save button.

### Calendar Screen

This screen helps students view assignments by date.

I also practiced creating a Home screen using Justinmind. Moving from a hand-drawn sketch to a digital design helped me understand how wireframes support application development.

**Wireframe images:** My existing hand-drawn wireframe, digital three-screen wireframe, and Justinmind Home screen image here.




<img width="1774" height="887" alt="Hand-Drawn Student Assignment Organizer" src="https://github.com/user-attachments/assets/a72ab8a0-2911-4696-b9e3-b3fd21466269" />





<img width="1754" height="897" alt="Student Assignment Organizer Wireframe (3)" src="https://github.com/user-attachments/assets/d74d81a0-1c78-4528-8417-2d5c158f401b" />





<img width="1440" height="900" alt="AfterMe_Dashboard_Wireframe" src="https://github.com/user-attachments/assets/558e6d3b-2cbb-48fb-b5a6-360e993028bd" />




### My Experience Using Justinmind

I used Justinmind to create and practice designing mobile application screens. I learned how to add text, buttons, and other elements to a screen. Although I did not save the completed design, I took a screenshot of my work while using Justinmind. This experience helped me understand how digital wireframes are created and how I can use these skills to improve my Student Assignment Organizer.


## 5. Applying Google's Design Guidelines

Google's Interactive Canvas guidelines explain how visual experiences can present information clearly and respond to user actions (Google for Developers, n.d.-a).

Although Interactive Canvas was created for Google Assistant, some of its design ideas can also help with regular Android applications.

For my project, I would keep the Home screen focused on upcoming assignments rather than displaying every feature at once.

I would also use clear instructions and helpful messages when students enter incomplete information.

For example, the application could display:

- "Assignment saved successfully."
- "Please enter an assignment title."
- "Please select a due date."

These messages would help students understand what is happening.

## 6. Google's Conversation Design Topics

Google's conversation design resources explain several topics that developers can use when planning interactions (Google for Developers, n.d.-b).

**Understanding users:** Identify the needs and goals of the people using the application.

**Conversation design process:** Plan how users move through tasks.

**Personas:** Describe examples of typical users and their needs.

**Drafting conversations:** Plan the instructions, questions, and responses an application might provide.

**Multiple devices:** Consider how the experience changes across devices.

**Style guide:** Use consistent and understandable wording.

**Conversational components:** Learn how prompts and responses guide users.

**Error handling:** Help users recover when something goes wrong.

**Visual components:** Organize information with lists, cards, and other interface elements.

My Student Assignment Organizer is not a voice-controlled application. However, I can apply these concepts to its navigation, instructions, and feedback messages.

## 7. Learning From Google's Interactive Canvas Walkthrough

Google's Interactive Canvas walkthrough demonstrates how a visual application can respond to user input and update information on the screen (Google for Developers, n.d.-c).

The example uses a word game. I learned that developers should think about what happens before, during, and after a user interacts with an application.

For my Student Assignment Organizer, I would plan the following process:

1. A student opens the Add Assignment screen.
2. The student enters an assignment title.
3. The student selects a course and due date.
4. The student clicks Save.
5. The application checks the entered information.
6. The application displays confirmation and updates the assignment list.

This is a planned feature, not something I have completed yet.

## 8. Digital Infrastructure Considerations

The Cognizant white paper discusses ten considerations for digital infrastructure (Aravamudhan, 2020).

1. Continuous improvement
2. Serverless architecture
3. Loose coupling
4. Planning for failure
5. Managed platform services
6. Performance and availability monitoring
7. Security
8. Logging
9. Cost optimization
10. Load balancing

For my project, security and reliability are especially important.

I would like students to access their assignments even when an internet connection is unavailable. In the future, I could consider cloud synchronization across multiple devices.

As the application grows, I would also need to think about performance, storage, and maintenance costs.

## 9. Testing the Wireframes

Testing helps developers discover problems before finishing an application.

I would ask college students to complete three tasks:

1. Find their next assignment deadline.
2. Add a new assignment.
3. Find an assignment on the calendar.

I would observe whether students can complete these tasks without confusion.

If students have difficulty finding buttons or understanding instructions, I would improve the wireframes and test them again.

## 10. Android Development Tools

I plan to use Android Studio, Java, and XML.

Java will help control application behavior, while XML will help organize the screen layouts.

I used Justinmind to practice creating a digital interface before developing the application.

My first goal is to create working Home, Add Assignment, and Calendar screens. I would consider advanced features later.

## 11. Conclusion

This module helped me understand that application design is more than selecting colors and placing buttons on a screen.

Developers need to understand users, plan the interface, create wireframes, and test whether people can complete tasks easily.

I want to use these ideas to continue improving my Student Assignment Organizer.

## References

Aravamudhan, S. (2020, April). *10 key digital infrastructure considerations*. Cognizant. https://www.cognizant.com/en_us/insights/documents/10-key-digital-infrastructure-considerations-codex3520.pdf

Google for Developers. (n.d.-a). *Design guidelines*. https://developers.google.com/assistant/interactivecanvas/design

Google for Developers. (n.d.-b). *Conversation design*. https://developers.google.com/assistant/conversation-design/welcome

Google for Developers. (n.d.-c). *Build an Interactive Canvas Action for Google Assistant with Actions Builder*. https://codelabs.developers.google.com/codelabs/builder-canvas

Mockplus. (n.d.). *The beginner's guide to Android app design*. https://www.mockplus.com/blog/post/android-app-design