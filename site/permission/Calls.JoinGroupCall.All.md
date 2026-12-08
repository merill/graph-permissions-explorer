# Calls.JoinGroupCall.All

> Allows the app to join group calls and scheduled meetings in your organization, without a signed-in user.  The app will be joined with the privileges of a directory user to meetings in your organization.

Source: https://graphpermissions.merill.net/permission/Calls.JoinGroupCall.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Join group calls and meetings as an app
- Description: Allows the app to join group calls and scheduled meetings in your organization, without a signed-in user.  The app will be joined with the privileges of a directory user to meetings in your organization.
- ID: f6b49018-60ab-4f81-83bd-22caeabfed2d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (56)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/app/calls` | beta | Application |  | Calls.JoinGroupCalls.Chat (Application) |  |
| POST | `/app/calls/{id}/addLargeGalleryView` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) |  |
| POST | `/app/calls/{id}/answer` | beta | Application | Application |  |  |
| GET | `/app/calls/{id}/audioRoutingGroups` | v1.0, beta | Application | Application |  |  |
| POST | `/app/calls/{id}/audioRoutingGroups` | v1.0, beta | Application | Application |  |  |
| GET | `/app/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application | Application |  |  |
| PATCH | `/app/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/app/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application | Application |  |  |
| POST | `/app/calls/{id}/lowerHand` | beta | Application |  |  |  |
| GET | `/app/calls/{id}/participants/{id}` | beta | Application | Application |  |  |
| DELETE | `/app/calls/{id}/participants/{id}` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/participants/{id}/admitFromLobby` | beta | Application |  |  |  |
| POST | `/app/calls/{id}/participants/{id}/lowerHand` | beta | Application |  |  |  |
| POST | `/app/calls/{id}/participants/{id}/mute` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/participants/{id}/removeFromLobby` | beta | Application |  |  |  |
| POST | `/app/calls/{id}/participants/admitAllFromLobby` | beta | Application |  |  |  |
| POST | `/app/calls/{id}/participants/configuremixer` | beta | Application |  | Calls.InitiateGroupCall.All (Application) |  |
| POST | `/app/calls/{id}/participants/lowerAllHands` | beta | Application |  |  |  |
| POST | `/app/calls/{id}/participants/muteAll` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/raiseHand` | beta | Application |  |  |  |
| POST | `/app/calls/{id}/startRecording` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/startTranscription` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/stopRecording` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/stopTranscription` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/updateRecordingStatus` | beta | Application |  | Calls.AccessMedia.All (Application) |  |
| POST | `/communications/calls` | v1.0, beta | Application |  | Calls.JoinGroupCalls.Chat (Application) | New-MgCommunicationCall, New-MgBetaCommunicationCall |
| POST | `/communications/calls/{id}/addLargeGalleryView` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) | Add-MgCommunicationCallLargeGalleryView, Add-MgBetaCommunicationCallLargeGalleryView |
| POST | `/communications/calls/{id}/answer` | v1.0, beta | Application | Application |  | Invoke-MgAnswerCommunicationCall, Invoke-MgBetaAnswerCommunicationCall |
| GET | `/communications/calls/{id}/audioRoutingGroups` | v1.0, beta | Application | Application |  | Get-MgCommunicationCallAudioRoutingGroup, Get-MgBetaCommunicationCallAudioRoutingGroup |
| POST | `/communications/calls/{id}/audioRoutingGroups` | v1.0, beta | Application | Application |  | New-MgCommunicationCallAudioRoutingGroup, New-MgBetaCommunicationCallAudioRoutingGroup |
| GET | `/communications/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application | Application |  | Get-MgCommunicationCallAudioRoutingGroup, Get-MgBetaCommunicationCallAudioRoutingGroup |
| PATCH | `/communications/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application | Application |  | Update-MgCommunicationCallAudioRoutingGroup, Update-MgBetaCommunicationCallAudioRoutingGroup |
| DELETE | `/communications/calls/{id}/audioRoutingGroups/{id}` | v1.0, beta | Application | Application |  | Remove-MgCommunicationCallAudioRoutingGroup, Remove-MgBetaCommunicationCallAudioRoutingGroup |
| GET | `/communications/calls/{id}/contentSharingSessions` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) | Get-MgCommunicationCallContentSharingSession, Get-MgBetaCommunicationCallContentSharingSession |
| GET | `/communications/calls/{id}/contentSharingSessions/{id}` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) | Get-MgCommunicationCallContentSharingSession, Get-MgBetaCommunicationCallContentSharingSession |
| POST | `/communications/calls/{id}/lowerHand` | v1.0, beta | Application |  |  |  |
| POST | `/communications/calls/{id}/microsoft.graph.StartRecording` | beta | Application | Application |  | Start-MgBetaCommunicationCallRecording |
| POST | `/communications/calls/{id}/microsoft.graph.StartTranscription` | beta | Application | Application |  | Start-MgBetaCommunicationCallTranscription |
| POST | `/communications/calls/{id}/microsoft.graph.StopRecording` | beta | Application | Application |  | Stop-MgBetaCommunicationCallRecording |
| POST | `/communications/calls/{id}/microsoft.graph.StopTranscription` | beta | Application | Application |  | Stop-MgBetaCommunicationCallTranscription |
| GET | `/communications/calls/{id}/participants/{id}` | v1.0, beta | Application | Application |  | Get-MgCommunicationCallParticipant, Get-MgBetaCommunicationCallParticipant |
| DELETE | `/communications/calls/{id}/participants/{id}` | v1.0, beta | Application | Application |  | Remove-MgCommunicationCallParticipant, Remove-MgBetaCommunicationCallParticipant |
| POST | `/communications/calls/{id}/participants/{id}/admitFromLobby` | v1.0, beta | Application |  |  |  |
| POST | `/communications/calls/{id}/participants/{id}/lowerHand` | v1.0, beta | Application |  |  |  |
| POST | `/communications/calls/{id}/participants/{id}/mute` | v1.0, beta | Application | Application |  | Invoke-MgMuteCommunicationCallParticipant, Invoke-MgBetaMuteCommunicationCallParticipant |
| POST | `/communications/calls/{id}/participants/{id}/removeFromLobby` | v1.0, beta | Application |  |  |  |
| POST | `/communications/calls/{id}/participants/{id}/startHoldMusic` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) | Start-MgCommunicationCallParticipantHoldMusic, Start-MgBetaCommunicationCallParticipantHoldMusic |
| POST | `/communications/calls/{id}/participants/{id}/stopHoldMusic` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) | Stop-MgCommunicationCallParticipantHoldMusic, Stop-MgBetaCommunicationCallParticipantHoldMusic |
| POST | `/communications/calls/{id}/participants/admitAllFromLobby` | v1.0, beta | Application |  |  |  |
| POST | `/communications/calls/{id}/participants/configuremixer` | v1.0, beta | Application |  | Calls.InitiateGroupCall.All (Application) |  |
| POST | `/communications/calls/{id}/participants/lowerAllHands` | v1.0, beta | Application |  |  |  |
| POST | `/communications/calls/{id}/participants/muteAll` | beta | Application | Application |  | Invoke-MgBetaMuteAllCommunicationCallParticipant |
| POST | `/communications/calls/{id}/raiseHand` | v1.0, beta | Application |  |  |  |
| POST | `/communications/calls/{id}/updateRecordingStatus` | v1.0, beta | Application |  | Calls.AccessMedia.All (Application) | Update-MgCommunicationCallRecordingStatus, Update-MgBetaCommunicationCallRecordingStatus |
| POST | `/communications/calls/57dab8b1894c409ab240bd8beae78896/answer` | v1.0, beta | Application | Application |  |  |
| PS | `C:\>Set-CsApplicationMeetingConfiguration-AllowRemoveParticipantAppIds@{id}` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [addLargeGalleryViewOperation](https://learn.microsoft.com/graph/api/resources/addlargegalleryviewoperation?view=graph-rest-1.0)
- [appHostedMediaConfig](https://learn.microsoft.com/graph/api/resources/apphostedmediaconfig?view=graph-rest-1.0)
- [audioRoutingGroup](https://learn.microsoft.com/graph/api/resources/audioroutinggroup?view=graph-rest-1.0)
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
- [startRecordingOperation](https://learn.microsoft.com/graph/api/resources/startrecordingoperation?view=graph-rest-1.0)
- [startTranscriptionOperation](https://learn.microsoft.com/graph/api/resources/starttranscriptionoperation?view=graph-rest-1.0)
- [stopRecordingOperation](https://learn.microsoft.com/graph/api/resources/stoprecordingoperation?view=graph-rest-1.0)
- [stopTranscriptionOperation](https://learn.microsoft.com/graph/api/resources/stoptranscriptionoperation?view=graph-rest-1.0)
- [updateRecordingStatusOperation](https://learn.microsoft.com/graph/api/resources/updaterecordingstatusoperation?view=graph-rest-1.0)
