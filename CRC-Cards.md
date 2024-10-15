
## User
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Base class for all user types | Attendee, Organizer, Admin |
| Manage personal information | Profile |
| Upload/remove profile picture | Profile |
| Receive notifications | Notification |
| View event details | Event |

## DB
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Base class for all DB classes | All other DB classes |
| Manage database connections | All other DB classes |
| Handle database transactions | All other DB classes |
| Ensure data consistency | All other DB classes |

## Attendee
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Join waiting list for events | Event, WaitingList |
| Leave waiting list | Event, WaitingList |
| Accept/decline event invitations | Event, Notification |
| Store and retrieve entrant data | AttendeeDB |
| Scan QR codes | QRCode |

## AttendeeDB
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store and retrieve entrant data | Attendee, DB |
| Manage entrant profiles | Attendee, DB |
| Handle entrant authentication | Attendee, DB |

## Organizer
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Create and manage events | Event, EventDB |
| Generate QR codes for events | QRCode |
| View entrant lists | Entrant, WaitingList |
| Manage facility profile | Profile |
| Upload/update event posters | Event |
| Set entrant limits | Event, WaitingList |
| Initiate entrant selection | WaitingList |
| Send notifications | Notification |
| Manage cancellations | Event, WaitingList, Notification |
| Store and retrieve organizer data | OrganizerDB |

## OrganizerDB
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store and retrieve organizer data | Organizer, DB |
| Manage organizer profiles | Organizer, DB |
| Handle organizer authentication | Organizer, DB |

## Administrator
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Remove events | Event, EventDB |
| Remove profiles | Profile, ProfileDB |
| Remove images | Event, ProfileDB |
| Remove QR code data | QRCode, QRCodeDB |
| Browse events, profiles, and images | Event, Profile, EventDB, ProfileDB |
| Remove facilities violating policy | Organizer, OrganizerDB |
| Store and retrieve admin data | AdminDB |

## AdminDB
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store and retrieve admin data | Administrator, DB |
| Manage admin privileges | Administrator, DB |
| Handle admin authentication | Administrator, DB |

## Event
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store event details | EventDB |
| Manage event poster | EventDB |
| Track registration dates | WaitingList |
| Track event capacity | WaitingList |
| Handle geolocation requirements | GeoLocation |

## EventDB
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store and retrieve event data | Event, DB |
| Manage event details and status | Event, DB |
| Handle event querying and filtering | DB |

## Profile
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store user information | User, ProfileDB |
| Manage profile picture | User, ProfileDB |
| Generate default profile picture | User |

## ProfileDB
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store and retrieve profile data | Profile, DB |
| Manage profile pictures | Profile, DB |
| Handle profile updates | Profile, DB |

## WaitingList
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Maintain list of interested entrants | Event, Entrant, WaitingListDB |
| Handle entrant selection | Event, Entrant, WaitingListDB |
| Manage entrant limits | Event, Organizer, WaitingListDB |

## WaitingListDB
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store and retrieve waiting list data | WaitingList, DB |
| Manage entrant selections | WaitingList, DB |
| Handle waiting list updates | WaitingList, DB |

## Notification
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Send notifications to attendees | Attendee, NotificationDB |
| Send notifications to organizers | Organizer, NotificationDB |
| Manage notification preferences | Attendee, Organizer, NotificationDB |

## NotificationDB
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store and retrieve notification data | Notification, DB |
| Manage notification preferences | Notification, DB |
| Handle notification logging | Notification, DB |

## QRCode
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Generate QR codes for events | Event, QRCodeDB |
| Store hashed QR code data | QRCodeDB |
| Link QR codes to event details | Event, QRCodeDB |

## QRCodeDB
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store and retrieve QR code data | QRCode, DB |
| Manage hashed QR code information | QRCode, DB |
| Handle QR code validation | QRCode, DB |

## GeoLocation
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Verify user location | User, GeoLocationDB |
| Manage geolocation requirements | Event, GeoLocationDB |
| Display user locations on map | Organizer, GeoLocationDB |

## GeoLocationDB
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store and retrieve geolocation data | GeoLocation, DB |
| Manage location verification logs | GeoLocation, DB |
| Handle geolocation queries | GeoLocation, DB |
