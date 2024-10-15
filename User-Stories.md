## User stories 

# Users

| Type          | Description                                                         |
|---------------|---------------------------------------------------------------------|
| User Story ID | US 01.01.01                                                         |
| Description   | As an entrant, I want to join the waiting list for a specific event |

| Type          | Description                                                          |
|---------------|----------------------------------------------------------------------|
| User Story ID | US 01.01.02                                                          |
| Description   | As an entrant, I want to leave the waiting list for a specific event |

| Type          | Description                                                                                                       |
|---------------|-------------------------------------------------------------------------------------------------------------------|
| User Story ID | US 01.02.01                                                                                                       |
| Description   | As an entrant, I want to provide my personal information such as name, email and optional phone number in the app |

| Type          | Description                                                                                          |
|---------------|------------------------------------------------------------------------------------------------------|
| User Story ID | US 01.02.02                                                                                          |
| Description   | As an entrant I want to update information such as name, email and contact information on my profile |

| Type          | Description                                                                         |
|---------------|-------------------------------------------------------------------------------------|
| User Story ID | US 01.03.01                                                                         |
| Description   | As an entrant I want to upload a profile picture for a more personalized experience |

| Type          | Description                                            |
|---------------|--------------------------------------------------------|
| User Story ID | US 01.03.02                                            |
| Description   | As an entrant I want remove profile picture if need be |

| Type          | Description                                                                                                                               |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| User Story ID | US 01.03.03                                                                                                                               |
| Description   | As an entrant I want my profile picture to be deterministically generated from my profile name if I haven't uploaded a profile image yet. |

| Type          | Description                                                                                               |
|---------------|-----------------------------------------------------------------------------------------------------------|
| User Story ID | US 01.04.01                                                                                               |
| Description   | As an entrant I want to receive notification when chosen from the waiting list (when I "win" the lottery) |

| Type          | Description                                                                                       |
|---------------|---------------------------------------------------------------------------------------------------|
| User Story ID | US 01.04.02                                                                                       |
| Description   | As an entrant I want to receive notification of not chosen on the app (when I "lose" the lottery) |

| Type          | Description                                                                          |
|---------------|--------------------------------------------------------------------------------------|
| User Story ID | US 01.04.03                                                                          |
| Description   | As an entrant I want to opt out of receiving notifications from organizers and admin |

| Type          | Description                                                                                                                 |
|---------------|-----------------------------------------------------------------------------------------------------------------------------|
| User Story ID | US 01.05.01                                                                                                                 |
| Description   | As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up |

| Type          | Description                                                                                                         |
|---------------|---------------------------------------------------------------------------------------------------------------------|
| User Story ID | US 01.05.02                                                                                                         |
| Description   | As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event |

| Type          | Description                                                                                     |
|---------------|-------------------------------------------------------------------------------------------------|
| User Story ID | US 01.05.03                                                                                     |
| Description   | As an entrant I want to be able to decline an invitation when chosen to participate in an event |

| Type          | Description                                                                                   |
|---------------|-----------------------------------------------------------------------------------------------|
| User Story ID | US 01.06.01                                                                                   |
| Description   | As an entrant I want to view event details within the app by scanning the promotional QR code |

| Type          | Description                                                                        |
|---------------|------------------------------------------------------------------------------------|
| User Story ID | US 01.06.02                                                                        |
| Description   | As an entrant I want to be able to be sign up for an event by scanning the QR code |

| Type          | Description                                                                                              |
|---------------|----------------------------------------------------------------------------------------------------------|
| User Story ID | US 01.07.01                                                                                              |
| Description   | As an entrant, I want to be identified by my device, so that I don't have to use a username and password |

| Type          | Description                                                                                 |
|---------------|---------------------------------------------------------------------------------------------|
| User Story ID | US 01.08.01                                                                                 |
| Description   | As an entrant, I want to be warned before joining a waiting list that requires geolocation. |


# Organizer

| Type          | Description                                                                                                                                            |
|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| User Story ID | US 02.01.01                                                                                                                                            |
| Description   | As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app |

| Type          | Description                                                                       |
|---------------|-----------------------------------------------------------------------------------|
| User Story ID | US 02.01.02                                                                       |
| Description   | As an organizer I want to store hash data of the generated QR code in my database |

| Type          | Description                                                       |
|---------------|-------------------------------------------------------------------|
| User Story ID | US 02.01.03                                                       |
| Description   | As an organizer, I want to create and manage my facility profile. |

| Type          | Description                                                                          |
|---------------|--------------------------------------------------------------------------------------|
| User Story ID | US 02.02.01                                                                          |
| Description   | As an organizer I want to view the list of entrants who joined my event waiting list |


| Type          | Description                                                                              |
|---------------|------------------------------------------------------------------------------------------|
| User Story ID | US 02.02.02                                                                              |
| Description   | As an organizer I want to see on a map where entrants joined my event waiting list from. |

| Type          | Description                                                                           |
|---------------|---------------------------------------------------------------------------------------|
| User Story ID | US 02.02.03                                                                           |
| Description   | As an organizer I want to enable or disable the geolocation requirement for my event. |

| Type          | Description                                                                                    |
|---------------|------------------------------------------------------------------------------------------------|
| User Story ID | US 02.03.01                                                                                    |
| Description   | As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list |

| Type          | Description                                                                                |
|---------------|--------------------------------------------------------------------------------------------|
| User Story ID | US 02.04.01                                                                                |
| Description   | As an organizer I want to upload an event poster to provide visual information to entrants |

| Type          | Description                                                                                |
|---------------|--------------------------------------------------------------------------------------------|
| User Story ID | US 02.04.02                                                                                |
| Description   | As an organizer I want to update an event poster to provide visual information to entrants |

| Type          | Description                                                                            |
|---------------|----------------------------------------------------------------------------------------|
| User Story ID | US 02.05.01                                                                            |
| Description   | As an organizer I want to send a notification to chosen entrants to sign up for events |

| Type          | Description                                                                                                  |
|---------------|--------------------------------------------------------------------------------------------------------------|
| User Story ID | US 02.05.02                                                                                                  |
| Description   | As an organizer I want to set the system to sample a specified number of attendees to register for the event |

| Type          | Description                                                                                                                                                      |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| User Story ID | US 02.05.03                                                                                                                                                      |
| Description   | As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation |

| Type          | Description                                                                           |
|---------------|---------------------------------------------------------------------------------------|
| User Story ID | US 02.06.01                                                                           |
| Description   | As an organizer I want to view a list of all chosen entrants who are invited to apply |

| Type          | Description                                                        |
|---------------|--------------------------------------------------------------------|
| User Story ID | US 02.06.02                                                        |
| Description   | As an organizer I want to see a list of all the cancelled entrants |

| Type          | Description                                                                       |
|---------------|-----------------------------------------------------------------------------------|
| User Story ID | US 02.06.03                                                                       |
| Description   | As an organizer I want to see a final list of entrants who enrolled for the event |

| Type          | Description                                                                  |
|---------------|------------------------------------------------------------------------------|
| User Story ID | US 02.06.04                                                                  |
| Description   | As an organizer I want to cancel entrants that did not sign up for the event |

| Type          | Description                                                                      |
|---------------|----------------------------------------------------------------------------------|
| User Story ID | US 02.07.01                                                                      |
| Description   | As an organizer I want to send notifications to all entrants on the waiting list |

| Type          | Description                                                           |
|---------------|-----------------------------------------------------------------------|
| User Story ID | US 02.07.02                                                           |
| Description   | As an organizer I want to send notifications to all selected entrants |

| Type          | Description                                                             |
|---------------|-------------------------------------------------------------------------|
| User Story ID | US 02.07.03                                                             |
| Description   | As an organizer I want to send a notification to all cancelled entrants |

# Admin 

| Type          | Description                                              |
|---------------|----------------------------------------------------------|
| User Story ID | US 03.01.01                                              |
| Description   | As an administrator, I want to be able to remove events. |

| Type          | Description                                                |
|---------------|------------------------------------------------------------|
| User Story ID | US 03.02.01                                                |
| Description   | As an administrator, I want to be able to remove profiles. |

| Type          | Description                                              |
|---------------|----------------------------------------------------------|
| User Story ID | US 03.03.01                                              |
| Description   | As an administrator, I want to be able to remove images. |

| Type          | Description                                                          |
|---------------|----------------------------------------------------------------------|
| User Story ID | US 03.03.02                                                          |
| Description   | As an administrator, I want to be able to remove hashed QR code data |

| Type          | Description                                              |
|---------------|----------------------------------------------------------|
| User Story ID | US 03.04.01                                              |
| Description   | As an administrator, I want to be able to browse events. |

| Type          | Description                                                |
|---------------|------------------------------------------------------------|
| User Story ID | US 03.05.01                                                |
| Description   | As an administrator, I want to be able to browse profiles. |

| Type          | Description                                              |
|---------------|----------------------------------------------------------|
| User Story ID | US 03.06.01                                              |
| Description   | As an administrator, I want to be able to browse images. |

| Type          | Description                                                             |
|---------------|-------------------------------------------------------------------------|
| User Story ID | US 03.07.01                                                             |
| Description   | As an administrator I want to remove facilities that violate app policy |



