# Tutor Finder Mobile App

Tudors Team 
***

Chunyao Li (Adam), Dylan Harkness, Kenneth Evans, Thais Da Silva
05/2020
Tutor Finder rev.1
***

# Objective/Purpose
Tutor Finder is a solution for matching students with available local tutors in the appropriate subject. The application will allow users to register as either students or tutors and present the applicable User Interface. Students and tutors are notified if each selects the other; in this respect, the basic paradigm is like existing dating applications.

# Scope
There are two types of users, students, and tutors. User information is stored locally and on the cloud server. The Tutor Finder is location-based. Tutors can be found based on the phone’s location, the default, or the location entered by the student. Tutors also must enter their work location into the application. Students and tutors must select each other before the server sends notification of a match to the student and tutor.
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

# TOR

# State Diagram




