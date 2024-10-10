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
| Device ID |  |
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

### Entrant
| Responsibilities | Collaborators |
| --- | --- |
|

### QR
| Responsibilities | Collaborators |
| --- | --- |
| Generate QR Code | Event |
| Interact with Firebase to store QR data |  |


### Facility
| Responsibilities | Collaborators |
| --- | --- |
| Facility Name | |
| Facility Location | |
| Contact Info | |
| Services/Amenities Offered ||

