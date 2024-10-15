## CRC Cards for Event Registration App

### Entrant
| **Responsibilities**                                                                                  | **Collaborators**               |
|-------------------------------------------------------------------------------------------------------|---------------------------------|
| - Join or leave a waiting list                                                                         | Event                          |
| - Provide and update personal information (name, email, profile picture, etc.)                         |UserProfile,                                     |                                 
| - Upload or remove profile picture                                                                     | Authentication           |                      
| - Receive notifications about lottery results, event updates, and invitations                          | Notification                    |
| - Accept or decline an event invitations                                                               |  Geolocation                          |
| - Have a facility if entrant is an organiser                                                           |  Settings                          |
| - View upcoming and past events                                                                        |   QRCode                         |
| - View event details (date, location, participants)                                                    | Eventlist                      |
| - Opt in or out of receiving notifications                                                             |           |
| - Log in or log out of the app                                                                         |                   |                                                    
| - View event details within the app by scanning QR code                              |     |
| - Receive another chance to participate if a selected entrant cancels                |  |
| - Be warned before joining a waiting list requiring geolocation                      |  |
| - Register for an event by scanning a QR code                                                         ||
| - Can create a facility. This is how they become an organizer.                                                        ||





### Event
| **Responsibilities**                                                                                  | **Collaborators**               |
|-------------------------------------------------------------------------------------------------------|---------------------------------|
| - Create and manage event details(name, date, location, etc)                                          | Facility                        |
| - Manage the waiting list(add/remove entrants)                                                        | Entrant                         |
| - Randomly select entrants for event participation(lottery system)                                    | QRCode                         |
| - Handle cancellations and replacements                                                               | Notification           |
| - Allow organizers to publish event details and QR codes                                                | Organizer                          |
| - Track event statistics (capacity, attendees, cancellations, etc.)                                   | Geolocation               |
| - Manage post-event follow-up (feedback, notifications)                                               |                    |
| - Display event information to entrants (details, updates)                                            ||
| - Generate a unique QR code for each event                                                         |                          |
| - Optionally create and hold geolocation location a                                                    |                          |          
| - Track available capacity and status (full, open)                                                    |                          |
                              



### EventList
| **Responsibilities**                                                                                      | **Collaborators**               |
|-----------------------------------------------------------------------------------------------------------|---------------------------------|
| - Add a new event to the event list                                                                              | Event                           |
| - Remove an event from the event list                                                                            |                      |
| - Retrieve an event details by event ID                                                                           |                     |
| - Get a list of all upcoming and past events                                                               |                        |
| - Filter events by criteria (e.g., location, date, capacity)                                               |                        |
| - Display events to users in a list or calendar view.                                                      |                |
| - Handle pagination and sorting of event lists                                                             |              |



### QRCode
| **Responsibilities**                                                                                  | **Collaborators**               |
|-------------------------------------------------------------------------------------------------------|---------------------------------|
|  - Store and manage hash data of generated QR codes                                                    | Event                           |
| - Provide event details when a QR code is scanned                                                      | Administrator                      |
|                                                                                                    |Entrant                     | 
|                                                                                                      |                       |


### Notification
| **Responsibilities**                                                                               | **Collaborators**               |
|----------------------------------------------------------------------------------------------------|---------------------------------|
| - Send notifications to entrants about lottery results and messages from the organizer                 |Event                             |
| - Allow entrants to opt out of receiving notifications                                              | Setting                         |
| - Notify organizers about cancellations and replacements                                            |Organizer                         |
| - Manage notification preferences (email, push notifications, SMS)                                  | Setting                 |
| - Notify entrants about changes to event status (acceptance, cancellation)                          | Entrant                  |




### Geolocation
| **Responsibilities**                                                                               | **Collaborators**               |
|----------------------------------------------------------------------------------------------------|---------------------------------|
| - Collect and verify the location of users when they join the waiting list                          | Entrant                        |
| - Display a map view of where entrants joined from                                                  | EventManager                         | 
| - Track and store geolocation data for event analytics                                              | Database                         |
| - Warn entrants about events requiring geolocation                                   |            |
| - Provide geolocation-based event recommendations                                    |       |

       

### Facility
| **Responsibilities**                                                                               | **Collaborators**               |
|----------------------------------------------------------------------------------------------------|---------------------------------|
| - contains facility information with getters and setters                                         | organizer                          | 
| - Contains facility name                                                                           | administrator                  |
| - linked to events                                                                                | EventList                          |
| - Provide facilities for event                                                                    |                           |
| - Handle booking and availability of facilities                                                      |                    |
| - Delete associated events when deleted                                                     |                    |


### Authentication
| **Responsibilities**                                                                               | **Collaborators**               |
|----------------------------------------------------------------------------------------------------|---------------------------------|
| - Validate entrant credentials (login)                                                             | Entrant,                |
| - Handle account creation (sign-up)                                                                | Database               |
| - Manage entrant sessions (session tokens, logout)                                      | Session    |

### UserProfile

| **Responsibilities**                                                                 | **Collaborators**  |
|--------------------------------------------------------------------------------------|-------------------|
| - Manage entrant profile details (name, email, profile picture, etc.)                   | Entrant    |
| - Upload or remove profile picture                                                   | Database        |
| - Handle updates to personal information (e.g., email, phone number)                 |           |


### Settings

| **Responsibilities**                                                                 | **Collaborators**  |
|--------------------------------------------------------------------------------------|-------------------|
| - Manage app settings (e.g., notification preferences, themes)                       | Entrant |
| - Store and retrieve settings from local storage or database                         | Database          |
| - Manage opt-in/opt-out settings for notifications                                   | Notification             |



### Session

| **Responsibilities**                                                                 | **Collaborators**  |
|--------------------------------------------------------------------------------------|-------------------|
| - Manage entrant session tokens                                                         | Authentication       |
| - Ensure session expiration and automatic logout                                     | Entrant         |
| - Validate session state (active, expired)                                           |                |


### Administrator

| **Responsibilities**                                                                 | **Collaborators**  |
|--------------------------------------------------------------------------------------|-------------------|
| - Assist with managing multiple eventswithin a facility                               | Event      |
| - Manage facility booking and logistics                                              | Facility   |
| - Track event-related budgets and expenses                                           | UserProfile    |
| - Ensure compliance with event guidelines                                            | QRCode        |
| - Remove events that violate policies                                                |                |
| - Remove profiles that violate policies                                              |                 |
| - Remove hashed QR code data                                                         |                 |
| - Browse all events, profiles, and images                                                |                 |
| - Remove facilities that violate app policy                                          |             |
| - Be able to remove events, facilities, profiles, and images                          |                |

### Organizer

| **Responsibilities**                                                                 | **Collaborators**  |
|--------------------------------------------------------------------------------------|-------------------|
| - Create and manage events under facilities                                          | Event      |
| - Generate unique promotional QR codes for each event                                | QRCode     |
| - Set event capacity and waiting list limits                                         | Geolocation      |
| - View waiting list details and entrant locations                                    | Entrant  |
| - Optionally enable or disable geolocation verification                              | Notification |
| - Draw replacements for cancelled entrants                                           | facility           |
| - Send notifications to selected and cancelled entrants                              | Eventlist            |
| - View lists of all selected and cancelled entrants                                  |                 |
| - Manage their facility                                                               |                 |
| - View list of events created for facility                                           |                 |
| - Delete facility when deleted                                                       |                 |


### Messagefragment

| **Responsibilities**                                                                 | **Collaborators**  |
|--------------------------------------------------------------------------------------|-------------------|
| - Window showing ui for organizer to send notifications to entrants in event   | Event      |
| - Get entrants in event                                                           | Entrant     |
| - Filter through entrants by invited, enrolled, cancelled, and waitlisted      | Organizer      |