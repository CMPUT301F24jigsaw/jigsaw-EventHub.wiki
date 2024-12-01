## User
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Base class for all user types | Entrant, Organizer, Admin |
| Manage personal information | Profile |
| Upload/remove profile picture | Profile |
| Receive notifications | Notification |
| View event details | Event |

## Event
| Responsibility | Collaborator(s) |
|-----------------|-----------------|
| Store event details | EventDB |
| Manage event poster | EventDB |
| Track registration dates | WaitingList |
| Track event capacity | WaitingList |
| Handle geolocation requirements | GeoLocation |

