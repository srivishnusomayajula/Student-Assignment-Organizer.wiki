## Introduction

The Student Assignment Organizer is an Android application designed to help college students manage assignments, quizzes, projects, and academic deadlines. In this module, I am expanding my application concept by incorporating location-based services and networking.

The purpose of this feature is to provide useful academic reminders based on a student's location while maintaining privacy, security, and user control.

## 1. Learning Objectives

- Understand how location-based services work.
- Explore GPS, Wi-Fi, and cellular location technology.
- Understand networking in Android applications.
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
- Wi-Fi networks
- Cellular network information

Location information is commonly represented using latitude and longitude coordinates.

Applications can use this information to provide directions, identify nearby places, calculate distances, and generate location-based reminders.

## 4. Exploring MIT App Inventor

The Android, Where's My Car? tutorial demonstrates how location technology can help users remember where they parked their vehicles.

The application uses concepts such as:

- LocationSensor to obtain location information.
- TinyDB to save location coordinates.
- ActivityStarter to open a mapping application.

The same concept could be applied to my Student Assignment Organizer by saving important campus locations, such as the library, classrooms, and computer laboratories.

### Proposed Exploration Procedure

1. Open MIT App Inventor.
2. Review the Android, Where's My Car? tutorial.
3. Examine the LocationSensor component.
4. Explore how latitude and longitude are obtained.
5. Review how location information is stored using TinyDB.
6. Explore how saved coordinates can be used to open a map.

Tutorial:

https://645.tweb.appinventor.mit.edu/explore/ai2/wheres-my-car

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

## 6. Creating the Android Project

1. Open Android Studio.
2. Create a new project.
3. Select Empty Activity.
4. Enter StudentAssignmentOrganizer as the project name.
5. Select Java as the programming language.
6. Complete the project configuration.
7. Add a compatible Google Play Services Location dependency to the module-level Gradle file.
8. Synchronize the project.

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

Android applications must also request location permission at runtime.

Users should be informed about why location access is needed before granting permission.

Background location access should only be requested separately when necessary for an optional background reminder feature.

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

## 9. Retrieving Location Information Using Java

Android's FusedLocationProviderClient combines available location sources to provide location information efficiently.

The following Java example demonstrates requesting location permission and retrieving a location.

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
        Button locationButton = findViewById(R.id.locationButton);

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
                locationText.setText("Unable to retrieve location."));
    }
}
```

After granting permission, the user can press the location button again.

This example retrieves the last available location, which may be outdated or unavailable. A production application should request a fresh location when necessary.

The package name must match the actual Android project.

## 10. Integrating Location Information with SQLite

SQLite can store academic information together with saved locations.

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

Geofencing events may not occur immediately, so important assignment deadlines should also have regular time-based reminders.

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

## 13. Exploring what3words Technology

what3words divides the world into three-meter-by-three-meter squares and assigns a unique three-word address to each square.

This technology could help students identify specific campus entrances, parking locations, or meeting points.

For example, students working on a group project could share the three-word address of their meeting location.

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
| Educational applications | Campus navigation and academic reminders |

These examples demonstrate that location technology is useful beyond gaming and entertainment.

## 15. Security and Privacy

Location information is sensitive and should be handled responsibly.

My application would follow these practices:

- Request location permission only when needed.
- Allow students to disable location-based features.
- Avoid unnecessary continuous location tracking.
- Protect network communication using HTTPS.
- Avoid sharing location information without consent.
- Store only information necessary for academic reminders.
- Allow students to delete saved locations.
- Reduce unnecessary location updates to conserve battery power.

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
9. Test offline access to saved assignments.
10. After implementing geofencing, simulate entering a saved location and verify the reminder.

### Expected Results

| Test | Expected Result |
|---|---|
| Location permission granted | Application can request location information |
| Location permission denied | Application continues without location features |
| Location unavailable | Helpful error message appears |
| Internet unavailable | Locally saved assignments remain accessible |
| Enter saved geofence | Reminder is generated after geofencing is implemented |
| Reminders disabled | Location-based reminders are not generated |

These are proposed test cases and expected results, not completed test results.

## 17. Conclusion

Location-based services and networking can make Android applications more useful by providing relevant information at appropriate locations and times.

By combining Java, XML, SQLite, location APIs, and secure networking, I could expand my Student Assignment Organizer into an application that supports students both inside and outside the classroom.

My goal is to help students stay organized while protecting their privacy and giving them control over how their location information is used.

## References

Android Developers. (n.d.). *Build location-aware apps.*

https://developer.android.com/training/location

MIT App Inventor. (n.d.). *Android, where's my car?*

https://645.tweb.appinventor.mit.edu/explore/ai2/wheres-my-car

MindK. (n.d.). *Geolocation app development.*

https://www.mindk.com/blog/build-a-geolocation-app/

Nield, D. (2018). *How location tracking actually works on your smartphone.* Gizmodo.

https://gizmodo.com/how-location-tracking-actually-works-on-your-smartphone-1828356441

what3words. (n.d.). *About us.*

https://what3words.com/about-us/
