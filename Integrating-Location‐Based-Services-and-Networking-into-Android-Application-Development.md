## 4. Exploring MIT App Inventor

I explored the MIT App Inventor tutorial, Where's My Car?, including its user interface, programming blocks, and application behavior.

The application demonstrates how location services, persistent database storage, and mapping technology work together.

### Components and Their Functions

| Component | Function |
|---|---|
| LocationSensor | Retrieves the current address, latitude, and longitude. |
| LocationChanged | Updates location information when new readings become available. |
| RememberButton | Allows users to save their current location. |
| TinyDB.StoreValue | Stores location information for future use. |
| TinyDB.GetValue | Retrieves previously saved information. |
| DirectionsButton | Prepares directions to the saved location. |
| ActivityStarter | Opens Google Maps. |
| Screen1.Initialize | Restores saved location information when the application reopens. |

### Applying These Concepts to My Application

I could apply these concepts to my Student Assignment Organizer by allowing students to save important campus locations, such as libraries, classrooms, and laboratories.

Instead of TinyDB, my proposed Android application would use SQLite to store academic information and saved locations. Students could retrieve these locations, access directions, and receive relevant academic reminders.

Reviewing this tutorial helped me understand how event-driven programming, location services, database storage, and networking can work together in a practical mobile application.

The tutorial and programming blocks were reviewed. Installation and hands-on testing of the sample application have not yet been performed.

### MIT Tutorial

https://appinventor.mit.edu/explore/ai2/wheres-my-car