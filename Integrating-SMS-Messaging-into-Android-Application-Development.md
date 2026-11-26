
## Introduction

The Student Assignment Organizer is an Android application designed to help college students manage assignments, quizzes, projects, and deadlines. In this module, I am expanding my application concept by adding SMS messaging to improve communication and provide assignment reminders.

## 1. Learning Objectives

- Understand how SMS works in Android.
- Design a user-friendly messaging interface.
- Connect SQLite database information with SMS reminders.
- Use Java and Android Intents to prepare text messages.
- Understand messaging permissions, security, and privacy.
- Test SMS functionality in an Android emulator.

## 2. Development Tools

- Android Studio
- Java
- XML
- SQLite Database
- Android Emulator
- Android Intent
- Android SmsManager

## 3. Understanding SMS Technology

Short Message Service (SMS) allows mobile devices to exchange text messages through cellular networks. When a message is sent, the mobile carrier processes the message and forwards it toward the recipient.

Android applications can use SMS in two different ways:

- SmsManager allows an application to send messages directly when the required permissions and platform conditions are satisfied.
- Android Intent allows an application to open the existing messaging application with a prepared message.

For my Student Assignment Organizer, I would use the Intent approach because students can review their messages before sending them.

## 4. Designing the Messaging Interface

The proposed messaging screen will contain:

- Assignment name
- Course name
- Assignment deadline
- Recipient phone number
- Reminder message
- Send Reminder button

### Proposed Screen Layout

| Student Assignment Organizer |
|------------------------------|
| Assignment: Android Lab |
| Course: COM 437 |
| Due Date: November 29 |
| Phone Number: __________ |
| Message: Your assignment is due soon. |
| SEND REMINDER |

The interface should be simple, readable, and accessible to students with different needs.

## 5. Connecting SMS with SQLite

SQLite can store assignment information locally on an Android device.

The proposed database structure includes:

| Field | Data Type | Purpose |
|-------|-----------|---------|
| assignment_id | INTEGER | Unique assignment number |
| assignment_name | TEXT | Assignment title |
| course_name | TEXT | Course information |
| due_date | TEXT | Submission deadline |
| completion_status | INTEGER | Assignment progress |
| reminder_enabled | INTEGER | Reminder preference |

The following SQL statement demonstrates the proposed database structure:

```sql
CREATE TABLE assignments (
    assignment_id INTEGER PRIMARY KEY AUTOINCREMENT,
    assignment_name TEXT NOT NULL,
    course_name TEXT,
    due_date TEXT,
    completion_status INTEGER DEFAULT 0,
    reminder_enabled INTEGER DEFAULT 0
);
```

The application can retrieve assignment details from SQLite and use them to prepare a personalized reminder.

## 6. Creating the SMS Feature

### Step 1: Create the Android Project

Open Android Studio and create an Empty Activity project using Java.

### Step 2: Design the XML Interface

Add an EditText for the recipient's phone number, another EditText for the reminder message, and a Button to open the messaging application.

### Step 3: Add Java Code

The following example demonstrates how an Android Intent can prepare an SMS message.

```java
import android.content.Intent;
import android.net.Uri;
import android.widget.Toast;

private void sendReminder(String phoneNumber,
                          String assignmentName,
                          String dueDate) {

    if (phoneNumber.trim().isEmpty()) {
        Toast.makeText(this,
            "Enter a phone number",
            Toast.LENGTH_SHORT).show();
        return;
    }

    String message = "Reminder: Your assignment "
            + assignmentName
            + " is due on "
            + dueDate;

    Intent intent = new Intent(Intent.ACTION_SENDTO);
    intent.setData(Uri.fromParts("smsto", phoneNumber, null));
    intent.putExtra("sms_body", message);

    try {
        startActivity(intent);
    } catch (android.content.ActivityNotFoundException e) {
        Toast.makeText(this,
            "No messaging application available",
            Toast.LENGTH_SHORT).show();
    }
}
```

This method belongs inside the MainActivity class. It prepares a reminder and opens the messaging application. The student can review the information before sending the message.

## 7. Application Workflow

```mermaid
flowchart TD
    A[Open Student Assignment Organizer] --> B[Select Assignment]
    B --> C[Retrieve Details from SQLite]
    C --> D[Prepare Reminder Message]
    D --> E[Enter Recipient Phone Number]
    E --> F[Open SMS Application]
    F --> G[Review Message]
    G --> H[User Sends Message]
```

## 8. Testing the Application

The following test cases can help evaluate the proposed messaging feature.

| Test Case | Expected Result |
|-----------|----------------|
| Enter a valid phone number | Messaging application opens |
| Leave phone number empty | Validation message appears |
| Select an assignment | Correct assignment details are retrieved |
| Prepare a reminder | Message contains the correct deadline |
| Cancel the message | No SMS is sent |
| Messaging application unavailable | Error message appears |

An Android emulator can help test the interface and message preparation. Actual SMS delivery should be verified using a compatible physical device and cellular service.

## 9. Security and Privacy

Developers must protect users' personal information when implementing SMS features.

My application would follow these practices:

- Obtain permission before enabling reminders.
- Allow students to review messages before sending.
- Avoid unnecessary Android permissions.
- Protect personal information stored in the database.
- Prevent unwanted or duplicate messages.
- Allow users to disable reminders.

Using an SMS Intent avoids requesting direct SMS-sending permission because the existing messaging application handles transmission.

## 10. Business Applications of SMS

SMS technology can benefit many organizations. Healthcare providers can send appointment reminders, businesses can provide order updates, and educational institutions can communicate important deadlines.

From a business perspective, SMS can improve communication, customer satisfaction, and service efficiency. However, organizations must respect user consent and avoid excessive messaging.

## 11. Future Improvements

In future versions of my application, I would like to explore:

- Customizable assignment reminders
- Scheduled notifications
- Consent-based SMS gateway integration
- Multiple reminder preferences
- Accessibility improvements
- Improved database security

Automatic SMS delivery would require additional implementation, appropriate permissions or a messaging service, and user consent.

## Conclusion

This module helped me understand how Android application design, Java programming, SQLite databases, and SMS technology can work together.

The Student Assignment Organizer demonstrates how stored academic information can be converted into useful reminder messages. By combining these technologies, I can design an application that helps students manage their responsibilities and improve their time management.

## References

Android Authority. (n.d.). Android application development and SMS messaging.
https://www.androidauthority.com/send-sms-messages-app-development-856280/

SitePoint. (n.d.). How to handle SMS in Android.
https://www.sitepoint.com/how-to-handle-sms-in-android/

TutorialsPoint. (n.d.). Android - Sending SMS.
https://www.tutorialspoint.com/android/android_sending_sms.htm
