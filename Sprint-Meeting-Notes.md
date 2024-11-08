# Sprint Meeting Notes!!
## November 7th Lab Meeting
Attendance: everyone

Completed Tasks:
* Mack: Figma is chunked up, meeting notes compiled
* Atty: Able to demo on phone as emulator, other polish
* Sam: event list more
* Max: facilities but slightly bugged
* Dongping: notifs but slightly bugged 
* Chloe: Modify imagelist.java to test, some unit tests


Must Finish:
Tests, javadocs, uml

Assigned Work:
* Mack: Check over code and UML that, compile Figma in wiki, compile sprint notes in wiki
* Atty:
* Sam: event on click - contact atty for details, unit tests
* Max: bug fix facilities
* Dongping: 
* Chloe: Documentation, Unit tests, UI tests

Notes:
* Code wise, a bit behind of half way but it looks good! 
* focus more on documentation and the paperwork stuff
* Location should be connected to facility
* The string for location in the event creation should be changed to description
* Image gen good
* Store the hash (of qr code) in database (firebase)
* Seth will test for edge cases :)

Test Requirements:
* Tests for model classes
* Test for some helper function
* For functions that validate data
* Tests for the user story path


UML Pointers:

* dependency - each fragment must be hosted by an activity
* Facilities to event - one to one?

Cardinality
* Each event must have a facility, one to one (cardinality
* Organizer must have to have a facility one to one
* Facility is 0 to many to an event
* User 0 to many event
* Event is 0 to many users

Demo:
**Before Thursday lab**, fill out the when2meet link sent

## Marill Meeting Notes - November 6th Meeting (4 PM - 6 PM)

Attendance: Sam, Mack, Atty, Dongping

Absent: Chloe and Max absent due to a midterm

Completed Tasks:

* Atty: QR Code stuff
* Sam: Event cards
* Mack: Ongoing Figma and UML adjustments
* Dongping: Ongoing Notifications

Currently working on:

* Atty: Fixing and polishing qr
* Sam: Events list
* Mack: Adjusting Figma for Notification change in lecture
* Dongping: Ongoing Notifs

Updates:
* Hazel said no need for in app notifications
* We built the messaging stuff inside
* Probably need to adjust or cut depending on how much work we need

Goals:
TESTS


## November 4th Afternoon/Evening

Attendance: Everyone in Attendance, scattered

Completed Tasks:
* Sam: Made Fragments, XMLs
* Atty: Events
* Mack: Updating info
* Chloe: Some unit tests


## October 31st Lab Sprint Meeting

Attendance: Everyone 

* Max: Started the project, Connected firebase, Firebase works
* Atty: started up first few slides of figma (log in and all)
* Sam: Split up US, Some more code stuff
* Doris: Working on two US; notificaitons
* Mack: UML based off of crc
* Chloe:testing
 
US done:
Registering user id on the firebase :3 thank u max and atty

Notes: 
* When you build a feature, make a test
* Dont need to do TDD, just test it before you pr it lol
* Also do javadocs with it 
* Just do everything at once
* Fragments - just a description for that class about what its about
* Unit tests is bad do it now :3

* We need eventactivity fragment
* List view of the home page

* Events profile and something else

Next thing:

* Sam: events fragment
* Mack: UML Diagram queen , Fixing figma, meeting ntoes
* Max: Backend, Organizer event waiting list
* Atty: Backend
* Dongping: Notifications
* Chloe：Testing, Documentation


