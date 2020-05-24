# Tutor Finder Mobile App

### Tudors Team 
***

Chunyao Li (Adam), 

Dylan Harkness, 

Kenneth Evans,

Thais Da Silva

### 05/2020


### Tutor Finder rev.1
***

# Objective/Purpose
Tutor Finder is a solution for matching students with available local tutors in the appropriate subject. The application will allow users to register as either students or tutors and present the applicable User Interface. Students and tutors are notified if each selects the other; in this respect, the basic paradigm is like existing dating applications.

# Scope
There are two types of users, students, and tutors. User information is stored locally and on the cloud server. The Tutor Finder is location-based. Tutors can be found based on the phone’s location, the default, or the location entered by the student. Tutors also must register their work location into the application. Students and tutors must select each other before the server sends notification of a match to the student and tutor.
Revision 2 of the application is expected to add calendaring to support the scheduling of tutor sessions.
Payment feature to tutor fees is scheduled for revision 3.

# Project Details

## 1. Use Case Scenario


![usercasestudent](https://github.com/Thaisap/ISIT322/blob/master/WikiPhotos/usecasediagram%20(2).png)

1.Launch App

2.Login/Create Profile

3.Enter Subject

4.Enter Location & Search for Tutors

5.Review Tutors

6.Select Tutor


![usecasetutor](https://github.com/Thaisap/ISIT322/blob/master/WikiPhotos/usecasediagram%20(3).png)

1.Launch App

3.Login/Create Profile

4.Enter Subject(s)

5.Enter Location

6.Review Students

7.Select Student(s)

# List Of Steps

### Student:

1. Launch the app

  1.1 Establish a secure connection to the cloud server

  1.2 Login/Create new account screen displays

2. Create a profile

  2.1 Profile saved locally and on the cloud server

3. Enter a subject

  3.1 App asks, ‘Search from current location or search from profile location?’

4. Review tutors

  4.1 The app displays a list of tutors from cloud server based on criteria from 3.1 above

  4.2 Review tutor’s profile

5. Select a tutor

  5.1 Selection saved to cloud server & locally

  5.2 Notification sent to tutor and student if each selects the other

###  Tutor:

1. Launch the app

  1.1 Establish a secure connection to the cloud server

  1.2 Login / Create new account screen displays

2. Create a profile

  2.1 Enter subject(s) into the profile

  2.2 Enter a location into the profile

  2.3 Profile saved locally and on the cloud server

3. Review students

  3.1 The app displays a list of students that have selected you

  3.2 Review each student’s profile

4. Select student(s)

  4.1 Selection saved to the cloud server

  4.2 Notification sent to tutor and student if each selects the other


# Tests
![TestsForm](https://github.com/Thaisap/ISIT322/blob/master/WikiPhotos/test.JPG)

# Activity Diagram
![ActivityDiagram](https://github.com/Thaisap/ISIT322/blob/master/WikiPhotos/activitydiagram.JPG)

1.Launch App

2.Secure Connection

3.Login/Create Profile

4.Enter Subject(s)

5.Enter Location

6.Review Tutors / Students

7.Select Tutor / Student(s)

8.Notifications Sent

# Sequence Diagram
![SequenceDiagram](https://github.com/Thaisap/ISIT322/blob/master/WikiPhotos/sequencediagram.JPG)

# Class Diagram
![ClassDiagram](https://github.com/Thaisap/ISIT322/blob/master/WikiPhotos/Classdiagram.JPG)

# ERD
![ERD DIAGRAM](https://github.com/Thaisap/ISIT322/blob/master/WikiPhotos/ERD.JPG)

# CRC
![CRC DIAGRAM](https://github.com/Thaisap/ISIT322/blob/master/WikiPhotos/CRC.JPG)
![CRC DIAGRAM CONT](https://github.com/Thaisap/ISIT322/blob/master/WikiPhotos/CRC1.JPG)

# Requirements
1. When the user launches the app a splash screen shall display

  1.1. The app shall establish a secure connection to the server

2. The app shall display a login screen after the secure connection to the server is established

  2.1. The login screen will have a field to enter the username

  2.2. The login screen will have a field to enter the password

  2.3. The login screen will have a button to create a new user profile

  2.4. The login screen will have a login button

3. The app shall remain at the login screen until there is a successful login

  3.1. The app shall verify login credentials against the credentials stored on the server

  3.2. The app shall verify login credentials against the credentials stored on the local storage

4. The app shall remain at the login screen until the create new user profile button is pressed

  4.1. When the create new user profile button is pressed the app shall display the new user screen

    4.1.1. The new user screen will have a field for the user to enter their username

    4.1.2. The new user screen will have a field for the user to enter their password

    4.1.3. The new user screen will have a field for the user to enter their location

    4.1.4. The new user screen will have a multi-select field to select subjects

    4.1.5. The new user screen will have a field to select either student or tutor

    4.1.6. The new user screen will have a field for the user’s telephone number

      4.1.6.1. The telephone number field will be pre-filled with the device phone number, but allow the user to change the number

    4.1.7. The new user screen will have a field for the user’s Email address 

    4.1.8. The new user screen will have a save button

  4.2. After the save button is clicked the app will save the profile to the server and on local storage

  4.3. After the new profile is saved the app shall display the main screen

5. After a successful login, the app shall display the main screen

  5.1. The main screen will have a field that displays the profile’s subjects

  5.2. The main screen will have a field that displays the profile’s location

  5.3. The main screen will have a button to toggle the location between the GPS location and the profile location

  5.4. The main screen will have a button to edit the profile

  5.5. The main screen will have a button to search the database for matches

    5.5.1. For a student profile, the database search will return a list of matching tutors

    5.5.2. For a tutor profile, the database search will return a list of matching students

6. After the database search list returns, the app shall display the review screen

  6.1. The review screen will support the swipe gesture to navigate through the list of profiles

  6.2. For a student profile, the review screen will display the profile of one tutor at a time

  6.3. For a student profile, the review screen will have a select tutor button

    6.3.1. When the select tutor button is pressed, the app will send the displayed tutor selection to the server and save the displayed tutor on the local storage

  6.4. For a tutor profile, the review screen will display the profile of one student at a time

  6.5. For a tutor profile, the review screen will have a select student button

    6.5.1. When the select student button is pressed, the app will save the displayed student in temporary memory

  6.6. For a tutor profile, the review screen will have a send student selections button

    6.6.1. When the selections button is pressed, the app will send the list of selected students to the server and save the list of selected students on the local storage

7. The server will search the database for matches where students and tutors have selected each other

8. The server will send notifications with contact information to each student and tutor according to the settings in the individual’s profile.

9. The server will send a notification with contact information to each user’s app

  9.1. The app will store the notification on the local storage

10. The app will display a successful message with the details to the user  

11. The app shall have an edit profile screen

     11.1.  When the edit profile button is pressed the app shall display the edit profile screen Refer to 5.4

     11.1.1. The edit profile screen will display the user type, either Student or Tutor

     11.1.2. The edit profile screen will have a pre-filled editable field for the username

     11.1.3. The edit profile screen will have a pre-filled editable field for the password

     11.1.4. The edit profile screen will have a pre-filled editable field for the location

     11.1.5. The edit profile screen will have a pre-filled editable multi-select field for the subjects

     11.1.6. The edit profile screen will have a pre-filled editable field for the user’s phone number

     11.1.7. The edit profile screen will have a pre-filled editable field for the user’s Email address

     11.1.8. The edit profile screen will have a save button

     11.1.9. The edit profile screen will have a delete button

  11.2. After the save button is clicked the app will save the profile to the server and on local storage

     11.2.1.After the profile is saved the app shall display the main screen

  11.3. After the delete button is clicked the app will delete the profile from local storage and send the delete information to the server

     11.3.1. After the profile is deleted the app shall display the login screen

***


# State Diagram
![State Diagram](https://github.com/Thaisap/ISIT322/blob/master/WikiPhotos/statediagram.jpeg)

# TOR
