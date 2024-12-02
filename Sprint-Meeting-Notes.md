# Sprint Meeting Notes!!
## November 30th Online Sprint
What was done: 
* merged prs of admin + entrant draw
* we need to a dry run - we are expected to all talk (lowkey a struggle given tight time)
* date: TBD
* screenshare connection?
* lets use projector 

next thing:
sam:
* admin controls
* documentation

chloe:
* test facilities
* make other tests as dev cooks

mack:
* notifs + custom notifs
* spam OS notifs at start
* if doris cant: work on filtering entrants based on event selection (custom notifs with that)

atty:
* (slightly implemented/bugged) geolocation pop up on qr scan
* it will break with merge - fixing it

max:
* add functions after entrant draw and additional user stories that follow

doris:
* drawing entrants function debug

notes for everyone:
* let chloe know when ur done for test creation
* close project board stuff when done
* merge everything 

free action items:
* the list view event scroll is covered by the nav bar - some weird unscrollable areas? xml fix

## November 28th Lab Meeting
Updates:
Sam:
* started off admin stuff
* 40% done

Max:
* facility management - finished everything about it!
* event show in firebase
* facility profile done

Doris:
* entrant draw
* some bugs on documentId but getting thru it

Chloe:
* Tests + Documentation Ongoing
* Also working on Admin

Mack:
* UML
* Notifs seem morbid

Plan:
max - geolocation
sam - admin
chloe - tests
mack - notifs uml
doris - entrant draw + after functions

notif tips
* notif database - grab them and ping
* send notif put something in natabase
* when the log in check if theres notifs in database
* if there then show message
* push notifs

Geolocation tips: 
* picture of the map and put the dots there DO NOT use google maps jsut get it done
* use map of the world
* disregard the zoom - just get it done
* ^^ lat and longitude (this is also a hard thing) and put it on the map, nothing super detailed
* unit tests for classes wth logic
* getters and setters are not worth test unless theres validation (ex. password with requirements)

for US:
* happy path - show how the user goes thru when validates
* sad path - showing what happens when the user encounters an error
* focus on happy for now

Demo:
* 6 minute assign time slot
* enoug time for set up, demo as much as app, and answer questions
* glhf it may be doomed bc of time constraint
* also in front of class and :hazel:
* type c to hdmi converted (seth has one)
* for phone
* have a dry run so set up is fast
* make sure to have build of app on phone
* also might have to demo independently to TA because time might not be enough to show everything
* ^^ will not be able to demo all 44 US ,subset of features u wanna show and plan it 
* admin boolean user - just change the flag in firebase

## November 24th Online Sprint
sam: 
* finished xmls
* working on admin page, facilities and entrant profiles

max:
* working on facility management
* created manage facility profile fragment/button - make it so it doesnt appear if you do not have a facility/not an organizer
* still working on it (after the button)
* create event --> link to facility, if facility is deleted delete all linked events

atty:
* absent bc its 3am in london 

mack:
* still working
* cook notifs for everything that needs to be implemented
* messaging part too but we need the entrant list done before but thats a future thing

doris:
* working on entrant draw selection
* storing that select entrant in firebase
* finished ^^
* next will work on entrant list (20601)
* xmls related are on main - ask sam for details

chloe:
* continue working on UI testing and documentation
* UI tests on editing profile details (everything and images)
* need class documentation

UMl end:
* Some minor classes, like the MainActivity, GenerateQRcode, etc. were missing from the UML diagram, but it mostly represented the current state of the code - refer to feedback for p3

## November 21st Lab Meeting
max:
* facility management (partial not pushed) trying to build connection with facility list
* after work on determining admin

mack:
* notifs still 

sam:
* continue unit tests
* viewing entrant list under event
* spitting entrants to different "sections"

doris:
* entrant join  (halfway done)
* mack will check it out

chloe:
* still on ui tests
* now work on class documentations

Known facility bugs:
* cant change facility image pls edit
* manage facility (change location and all)
* change frofile

Notes:
* Feedback on Demo
* account for integer overflow
* parse int breaks on big int
* we still need to do geolocation no draw feature no admin yet -> something after half way point
* ui should update after leaving the event instead of needing to click out
* edit event image
* we didnt finish enough user stories 
* unit tests not fully complete
* documentation good
* sprint planning is brief  - need more detail on whos doing what
* havent looked at uml
* make sure to be able to build it to an sdk
* phone is preferable
* ^^ for final demo - in front of whole lab, 7 minutes per group
* missed some class comments at the top
* otherwise code and app runs well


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


