## CRC Cards for Event Registration App

### Entrant
| **Responsibilities**                                                                                  | **Collaborators**               |
|-------------------------------------------------------------------------------------------------------|---------------------------------|
| - Join or leave a waiting list                                                                         | Event                          |
| - Provide and update personal information (name, email, profile picture, etc.)                         |UserProfile, Authentication                                    |                                 
| - Upload or remove profile picture                                                                     | UserProfile                     |                      
| - Receive notifications about lottery results, event updates, and invitations                          | Notification                    |
| - Accept or decline an event invitations                                                               | Event                           |
| - Have a facility if entrant is an organiser                                                           | Event                           |
| - View upcoming and past events                                                                        | Event                           |
| - View event details (date, location, participants)                                                    | Event                           |
| - Opt in or out of receiving notifications                                                             | Notification, Settings          |
| - Log in or log out of the app                                                                         | Authentication                  |                                                    
  




### Event
| **Responsibilities**                                                                                  | **Collaborators**               |
|-------------------------------------------------------------------------------------------------------|---------------------------------|
| - Create and manage event details(name, date, location, etc)                                          | Facility                        |
| - Add entrants to the waiting list                                                                    | Entrant                         |
| - Randomly select entrants for event participation(lottery system)                                    | Entrant                         |
| - Handle cancellations and replacements                                                               | Entrant, Notification           |
| - Generate QR code for event registration and check in                                                | QRCode                          |
| - Track event statistics (capacity, attendees, cancellations, etc.)                                   | QRCode, Facility                |
| - Manage post-event follow-up (feedback, notifications)                                               | Notification.                   |
| - Display event information to entrants (details, updates)                                            | Entrant                         |
                              



### EventList
| **Responsibilities**                                                                                      | **Collaborators**               |
|-----------------------------------------------------------------------------------------------------------|---------------------------------|
| - Add a new event to the event list                                                                              | Event                           |
| - Remove an event from the event list                                                                            |    Event                     |
| - Retrieve an event details by event ID                                                                           |     Event                    |
| - Get a list of all upcoming and past events                                                               |   Event                     |
| - Filter events by criteria (e.g., location, date, capacity)                                               |   Event                     |
| - Display events to users in a list or calendar view.                                                      |   Event, Entrant            |
| - Track available capacity and status (full, open)                                                         |   Event             |
| - Handle pagination and sorting of event lists                                                             |   Event           |



### QRCode
| **Responsibilities**                                                                                  | **Collaborators**               |
|-------------------------------------------------------------------------------------------------------|---------------------------------|
| - Generate a unique code for each event                                                                | Event                           |
| - Provide event details when a QR code is scanned                                                      | Event                          |
| - Validate QR code during event check-in                                                               |Entrant, Event                     |


### Notification
| **Responsibilities**                                                                               | **Collaborators**               |
|----------------------------------------------------------------------------------------------------|---------------------------------|
| - Send notifications to entrants about lottery results, updates, and event details                 |Event                             |
| - Allow entrants to opt out of receiving notifications                                              | Setting                         |
| - Notify organizers about cancellations and replacements                                            |Organizer                         |
| - Manage notification preferences (email, push notifications, SMS)                                  | Setting, Entrant                 |
| - Notify entrants about changes to event status (acceptance, cancellation)                          | Entrant                  |




### Geolocation
| **Responsibilities**                                                                               | **Collaborators**               |
|----------------------------------------------------------------------------------------------------|---------------------------------|
| - Collect and verify the location of users when they join the waiting list                          | Entrant                        |
| - Display a map view of where entrants joined from                                                  |                                |

### Facility
| **Responsibilities**                                                                               | **Collaborators**               |
|----------------------------------------------------------------------------------------------------|---------------------------------|
| - contains facility information with getters and setters                                         | organizer                          | 
| - Contains facility name                                                                           | administrator                  |
| - linked to events                                                                                | Event                          |

### Authentication
| **Responsibilities**                                                                               | **Collaborators**               |
|----------------------------------------------------------------------------------------------------|---------------------------------|
| - Validate entrant credentials (login)                                                             | Entrant, Database               |
| - Handle account creation (sign-up)                                                                | Entrant, Database               |