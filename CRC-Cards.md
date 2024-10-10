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
| Work with Firebase for roles and log in||

### QR
| Responsibilities | Collaborators |
| --- | --- |
| Generate QR Code | Event |
| Interact with Firebase to store QR data |  |

### Facility
| Responsibilities | Collaborators |
| --- | --- |
| Facility Name | Event |
| Facility Location | |
| Contact Info | |
| Services/Amenities Offered ||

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
|  ||

### EventPoster
| Responsibilities | Collaborators |
| --- | --- |
| Holds event poster images for events | Image |
|  | Event |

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
