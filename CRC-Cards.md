## Profile

### ProfileController
| Responsibilities | Collaborators |
| --- | --- |
| DB operations - CRUD | ProfileDB |
| Create/alter User object with current user's info | User |


### User
| Responsibilities | Collaborators |
| --- | --- |
| Name | Event |
| Username | RoleDelegator |
| Device ID | DeviceAuthenticator |
| Profile Picture |  |
| Email |  |
| Phone Number |  |
| Role | |
| Access event information based on roles ||
| Get user's lottery entries ||
| Assign different interface depending on role ||

### RoleDelegator
| Responsibilities | Collaborators |
| --- | --- |
| Delegate roles to users | User |

### DeviceAuthenticator
| Responsibilities | Collaborators |
| --- | --- |
| ID user based on device ID| User |
| Work with Firebase for roles and log in| ProfileController |

## Events

### EventController
| Responsibilities | Collaborators |
| --- | --- |
| DB operations - CRUD | EventDB |
| Create/alter Event object with current user's info | Event |
| Enable / Disable geolocation | Event, Facility |
| Display chosen entrants | Entrant|
| Display cancelled entrants | Entrant |
| Display final list of registered entrants | Entrant |
| Remove entrants who did not sign up for event | Entrant, Notification |

### Event
| Responsibilities | Collaborators |
| --- | --- |
| Title | QR |
| Date | Facility |
| Location | UserList |
| Cost ||
| Holds reference to QR code ||

### UserList (Abstract?)
| Responsibilities | Collaborators |
| --- | --- |
| List of Users | User |
| Related Event | Event |

### EntrantList (extends UserList)
| Responsibilities | Collaborators |
| --- | --- |
| List of Users | User |
| Related Event | Event |
| Number of allowed entrants (optional)  | ParticipantList |
| Generates list of invites participants (the lottery) | WaitingList |
| Places remaining users in waiting List if user wants ||

### WaitingList (extends UserList)
| Responsibilities | Collaborators |
| --- | --- |
| List of Users | User |
| Related Event | Event |

### ParticipantList (extends UserList)
| Responsibilities | Collaborators |
| --- | --- |
| List of Users | User |
| Related Event | Event |
| Number of allowed participants ||

### QR
| Responsibilities | Collaborators |
| --- | --- |
| Generate QR Code | Event |
| Interact with Firebase to store QR data | EventController |
| Allow entrants to sign up via QR code | Entrant |

## Facilities

### FacilityController
| Responsibilities | Collaborators |
| --- | --- |
| DB operations - CRUD | FacilityDB |
| Create/alter Facility object with current user's info | Facility |
| Create and Manage facility | Facility, Event |

### Facility
| Responsibilities | Collaborators |
| --- | --- |
| Facility Name | Event |
| Facility Location | |
| Contact Info | |
| Services/Amenities Offered ||

## Images

### Image Controller
| Responsibilities | Collaborators |
| --- | --- |
| Communicate with DB to perform operations ||

## Notifications

### NotificationController
| Responsibilities | Collaborators |
| --- | --- |
| DB operations - RU | NotificationSettingsActivity |
| Communicate with controller to send/receive info ||
| Manage notifications when entrants are selected or rejected |
| Handle notification opt-out preferences |

### Notification
| Responsibilities | Collaborators |
| --- | --- |
| Notification type ||
| Heading/Title ||
| Message ||
| Provide ability to respond to notification ||

### NotificationSettings
| Responsibilities | Collaborators |
| --- | --- |
| Provide notification settings | User |
| Store these settings per user ||

## DB

### FirebaseController
| Responsibilities | Collaborators |
| --- | --- |
| Establish connection to firebase and provide it to all models  | |
