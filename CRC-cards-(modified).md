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


# Entrant
## NotificationActivity
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Gets notifications from Firestore | EventDB, NotificationAdapter |
| Update UI with fetched notifications | NotificationAdapter |
| Disabling notifications | EventDB |


## NotificationAdapter
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display a list of notifications | EventDB, NotificationActivity |
| Bind notification data to list items | NotificationActivity |
| Handle clicks and display notifications | NotificationActivity |

## UserEventPage
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Fetch registered events for the user | EventDB, UserHomePage |
| Display events in a RecyclerView | EventsAdapter |
| Show message when no events are found | |


## UserHomePage
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display bottom navigation and switch fragments | EventDB, UserHomePage |
| Load fragments based on navigation | UserEventPage, UserMyprofile, UserScanQR, NotificationActivity, UserInvitePageActivity |


## UserInviteInfo
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display event details | UserInvitePage |
| Handle accepting or declining invitations and Updating DB | EventDB |


## UserInvitePageActivity
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display events the user has been accepted into | UserInvitePageAdapter |
| Fetch events from DB based on user ID | EventDB |
| Populate events in the RecyclerView list. | UserInvitePageAdapter |
| Handle user ID retrieval | |


## UserMainPage
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display main page with buttons for registered and waitlisted events. | UserEventPage |
| Handle button clicks to load appropriate fragment. | FragmentManager |
| Switch between fragments based on user selection. | UserWaitlistPage |



## UserMyProfile
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display user's profile info (username, email, profile picture). | EventDB |
| Allow users to edit profile details. | UserMyProfileEdit |
| Fetch and display profile data from DB. | EventDB |
| Load the profile image from DB. | EventDB |


## UserMyProfileEdit
| **Responsibility**                                             | **Collaborator(s)**                 |
|---------------------------------------------------------------|------------------------------------|
| Display profile fields for editing.                           | EventDB, OnProfileUpdateListener |
| Update user's profile information in Firestore.               | EventDB |
| Notify parent fragment of profile changes.                    | OnProfileUpdateListener |


## UserScanQR
| **Responsibility**                                             | **Collaborator(s)**                 |
|---------------------------------------------------------------|------------------------------------|
| Launch QR scanner for scanning event-related codes.           | EventDetailsActivity |
| Validate QR scan result for event link.                       | EventDetailsActivity |
| Show error dialog for invalid QR codes.                       | |


## UserWaitlistPage
| **Responsibility**                                             | **Collaborator(s)**                 |
|---------------------------------------------------------------|------------------------------------|
| Display a list of events the user is waitlisted for.          | EventDB, WaitlistAdapter |
| Fetch event details from Firestore based on user waitlist.    | EventDB, WaitlistAdapter |


# Organizer: Event
## OrganizerAddEvent
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Collect and validate event details | Event, Facility |
| Upload event images | |
| Generate and save QR codes | EventDB |
| Store events in Firestore | EventDB |
| Notify when event is added | OnEventAddedListener |


## OrganizerEventActivity
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Manage event list and interaction UI | OrganizerEventAdapter, EventDB |


## OrganizerEventAdapter
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Collect and validate event details | OrganizerEventPage, OrganizerEventActivity, OrganizerEventInfo |


## OrganizerEventInfo
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Collect and validate event details | EventDB, OrganizerEventPage |


# Organizer: Facility
## OrganizerHomePage
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Handle navigation between fragments | OrganizerMyProfile, OrganizerEventActivity, OrganizerFacilityActivity |

## OrganizerInvitedUsers
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display and manage invited users | EventDB |
| Remove invited users | EventDB |



## OrganizerMyProfile
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display organizer's profile | EventDB |
| Handle profile updates | OrganizerMyProfileEdit |


## OrganizerCanceledUser
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Retrieve event and declined users | EventDB |
| Display declined users in UI |  |


## OrganizerSampleEntrant
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Sample entrants from waiting list | EventDB |
| Notify sampled and non-sampled users | EventDB |


## OrganizerSelectedUser
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Gets event ID based on event name and organizer ID | EventDB |
| Retrieve and display registered users for the event | EventDB |


## OrganizerViewWaitlist
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display users on the event's waitlist | EventDB, WaitlistAdapter |
| Allow sampling of users from the waitlist | OrganizerSampleEntrant |

## WaitlistAdapter
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Display user data in a RecyclerView | EventDB, User, Geolocation |
| Gets geolocation data and display it | |

