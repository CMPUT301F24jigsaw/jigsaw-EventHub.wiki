## User
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Base class for all user types | Entrant, Organizer, Admin |
| Manage personal information | Profile |
| Upload/remove profile picture | Profile |
| Receive notifications | Notification |
| View event details | Event |

# Admin
## AdminHomePage
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Manage bottom navigation bar | ProfilesFragment, EventActivity, FacilitiesFragment |
| Load fragments dynamically | FragmentManager |
| Set default profile fragment | ProfilesFragment |

## Events
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store event details | EventDB |
| Manage event poster | EventDB |
| Track event capacity | WaitingList |
| Represent the data structure of an event | EventActivity |
| Provide getter methods for event attributes  | EventAdapter |


## EventAvtivity
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display event list in RecyclerView | EventAdapter |
| Fetch events from DB  | EventDB |
| Removal of events | Event |
| Handle live updates for events | EventDB |


## FacilitiesFragment
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display a list of facilities | EventDB |
| Allow facility removal | EventDB, FacilityArrayAdapter |
| Fetch facilities from Firestore | EventDB |
| Update UI with live data | FacilityArrayAdapter, EventDB |



## ProfilesFragment
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display list of user profiles | EventDB |
| Filter profiles based on username | |
| Handle profile selection | DeleteProfile, ProfileArrayAdapter |
| Navigate to DeleteProfile fragment | |


