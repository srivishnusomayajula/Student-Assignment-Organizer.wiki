## Introduction

The Student Assignment Organizer is an Android application designed to help college students manage assignments, quizzes, projects, and academic deadlines. In this module, I am expanding my application concept by incorporating location-based services and networking.

The purpose of this feature is to provide useful academic reminders based on a student's location while maintaining privacy, security, and user control.

## 1. Learning Objectives

- Understand how location-based services work.
- Explore GPS, Wi-Fi, and cellular location technology.
- Understand networking in Android applications.
- Explore the MIT App Inventor Where's My Car? application.
- Understand event-driven programming and persistent data storage.
- Design a location-based reminder interface.
- Connect location information with an SQLite database.
- Understand Android location permissions.
- Explore geofencing and location-based notifications.
- Protect user information and location privacy.
- Test location-based features using an Android emulator.

## 2. Development Tools

- Android Studio
- Java
- XML
- SQLite Database
- Android Location Services
- Google Play Services Location API
- Android Emulator
- MIT App Inventor
- GitHub

## 3. Understanding Location-Based Services

Location-based services allow mobile applications to provide information based on the geographical position of a device.

Android devices can determine their location using:

- GPS satellite signals
- Nearby Wi-Fi networks
- Cellular network information

Location information is commonly represented using latitude and longitude coordinates.

Applications can use this information to provide directions, identify nearby places, calculate distances, and generate location-based reminders.

Location-based technology is useful in education, transportation, healthcare, retail, emergency services, and many other industries. Its purpose extends beyond gaming and entertainment.

## 4. Exploring MIT App Inventor

I explored the MIT App Inventor tutorial, Where's My Car?, including its user interface, programming blocks, database storage, and application behavior.

The application helps users remember where they parked their vehicles and obtain directions back to the saved location.

This tutorial demonstrates how location services, persistent database storage, user interface design, and mapping technology can work together.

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
| Join | Combines text and geographical coordinates to construct a mapping URL. |

### Understanding the User Interface

The application displays two main sections:

- Current Location
- Remembered Place

The current location section displays the user's address and GPS coordinates.

The remembered place section displays previously saved location information.

The Remember My Current Location button allows the user to save the current position.

The Show Directions From Current to Remembered button allows the user to obtain directions to the saved location.

### Understanding Event Handlers

The tutorial demonstrates four important event handlers.

#### LocationSensor1.LocationChanged

This event updates the displayed address, latitude, and longitude when the device receives a new location reading.

It also enables the Remember button after location information becomes available.

#### RememberButton.Click

This event saves the current address and coordinates using TinyDB.

The saved information remains available even after the application is closed.

#### DirectionsButton.Click

This event combines the current and saved coordinates into a mapping URL.

ActivityStarter then launches Google Maps to provide directions.

#### Screen1.Initialize

This event retrieves previously stored location information when the application opens.

It demonstrates the importance of persistent database storage.

### Application Workflow

```text
Obtain Current Location
          |
          v
Display Address and Coordinates
          |
          v
User Selects Remember Location
          |
          v
Save Information in TinyDB
          |
          v
Retrieve Saved Location
          |
          v
Open Google Maps for Directions
```

### Applying These Concepts to My Application

I could apply a similar approach to my Student Assignment Organizer by allowing students to save important campus locations, such as libraries, classrooms, and computer laboratories.

Instead of TinyDB, my proposed Android application would use SQLite to store academic information and saved locations.

Students could retrieve these locations, access directions, and receive relevant academic reminders.

Reviewing this tutorial helped me understand how event-driven programming, location services, database storage, and networking can work together in a practical mobile application.

The tutorial and programming blocks were reviewed. Installation and hands-on testing of the sample application have not yet been performed.

### MIT App Inventor Tutorial

https://appinventor.mit.edu/explore/ai2/wheres-my-car

## 5. Designing the Location-Based Interface

The proposed interface would allow students to save academic locations and manage location-based reminders.

### Proposed Screen Layout

```text
-----------------------------------
     Student Assignment Organizer
-----------------------------------

Assignment: Research Paper

Course: COM 437

Location: University Library

Reminder Radius: 150 meters

Location Reminder: ON

[ Get Current Location ]

[ Save Location ]

[ View Saved Locations ]

[ Open Map ]

-----------------------------------
```

The interface would use clear labels, readable text, and accessible buttons.

Students would have the option to enable or disable location-based reminders.

The intended users are college students who need assistance managing assignments and academic responsibilities.

## 6. Creating the Android Project

1. Open Android Studio.
2. Create a new project.
3. Select Empty Activity.
4. Enter StudentAssignmentOrganizer as the project name.
5. Select Java as the programming language.
6. Complete the project configuration.
7. Add a compatible Google Play Services Location dependency to the module-level Gradle file.
8. Synchronize the project.

The location library version should be compatible with the project's Android SDK and Gradle configuration.

## 7. Configuring Android Permissions

Location permissions must be declared in the AndroidManifest.xml file.

```xml
<uses-permission
    android:name="android.permission.ACCESS_FINE_LOCATION" />

<uses-permission
    android:name="android.permission.ACCESS_COARSE_LOCATION" />

<uses-permission
    android:name="android.permission.INTERNET" />

<uses-permission
    android:name="android.permission.ACCESS_NETWORK_STATE" />
```

These declarations belong inside the manifest element and outside the application element.

Android applications must also request location permission at runtime.

Users should understand why location access is needed before granting permission.

Background location access should only be requested separately when necessary for an optional background reminder feature.

Applications should continue providing their regular functions when users decline location permissions.

## 8. Designing the XML Layout

The following example creates a simple interface for displaying the current location.

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Location-Based Reminders"
        android:textSize="24sp"
        android:gravity="center" />

    <Button
        android:id="@+id/locationButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Get Current Location" />

    <TextView
        android:id="@+id/locationText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Location will appear here"
        android:textSize="18sp" />

</LinearLayout>
```

Save this example as activity_main.xml.

This example provides the basic interface for requesting and displaying location information. Additional controls would be needed for the complete proposed reminder feature.

## 9. Retrieving Location Information Using Java

Android's FusedLocationProviderClient combines available location sources to provide location information efficiently.

The following Java example demonstrates requesting location permission and retrieving the last available location.

```java
package com.example.studentassignmentorganizer;

import android.Manifest;
import android.content.pm.PackageManager;
import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;

import com.google.android.gms.location.FusedLocationProviderClient;
import com.google.android.gms.location.LocationServices;

public class MainActivity extends AppCompatActivity {

    private FusedLocationProviderClient locationClient;
    private TextView locationText;

    @Override
    protected void onCreate(Bundle savedInstanceState) {

        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        locationText = findViewById(R.id.locationText);

        Button locationButton =
            findViewById(R.id.locationButton);

        locationClient =
            LocationServices.getFusedLocationProviderClient(this);

        locationButton.setOnClickListener(v -> getLocation());
    }

    private void getLocation() {

        if (ActivityCompat.checkSelfPermission(this,
                Manifest.permission.ACCESS_FINE_LOCATION)
                != PackageManager.PERMISSION_GRANTED
                && ActivityCompat.checkSelfPermission(this,
                Manifest.permission.ACCESS_COARSE_LOCATION)
                != PackageManager.PERMISSION_GRANTED) {

            ActivityCompat.requestPermissions(this,
                new String[]{
                    Manifest.permission.ACCESS_FINE_LOCATION,
                    Manifest.permission.ACCESS_COARSE_LOCATION
                }, 100);

            return;
        }

        locationClient.getLastLocation()
            .addOnSuccessListener(location -> {

                if (location != null) {

                    double latitude = location.getLatitude();
                    double longitude = location.getLongitude();

                    locationText.setText(
                        "Latitude: " + latitude +
                        "\nLongitude: " + longitude);

                } else {

                    locationText.setText(
                        "Location unavailable. Please try again.");
                }
            })
            .addOnFailureListener(error ->
                locationText.setText(
                    "Unable to retrieve location."));
    }
}
```

After granting permission, the user can press the location button again.

The package name must match the actual Android project.

This example retrieves the last available location, which may be outdated or unavailable. A production application should request a fresh location when necessary.

## 10. Integrating Location Information with SQLite

SQLite can store academic information together with saved locations.

The MIT App Inventor tutorial demonstrates persistent storage using TinyDB. My proposed Android application would apply the same general concept using SQLite.

### Proposed Database Structure

| Field | Data Type | Purpose |
|---|---|---|
| assignment_id | INTEGER | Unique assignment identifier |
| assignment_name | TEXT | Assignment title |
| course_name | TEXT | Course information |
| due_date | TEXT | Assignment deadline |
| location_name | TEXT | Saved academic location |
| latitude | REAL | Latitude coordinate |
| longitude | REAL | Longitude coordinate |
| reminder_radius | REAL | Reminder distance in meters |
| reminder_enabled | INTEGER | Reminder preference |

### Example SQL Statement

```sql
CREATE TABLE location_reminders (
    assignment_id INTEGER PRIMARY KEY,
    assignment_name TEXT NOT NULL,
    course_name TEXT,
    due_date TEXT,
    location_name TEXT,
    latitude REAL,
    longitude REAL,
    reminder_radius REAL DEFAULT 150,
    reminder_enabled INTEGER DEFAULT 0
);
```

The database would allow students to associate an assignment with a particular campus location.

Parameterized queries should be used when inserting or retrieving information.

Persistent storage would allow students to retrieve saved assignments and locations after closing and reopening the application.

## 11. Implementing Geofencing

Geofencing creates a virtual boundary around a geographical location.

For example, a student could establish a 150-meter boundary around the university library.

When the student enters that area, the application could display a reminder about an upcoming research assignment.

### Proposed Geofencing Procedure

1. Allow the student to select a location.
2. Obtain the latitude and longitude.
3. Save the coordinates in SQLite.
4. Allow the student to choose a reminder radius.
5. Create a geofence using Android's GeofencingClient.
6. Register a PendingIntent to receive geofence events.
7. Handle the event using a BroadcastReceiver.
8. Display an academic reminder through a notification.

The implementation must follow Android's background location and notification permission requirements.

Geofencing events may not occur immediately. Important assignment deadlines should also have regular time-based reminders.

### Practical Example

A student has a research paper due on Friday.

When the student arrives near the university library, the application could display a reminder to collect research materials.

This feature would help students complete academic tasks at appropriate locations without requiring continuous interaction with the application.

## 12. Understanding Networking in Android

Networking allows Android applications to communicate with servers and other online services.

For the Student Assignment Organizer, networking could support:

- Synchronizing assignments across devices.
- Retrieving updated academic information.
- Accessing online maps.
- Sharing assignment information.
- Backing up academic records.
- Receiving updated campus information.

### Proposed Network Architecture

```text
Student Android Application
            |
            v
     HTTPS Connection
            |
            v
      Application Server
            |
            v
       Online Database
```

SQLite would provide local storage so students could continue accessing saved assignments when internet access is unavailable.

Network requests should be performed outside the main user interface thread to maintain application responsiveness.

The application should also handle connection failures and synchronize information when a network connection becomes available again.

Secure HTTPS communication would help protect information exchanged between the application and its server.

## 13. Exploring what3words Technology

what3words divides the world into three-meter-by-three-meter squares and assigns a unique three-word address to each square.

This technology could help students identify specific campus entrances, parking locations, or meeting points.

For example, students working on a group project could share the three-word address of their meeting location.

This could be helpful when a university building has several entrances or when a meeting location does not have a separate street address.

Integrating this feature would require an appropriate what3words service or API and compliance with its usage requirements.

Website:

https://what3words.com/about-us/

## 14. Real-World Applications

Location-based services are used in many industries.

| Application | Purpose |
|---|---|
| Google Maps | Navigation and directions |
| Uber | Connecting passengers with nearby drivers |
| Food delivery applications | Tracking deliveries |
| Retail applications | Finding nearby stores |
| Emergency services | Communicating incident locations |
| Healthcare applications | Finding nearby medical facilities |
| Educational applications | Campus navigation and academic reminders |
| Where's My Car? | Saving and retrieving vehicle parking locations |

These examples demonstrate that location technology is useful beyond gaming and entertainment.

### Applying the Who, What, When, Where, How, and Why Concepts

| Concept | Application to Student Assignment Organizer |
|---|---|
| Who | College students managing academic responsibilities |
| What | Location-based reminders and saved campus locations |
| When | When students approach relevant academic locations |
| Where | Libraries, classrooms, laboratories, and campus meeting areas |
| How | Android location APIs, SQLite, geofencing, and networking |
| Why | To help students stay organized and complete assignments efficiently |

Considering these questions helps developers design features that address actual user needs.

## 15. Security and Privacy

Location information is sensitive and should be handled responsibly.

My application would follow these practices:

- Request location permission only when needed.
- Explain why location information is collected.
- Allow students to disable location-based features.
- Avoid unnecessary continuous location tracking.
- Protect network communication using HTTPS.
- Avoid sharing location information without consent.
- Store only information necessary for academic reminders.
- Allow students to delete saved locations.
- Reduce unnecessary location updates to conserve battery power.
- Continue providing regular assignment management features when location access is denied.

These practices would help improve user trust, application performance, and overall user satisfaction.

## 16. Testing the Application

The Android emulator can be used to simulate different geographical locations.

### Testing Procedure

1. Run the application in the Android emulator.
2. Open the emulator's extended controls.
3. Select Location.
4. Enter simulated latitude and longitude coordinates.
5. Test the Get Current Location button.
6. Verify that the coordinates are displayed.
7. Test permission approval and denial.
8. Test the application when location information is unavailable.
9. After implementing SQLite storage, verify that saved locations remain available after reopening the application.
10. Test offline access to saved assignments.
11. After implementing geofencing, simulate entering a saved location and verify the reminder.
12. After implementing networking, test synchronization when the internet connection becomes available again.

### Expected Results

| Test | Expected Result |
|---|---|
| Location permission granted | Application can request location information |
| Location permission denied | Application continues without location features |
| Location unavailable | Helpful error message appears |
| Saved location retrieved | Previously stored coordinates are displayed |
| Application reopened | Saved information remains available after storage is implemented |
| Internet unavailable | Locally saved assignments remain accessible |
| Enter saved geofence | Reminder is generated after geofencing is implemented |
| Reminders disabled | Location-based reminders are not generated |
| Network connection restored | Synchronization resumes after networking is implemented |

These are proposed test cases and expected results, not completed test results.

## 17. Conclusion

Location-based services and networking can make Android applications more useful by providing relevant information at appropriate locations and times.

Exploring the MIT App Inventor Where's My Car? tutorial helped me understand how location sensors, event handlers, persistent database storage, and mapping applications can work together.

By combining Java, XML, SQLite, Android location APIs, geofencing, and secure networking, I could expand my Student Assignment Organizer into an application that supports students both inside and outside the classroom.

My goal is to help students stay organized while protecting their privacy and giving them control over how their location information is used.

As a Computer Information Systems student, understanding these technologies will help me design practical applications that address everyday problems and improve the user experience.

## References

Android Developers. (n.d.). *Build location-aware apps.*

https://developer.android.com/training/location

MindK. (n.d.). *Geolocation app development.*

https://www.mindk.com/blog/build-a-geolocation-app/

MIT App Inventor. (n.d.). *Where's my car?*

https://appinventor.mit.edu/explore/ai2/wheres-my-car

Nield, D. (2018). *How location tracking actually works on your smartphone.* Gizmodo.

https://gizmodo.com/how-location-tracking-actually-works-on-your-smartphone-1828356441

what3words. (n.d.). *About us.*

https://what3words.com/about-us/
