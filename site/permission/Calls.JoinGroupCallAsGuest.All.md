# Calls.JoinGroupCallAsGuest.All

> Allows the app to anonymously join group calls and scheduled meetings in your organization, without a signed-in user.  The app will be joined as a guest to meetings in your organization.

Source: https://graphpermissions.merill.net/permission/Calls.JoinGroupCallAsGuest.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Join group calls and meetings as a guest
- Description: Allows the app to anonymously join group calls and scheduled meetings in your organization, without a signed-in user.  The app will be joined as a guest to meetings in your organization.
- ID: fd7ccf6b-3d28-418b-9701-cd10f5cd2fd4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/app/calls` | beta | Application |  | Calls.JoinGroupCalls.Chat (Application) |  |
| POST | `/app/calls/{id}/addLargeGalleryView` | v1.0, beta | Application | Application |  |  |
| POST | `/app/calls/{id}/answer` | beta | Application |  | Calls.JoinGroupCall.All (Application) |  |
| GET | `/app/calls/{id}/participants/{id}` | beta | Application |  | Calls.JoinGroupCall.All (Application) |  |
| POST | `/app/calls/{id}/participants/{id}/mute` | beta | Application |  | Calls.JoinGroupCall.All (Application) |  |
| POST | `/app/calls/{id}/participants/muteAll` | beta | Application |  | Calls.JoinGroupCall.All (Application) |  |
| POST | `/communications/calls` | v1.0, beta | Application |  | Calls.JoinGroupCalls.Chat (Application) | New-MgCommunicationCall, New-MgBetaCommunicationCall |
| POST | `/communications/calls/{id}/addLargeGalleryView` | v1.0, beta | Application | Application |  | Add-MgCommunicationCallLargeGalleryView, Add-MgBetaCommunicationCallLargeGalleryView |
| POST | `/communications/calls/{id}/answer` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) | Invoke-MgAnswerCommunicationCall, Invoke-MgBetaAnswerCommunicationCall |
| GET | `/communications/calls/{id}/contentSharingSessions` | v1.0, beta | Application | Application |  | Get-MgCommunicationCallContentSharingSession, Get-MgBetaCommunicationCallContentSharingSession |
| GET | `/communications/calls/{id}/contentSharingSessions/{id}` | v1.0, beta | Application | Application |  | Get-MgCommunicationCallContentSharingSession, Get-MgBetaCommunicationCallContentSharingSession |
| GET | `/communications/calls/{id}/participants/{id}` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) | Get-MgCommunicationCallParticipant, Get-MgBetaCommunicationCallParticipant |
| POST | `/communications/calls/{id}/participants/{id}/mute` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) | Invoke-MgMuteCommunicationCallParticipant, Invoke-MgBetaMuteCommunicationCallParticipant |
| POST | `/communications/calls/{id}/participants/{id}/startHoldMusic` | v1.0, beta | Application | Application |  | Start-MgCommunicationCallParticipantHoldMusic, Start-MgBetaCommunicationCallParticipantHoldMusic |
| POST | `/communications/calls/{id}/participants/{id}/stopHoldMusic` | v1.0, beta | Application | Application |  | Stop-MgCommunicationCallParticipantHoldMusic, Stop-MgBetaCommunicationCallParticipantHoldMusic |
| POST | `/communications/calls/{id}/participants/muteAll` | beta | Application |  | Calls.JoinGroupCall.All (Application) | Invoke-MgBetaMuteAllCommunicationCallParticipant |
| POST | `/communications/calls/57dab8b1894c409ab240bd8beae78896/answer` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) |  |
| PS | `C:\>Set-CsApplicationMeetingConfiguration-AllowRemoveParticipantAppIds@{id}` | v1.0, beta | Application |  | Calls.JoinGroupCall.All (Application) |  |

## Data it exposes

- [addLargeGalleryViewOperation](https://learn.microsoft.com/graph/api/resources/addlargegalleryviewoperation?view=graph-rest-1.0)
- [appHostedMediaConfig](https://learn.microsoft.com/graph/api/resources/apphostedmediaconfig?view=graph-rest-1.0)
- [call](https://learn.microsoft.com/graph/api/resources/call?view=graph-rest-1.0)
- [chatInfo](https://learn.microsoft.com/graph/api/resources/chatinfo?view=graph-rest-1.0)
- [commsOperation](https://learn.microsoft.com/graph/api/resources/commsoperation?view=graph-rest-1.0)
- [contentSharingSession](https://learn.microsoft.com/graph/api/resources/contentsharingsession?view=graph-rest-1.0)
- [identitySet](https://learn.microsoft.com/graph/api/resources/identityset?view=graph-rest-1.0)
- [incomingCallOptions](https://learn.microsoft.com/graph/api/resources/incomingcalloptions?view=graph-rest-1.0)
- [invitationParticipantInfo](https://learn.microsoft.com/graph/api/resources/invitationparticipantinfo?view=graph-rest-1.0)
- [meetingInfo](https://learn.microsoft.com/graph/api/resources/meetinginfo?view=graph-rest-1.0)
- [participant](https://learn.microsoft.com/graph/api/resources/participant?view=graph-rest-1.0)
- [serviceHostedMediaConfig](https://learn.microsoft.com/graph/api/resources/servicehostedmediaconfig?view=graph-rest-1.0)
- [startHoldMusicOperation](https://learn.microsoft.com/graph/api/resources/startholdmusicoperation?view=graph-rest-1.0)
