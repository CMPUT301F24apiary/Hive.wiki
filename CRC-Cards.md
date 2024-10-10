## Profile

### ProfileActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display user's information | User |
| Give the user ability to switch to edit mode | EditProfileActivity |

### EditProfileActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display user's current information | User |
| Give the user ability to edit information | ProfileController |
| Give the user ability to save the new info ||

### ProfileController
| Responsibilities | Collaborators |
| --- | --- |
| DB operations - CRUD | ProfileDB |
| Create/alter User object with current user's info | User |
|| EditProfileActivity |

### ProfileDB
| Responsibilities | Collaborators |
| --- | --- |
| Connect to firebase DB, profiles collection | ProfileController |
| Utilize ProfileController to pass info back and forth ||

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

### EventActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display event details | Event |
| If the user has organizer role and is event creator, allow them to switch to edit mode | EventController |
|  | EditEventActivity |

### EditEventActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allow user to edit info | Event |
| Validate new info | EventController |
| Offer user ability to save new info ||

### EventController
| Responsibilities | Collaborators |
| --- | --- |
| DB operations - CRUD | EventDB |
| Create/alter Event object with current user's info | Event |
|| EditEventActivity |

### EventDB
| Responsibilities | Collaborators |
| --- | --- |
| Connect to firebase DB, events collection | EventController |
| Communicate with EventController to send and manipulate data ||

### Event
| Responsibilities | Collaborators |
| --- | --- |
| Title | User |
| Date | Facility |
| Location | QR |
| Cost ||
| Number of allowed participants ||
| Number of allowed entrants ||
| List of entrants ||
| List of participants ||
| Generates list of invited entrants ||
| Holds reference to QR code ||

### QR
| Responsibilities | Collaborators |
| --- | --- |
| Generate QR Code | Event |
| Interact with Firebase to store QR data | EventController |

## Facilities

### FacilityActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display facility details | Facility |
| If the user has organizer role and is facility owner/manager, allow them to switch to edit mode | FacilityController |
|  | EditFacilityActivity |

### EditFacilityActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allow user to edit info | Facility |
| Validate new info | FacilityController |
| Offer user ability to save new info ||

### FacilityController
| Responsibilities | Collaborators |
| --- | --- |
| DB operations - CRUD | FacilityDB |
| Create/alter Facility object with current user's info | Facility |
|| EditFacilityActivity |

### FacilityDB
| Responsibilities | Collaborators |
| --- | --- |
| Connect to firebase DB, facilities collection | FacilityController |
| Communicate with FacilityController to send and manipulate data ||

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

### ImageDB
| Responsibilities | Collaborators |
| --- | --- |

### Image
| Responsibilities | Collaborators |
| --- | --- |
| Stores images |  |
| Provides ability to add and delete images ||
| Provides different sized images? (e.g. full-size, thumbnail) ||

### ProfilePicture
| Responsibilities | Collaborators |
| --- | --- |
| Holds profile picture for user | Image |
| Auto-generates a profile picture if user does not provide one | User |

### EventPoster
| Responsibilities | Collaborators |
| --- | --- |
| Holds event poster images for events | Image |
|  | Event |

## Notifications

### NotifcationSettingsActivity
| Responsibilities | Collaborators |
| --- | --- |
| Show user their current notification settings ||
| Allow user to adjust the settings ||

### NotificationController
| Responsibilities | Collaborators |
| --- | --- |
| DB operations - RU | NotificationSettingsActivity |
| Communicate with controller to send/receive info ||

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

## Admin

### AdminProfileViewActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display all profiles in list to user ||

### AdminImageViewAcitivty
| Responsibilities | Collaborators |
| --- | --- |
| Display all images in list to user ||

### AdminEventViewActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display all events in list to user ||

### AdminFacilityViewActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display all facilities in list to user ||

### AdminController
| Responsibilities | Collaborators |
| --- | --- |
| Communicate with all relevant DBs to perform CRUD operations| ProfileDB |
|| EventDB |
|| ImageDB |
|| FacilityDB |
