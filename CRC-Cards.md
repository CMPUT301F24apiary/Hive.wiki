## Profile

### ProfileController
| Responsibilities | Collaborators |
| --- | --- |
| Manage user profile updates and CRUD operations | User, FirebaseController|
| Validate user information before database update| NotificationController |
|Provide access to user profile data for UI| Entrant, Organizer


### User
| Responsibilities | Collaborators |
| --- | --- |
| Manage user details (name, email, phone, profile picture)| FirebaseController, NotificationController|
| Store device ID for login and authentication | DeviceAuthenticator |
| Handle user role (entrant, organizer, admin) | RoleDelegator |
| Access and manage event participation (waiting list, notifications) | EventController |
| Allow user to respond to notifications | Notification |


### DeviceAuthenticator
| Responsibilities | Collaborators |
| --- | --- |
|Authenticate user using device ID User |FirebaseController|
| Manage login for different roles (entrant, organizer, admin)| RoleDelegator |

## Events

### EventController
| Responsibilities | Collaborators |
| --- | --- |
| Perform CRUD operations for events in Firebase| FirebaseController |
| Manage waiting list and participant list operations | WaitingList, ParticipantList |
| Enable or disable geolocation for events | Organizer |
| Notify entrants about lottery results | NotificationController|
| Handle QR code generation and management| QR |

### Event
| Responsibilities | Collaborators |
| --- | --- |
| Store event details (title, date, location, cost) | Organizer, QR |
| Link event to waiting list and participant list | EntrantList, ParticipantList |
| Manage geolocation settings for entrants | Organizer |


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