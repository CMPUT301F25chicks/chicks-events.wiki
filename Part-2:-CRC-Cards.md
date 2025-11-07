# User (superclass)
| Responsibilities 	| Collaborators 	|
|------------------	|---------------	|
| Represent an app user and their relations (joined events, notifications, flags like opt‑in) |FirebaseService (roots: "User", "Event", "Notification")|
| Discover/filter events (e.g., by tags) and read event data | Event|
|Join/leave waiting lists; read notifications; simple profile persistence|WaitingList|
||Notification|
||Entrant|

### Entrant
| Responsibilities                                     | Collaborators |
|------------------------------------------------------|---------------|
| Join or Leave waiting lists for events               | Event         |
| View events and filter by interest and availability  | Organizer     |
| Provide personal information                         | Notification  |
| View history of events registered for                | QR Code       |
| Receive notifications                                | Lottery       |
| Accept/Reject/Cancel invitations                     | User          |
| Scan QR code to view event details                   |FirebaseService|
| Know how many entrants are on waiting list for event | Authenticator |
| Delete profile if no longer wish to use the app      | Waiting List  |

### Organizor
| Responsibilities                                                              | Collaborators |
|-------------------------------------------------------------------------------|---------------|
| Create then post new event                                                    | Entrant       |
| Generate QR code that links to event description and event poster             | Event         |
| Set a registration period                                                     | Notification  |
| View list of entrants who joined event waiting list                           | User          |
| Draw random entrants and replace if people cancel                             | Lottery       |
| See on a map where entrants joined event waiting list from                    | QR Code       |
| Enable/Disable geolocation requirement                                        |FirebaseService|
| Have choice to optionally limit number of entrants who can join waiting list. | Authenticator |
| View list of invited, cancelled, final entrants                               | Waiting List  |
| Upload/Update event poster to details page for visual information             |               |
| Export final list of enrolled entrants in CSV format.                         |               |
| Send notification to all chosen, waiting list, selected, cancelled entrants   |               |
| Cancel entrants that didnt sign up for event                                  |               |
### Admin
| Responsibilities                                                 | Collaborators |
|------------------------------------------------------------------|---------------|
| Remove Events, Profiles, Images                                  | Organizer     |
| Browse Events, Profiles, Images                                  | Entrant       |
| Remove images if necessary                                       | Event         |
| Remove organizers that violate app policy                        | User          |
| Review logs of all notifications sent to entrants by organizers. | Notification  |
|  | FirebaseService  |
|  | Authenticator|

### Event
| Responsibilities 	| Collaborators 	|
|------------------	|---------------	|
| Host a waiting list that holds entrants | Waiting List|
| Store event details (name, description, time, place, registration open/close dates, capacity, price) | Organizer (creates, updates, manages events)|  
| Maintain references to organizer, entrants, and attendees                                            | Entrant (joins/leaves waiting list)          |
| Handle event creation, update, and deletion                                                          | Lottery (selects attendees from waiting list) |   
| Display event details (including poster and QR code link)                                            | Notification (alerts entrants about results)  |   
| Track registration status (open, closed, lottery completed)                                          | Admin (can remove or browse events)           |  
| Allow export of final list in CSV format                                                             | QRCode (links to event details)                                               |   
| | FirebaseService|

### QRCode
| Responsibilities 	| Collaborators 	|
|------------------	|---------------	|
| Generate unique scannable QR code for each event               | Event (provides encoded data)                       |   
| Encode link to event details page                              | Entrant (scans QR code)                             |   
| Enable scanning to open event info or join waiting list        | Organizer (creates event, requests code generation) |   
| Validate QR codes to ensure they correspond to existing events | FirebaseService                                  |   
         
### Notification
| Responsibilities 	| Collaborators 	|
|------------------------------------------------------------|--------------------------------------------|
| Send event updates to entrants and organizers              | Organizer (initiates notifications)        |
| Notify entrants when chosen (“win”) or not chosen (“lose”) | Entrant (receives notifications)           |
| Send reminders, cancellations, or updates                  | Lottery (triggers selection notifications) |
| Allow users to opt in/out of notifications                 | Admin (reviews notification logs)          |
| Log all notifications for admin review                     |  FirebaseService                           |
| |Waiting List|

### Lottery
| Responsibilities 	| Collaborators 	|
|------------------	|---------------	|
| Randomly select entrants from waiting list based on capacity | Event (provides waiting list and capacity) |
| Handle declined invitations and redraw replacements          | Entrant (participates in draw)             |
| Ensure fairness and randomness in selection                  | Organizer (initiates draw)                 |
| Manage lottery criteria and sampling process                 | Notification (notifies chosen entrants)    |
| Provide statistics about entrants and draws                  | FirebaseService                            |
| | Waiting List|

### Waiting List
| Responsibilities 	| Collaborators 	|
|------------------	|---------------	|
| Allow entrants to join or leave the waiting list | Entrant |
| Track and return total number of entrants | Event |
| Enforce the capacity limit if it reaches the maximum | Lottery |
| Provide the list to the lottery drawing | Organizer |
| Handle replacement availability if someone declines | Notification |
| | FirebaseService|

### Authenticator
| Responsibilities 	| Collaborators 	|
|------------------	|---------------	|
| Handle user login and logout | Entrant |
| Generate or retrieve device-based IDs | Admin |
| Verify credentials for organizers and admins | Organizers |
| Manage role-based access (entrant/organizer/admin) | FirebaseService |
| Communicate with Firebase Auth to create or validate tokens | |
| Maintain current session state (who is logged in) | |

### FirebaseService
| Responsibilities 	| Collaborators 	|
|------------------	|---------------	|
| Interface with Firebase Realtime Database/Firestore/Storage | Authenticator |
| CRUD operations for events, profiles, and images. | Event |
| Manage waiting lists, selections, and acceptance statuses | Organizer |
| Send and log notifications | Entrant |
|  |Admin |
|  |Waiting List|

### Fragment
| Responsibilities 	| Collaborators 	|
|------------------	|---------------	|
| Display login/signup, profiles, events, images | User |
| Receive input from users | Event |
|  | Organizer |
|  | Entrant |
|  |Admin |
|  |Waiting List|
| | QRCode |
| | Notification |
| | WaitingList |

# Databases

### WaitingListDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Add WaitingList            | WaitingList   |
| Delete WaitingList         | FirebaseService              |
| Update WaitingList Details |               |
| Fetch WaitingList Details  |               |

### UserDB
| Responsibilities    | Collaborators |
|---------------------|---------------|
| Add User            | User          |
| Delete User         |  FirebaseService             |
| Update User Details |               |
| Fetch User Details (isAdmin or List of Events they are an organizor of)  |               |

### EntrantDB
| Responsibilities    | Collaborators |
|---------------------|---------------|
| Add Entrant            | Entrant |
| Delete Entrant         | FirebaseService              |
| Update Entrant Details |               |
| Fetch Entrant Details  |               |

### OrganizorDB
| Responsibilities    | Collaborators |
|---------------------|---------------|
| Add Organizor | Organizor |
| Delete Organizor         | FirebaseService              |
| Update Organizor Details |               |
| Fetch Organizor Details  |               |

### AdminDB
| Responsibilities    | Collaborators |
|---------------------|---------------|
| Add Admin | Admin |
| Delete Admin |   FirebaseService            |
| Update Admin Details |               |
| Fetch Admin Details  |               |

### EventDB
| Responsibilities    | Collaborators |
|---------------------|---------------|
| Add Event | Event |
| Delete Event |  FirebaseService             |
| Update Event Details |               |
| Fetch Event Details  |               |


