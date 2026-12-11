# Calls.InitiateGroupCall.All

> Allows the app to place outbound calls to multiple users and add participants to meetings in your organization, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/Calls.InitiateGroupCall.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Initiate outgoing group calls from the app
- Description: Allows the app to place outbound calls to multiple users and add participants to meetings in your organization, without a signed-in user.
- ID: 4c277553-8a09-487b-8023-29ee378d8324
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (20)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/app/calls` | beta | Application |  | Calls.JoinGroupCalls.Chat (Application) |  |
| POST | `/app/calls/{id}/addLargeGalleryView` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) |  |
| GET | `/app/calls/{id}/audioRoutingGroups` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) |  |
| POST | `/app/calls/{id}/audioRoutingGroups` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) |  |
| GET | `/app/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) |  |
| PATCH | `/app/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) |  |
| DELETE | `/app/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) |  |
| POST | `/app/calls/{id}/participants/configuremixer` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/participants/invite` | beta | Application | Application |  |  |
| POST | `/communications/calls` | v1.0, beta | Application |  | Calls.JoinGroupCalls.Chat (Application) | New-MgCommunicationCall, New-MgBetaCommunicationCall |
| POST | `/communications/calls/{id}/addLargeGalleryView` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) | Add-MgCommunicationCallLargeGalleryView, Add-MgBetaCommunicationCallLargeGalleryView |
| GET | `/communications/calls/{id}/audioRoutingGroups` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) | Get-MgCommunicationCallAudioRoutingGroup, Get-MgBetaCommunicationCallAudioRoutingGroup |
| POST | `/communications/calls/{id}/audioRoutingGroups` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) | New-MgCommunicationCallAudioRoutingGroup, New-MgBetaCommunicationCallAudioRoutingGroup |
| GET | `/communications/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) | Get-MgCommunicationCallAudioRoutingGroup, Get-MgBetaCommunicationCallAudioRoutingGroup |
| PATCH | `/communications/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) | Update-MgCommunicationCallAudioRoutingGroup, Update-MgBetaCommunicationCallAudioRoutingGroup |
| DELETE | `/communications/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) | Remove-MgCommunicationCallAudioRoutingGroup, Remove-MgBetaCommunicationCallAudioRoutingGroup |
| GET | `/communications/calls/{id}/contentSharingSessions` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) | Get-MgCommunicationCallContentSharingSession, Get-MgBetaCommunicationCallContentSharingSession |
| GET | `/communications/calls/{id}/contentSharingSessions/{id}` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) | Get-MgCommunicationCallContentSharingSession, Get-MgBetaCommunicationCallContentSharingSession |
| POST | `/communications/calls/{id}/participants/configuremixer` | v1.0, beta | Application | Application |  |  |
| POST | `/communications/calls/{id}/participants/invite` | v1.0, beta | Application | Application |  | Invoke-MgInviteCommunicationCallParticipant, Invoke-MgBetaInviteCommunicationCallParticipant |

## Data it exposes

- [addLargeGalleryViewOperation](https://learn.microsoft.com/graph/api/resources/addlargegalleryviewoperation?view=graph-rest-1.0)
- [appHostedMediaConfig](https://learn.microsoft.com/graph/api/resources/apphostedmediaconfig?view=graph-rest-1.0)
- [audioRoutingGroup](https://learn.microsoft.com/graph/api/resources/audioroutinggroup?view=graph-rest-1.0)
- [call](https://learn.microsoft.com/graph/api/resources/call?view=graph-rest-1.0)
- [commsOperation](https://learn.microsoft.com/graph/api/resources/commsoperation?view=graph-rest-1.0)
- [contentSharingSession](https://learn.microsoft.com/graph/api/resources/contentsharingsession?view=graph-rest-1.0)
- [identitySet](https://learn.microsoft.com/graph/api/resources/identityset?view=graph-rest-1.0)
- [invitationParticipantInfo](https://learn.microsoft.com/graph/api/resources/invitationparticipantinfo?view=graph-rest-1.0)
- [inviteParticipantsOperation](https://learn.microsoft.com/graph/api/resources/inviteparticipantsoperation?view=graph-rest-1.0)
