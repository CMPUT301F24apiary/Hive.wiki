ProfileController
Responsibilities:
Manage user profile updates and CRUD operations.
Validate user information before database update.
Provide access to user profile data for UI.
Collaborators:
User
FirebaseController
NotificationController
Entrant
Organizer
User
Responsibilities:
Manage user details (name, email, phone, profile picture).
Store device ID for login and authentication.
Handle user role (entrant, organizer, admin).
Access and manage event participation (waiting list, notifications).
Allow user to respond to notifications.
Collaborators:
FirebaseController
NotificationController
EventController
DeviceAuthenticator
RoleDelegator
Responsibilities:
Assign and manage roles for users.
Provide role-based access to events and features.
Collaborators:
User
EventController
Organizer
DeviceAuthenticator
Responsibilities:
Authenticate user using device ID.
Manage login for different roles (entrant, organizer, admin).
Collaborators:
FirebaseController
RoleDelegator
EventController
Responsibilities:
Perform CRUD operations for events in Firebase.
Manage waiting list and participant list operations.
Enable or disable geolocation for events.
Notify entrants about lottery results.
Handle QR code generation and management.
Collaborators:
FirebaseController
WaitingList
ParticipantList
NotificationController
QR
Event
Responsibilities:
Store event details (title, date, location, cost).
Link event to waiting list and participant list.
Manage geolocation settings for entrants.
Collaborators:
Organizer
QR
EntrantList
UserList
Responsibilities:
Maintain a list of users for an event.
Manage entrants for event participation.
Collaborators:
Event
Entrant
EntrantList
Responsibilities:
Generate and manage a list of event entrants.
Conduct lottery draw for participant selection.
Notify entrants about updates.
Collaborators:
WaitingList
ParticipantList
NotificationController
WaitingList
Responsibilities:
Store users interested in an event.
Notify users about changes in event status.
Collaborators:
Entrant
EventController
ParticipantList
Responsibilities:
Store final list of participants for an event.
Notify participants about event updates.
Collaborators:
EntrantList
Organizer
QR
Responsibilities:
Generate and store QR codes for events.
Provide QR scanning functionality for entrants to access event details.
Collaborators:
EventController
FirebaseController
FacilityController
Responsibilities:
Manage facility details (name, location, amenities).
Assign facilities to events.
Perform CRUD operations for facilities in Firebase.
Collaborators:
Facility
EventController
FirebaseController
Facility
Responsibilities:
Store and provide facility details for events.
Manage services and amenities for organizers.
Collaborators:
Event
ImageController
Responsibilities:
Upload and manage event images in Firebase.
Provide image data for event UI.
Collaborators:
FirebaseController
NotificationController
Responsibilities:
Perform CRUD operations for notifications.
Send notifications to entrants (selected, waiting, canceled).
Manage user preferences for notifications.
Handle notification actions (accept, decline).
Collaborators:
FirebaseController
NotificationSettings
NotificationActionReceiver
Notification
Responsibilities:
Store details about notifications (type, message, related event).
Allow entrants to respond to notifications (e.g., accept invitations).
Collaborators:
Event
Entrant
NotificationSettings
Responsibilities:
Manage user preferences for notifications (opt-in, opt-out).
Store and retrieve settings from Firebase.
Collaborators:
User
FirebaseController
FirebaseController
Responsibilities:
Establish and manage connection to Firebase.
Provide database operations (CRUD) for models.
Enable real-time updates and data synchronization.
Collaborators:
User
Event
Organizer
Notification
