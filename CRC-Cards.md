## Profile

### ProfileController
| Responsibilities | Collaborators |
| --- | --- |
| Manage user profile updates and CRUD operations | User, FirebaseController |
| Validate user information before database update | NotificationController |
| Provide access to user profile data for UI | Entrant, Organizer |

### User
| Responsibilities | Collaborators |
| --- | --- |
| Manage user details (name, email, phone, profile picture) | FirebaseController, NotificationController |
| Store device ID for login and authentication | DeviceAuthenticator |
| Handle user role (entrant, organizer, admin) | RoleDelegator |
| Access and manage event participation (waiting list, notifications) | EventController |
| Allow user to respond to notifications | Notification |

### RoleDelegator
| Responsibilities | Collaborators |
| --- | --- |
| Assign and manage roles for users | User |
| Provide role-based access to events and features | EventController, Organizer |

### DeviceAuthenticator
| Responsibilities | Collaborators |
| --- | --- |
| Authenticate user using device ID | FirebaseController |
| Manage login for different roles (entrant, organizer, admin) | RoleDelegator |

## Events

### EventController
| Responsibilities | Collaborators |
| --- | --- |
| Perform CRUD operations for events in Firebase | FirebaseController |
| Manage waiting list and participant list operations | WaitingList, ParticipantList |
| Enable or disable geolocation for events | Organizer |
| Notify entrants about lottery results | NotificationController |
| Handle QR code generation and management | QR |

### Event
| Responsibilities | Collaborators |
| --- | --- |
| Store event details (title, date, location, cost) | Organizer, QR |
| Link event to waiting list and participant list | EntrantList, ParticipantList |
| Manage geolocation settings for entrants | Organizer |

### UserList
| Responsibilities | Collaborators |
| --- | --- |
| Maintain a list of users for an event | Event |
| Manage entrants for event participation | Entrant |

### EntrantList
| Responsibilities | Collaborators |
| --- | --- |
| Generate and manage a list of event entrants | WaitingList, ParticipantList |
| Conduct lottery draw for participant selection | EventController |
| Notify entrants about updates | NotificationController |

### WaitingList
| Responsibilities | Collaborators |
| --- | --- |
| Store users interested in an event | Entrant, EventController |
| Notify users about changes in event status | NotificationController |

### ParticipantList
| Responsibilities | Collaborators |
| --- | --- |
| Store final list of participants for an event | EntrantList, Organizer |
| Notify participants about event updates | NotificationController |

### QR
| Responsibilities | Collaborators |
| --- | --- |
| Generate and store QR codes for events | EventController, FirebaseController |
| Provide QR scanning functionality for entrants to access event details | Entrant |

## Facilities

### FacilityController
| Responsibilities | Collaborators |
| --- | --- |
| Manage facility details (name, location, amenities) | Facility, FirebaseController |
| Assign facilities to events | EventController |
| Perform CRUD operations for facilities in Firebase | FirebaseController |

### Facility
| Responsibilities | Collaborators |
| --- | --- |
| Store and provide facility details for events | Event |
| Manage services and amenities for organizers | Organizer |

## Images

### ImageController
| Responsibilities | Collaborators |
| --- | --- |
| Upload and manage event images in Firebase | FirebaseController |
| Provide image data for event UI | EventController |

## Notifications

### NotificationController
| Responsibilities | Collaborators |
| --- | --- |
| Perform CRUD operations for notifications | FirebaseController |
| Send notifications to entrants (selected, waiting, canceled) | Entrant, Organizer |
| Manage user preferences for notifications | NotificationSettings |
| Handle notification actions (accept, decline) | NotificationActionReceiver |

### Notification
| Responsibilities | Collaborators |
| --- | --- |
| Store details about notifications (type, message, related event) | Event, Entrant |
| Allow entrants to respond to notifications (e.g., accept invitations) | NotificationActionReceiver |

### NotificationSettings
| Responsibilities | Collaborators |
| --- | --- |
| Manage user preferences for notifications (opt-in, opt-out) | User |
| Store and retrieve settings from Firebase | FirebaseController |

## DB

### FirebaseController
| Responsibilities | Collaborators |
| --- | --- |
| Establish and manage connection to Firebase | User, Event, Organizer, Notification |
| Provide database operations (CRUD) for models | EntrantList, ParticipantList |
| Enable real-time updates and data synchronization | NotificationController |
