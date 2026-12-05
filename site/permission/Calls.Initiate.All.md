# Calls.Initiate.All

> Allows the app to place outbound calls to a single user and transfer calls to users in your organization’s directory, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/Calls.Initiate.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Initiate outgoing 1 to 1 calls from the app
- Description: Allows the app to place outbound calls to a single user and transfer calls to users in your organization’s directory, without a signed-in user.
- ID: 284383ee-7f6e-4e40-a2a8-e85dcb029101
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (25)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/app/calls` | beta | Application |  | Calls.JoinGroupCalls.Chat (Application) |  |
| GET | `/app/calls/{id}` | beta | Application | Application |  |  |
| DELETE | `/app/calls/{id}` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/cancelMediaProcessing` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/mute` | beta | Application | Application |  |  |
| GET | `/app/calls/{id}/participants` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/playPrompt` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/redirect` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/sendDtmfTones` | v1.0, beta | Application | Application |  |  |
| POST | `/app/calls/{id}/transfer` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/unmute` | beta | Application | Application |  |  |
| POST | `/communications/calls` | v1.0, beta | Application |  | Calls.JoinGroupCalls.Chat (Application) | New-MgCommunicationCall, New-MgBetaCommunicationCall |
| GET | `/communications/calls/{id}` | v1.0, beta | Application | Application |  | Get-MgCommunicationCall, Get-MgBetaCommunicationCall |
| DELETE | `/communications/calls/{id}` | v1.0, beta | Application | Application |  | Remove-MgCommunicationCall, Remove-MgBetaCommunicationCall |
| POST | `/communications/calls/{id}/cancelMediaProcessing` | v1.0, beta | Application | Application |  | Stop-MgCommunicationCallMediaProcessing, Stop-MgBetaCommunicationCallMediaProcessing |
| GET | `/communications/calls/{id}/contentSharingSessions` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) | Get-MgCommunicationCallContentSharingSession, Get-MgBetaCommunicationCallContentSharingSession |
| GET | `/communications/calls/{id}/contentSharingSessions/{id}` | v1.0, beta | Application |  | Calls.JoinGroupCallAsGuest.All (Application) | Get-MgCommunicationCallContentSharingSession, Get-MgBetaCommunicationCallContentSharingSession |
| POST | `/communications/calls/{id}/keepAlive` | v1.0, beta | Application | Application |  | Invoke-MgKeepCommunicationCallAlive, Invoke-MgBetaKeepCommunicationCallAlive |
| POST | `/communications/calls/{id}/mute` | v1.0, beta | Application | Application |  | Invoke-MgMuteCommunicationCall, Invoke-MgBetaMuteCommunicationCall |
| GET | `/communications/calls/{id}/participants` | v1.0, beta | Application | Application |  | Get-MgCommunicationCallParticipant, Get-MgBetaCommunicationCallParticipant |
| POST | `/communications/calls/{id}/playPrompt` | v1.0, beta | Application | Application |  | Invoke-MgPlayCommunicationCallPrompt, Invoke-MgBetaPlayCommunicationCallPrompt |
| POST | `/communications/calls/{id}/redirect` | v1.0, beta | Application | Application |  | Invoke-MgRedirectCommunicationCall, Invoke-MgBetaRedirectCommunicationCall |
| POST | `/communications/calls/{id}/sendDtmfTones` | v1.0, beta | Application | Application |  | Send-MgCommunicationCallDtmfTone, Send-MgBetaCommunicationCallDtmfTone |
| POST | `/communications/calls/{id}/transfer` | v1.0, beta | Application | Application |  | Move-MgCommunicationCall, Move-MgBetaCommunicationCall |
| POST | `/communications/calls/{id}/unmute` | v1.0, beta | Application | Application |  | Invoke-MgUnmuteCommunicationCall, Invoke-MgBetaUnmuteCommunicationCall |

## Data it exposes

- [appHostedMediaConfig](https://learn.microsoft.com/graph/api/resources/apphostedmediaconfig?view=graph-rest-1.0)
- [call](https://learn.microsoft.com/graph/api/resources/call?view=graph-rest-1.0)
- [commsOperation](https://learn.microsoft.com/graph/api/resources/commsoperation?view=graph-rest-1.0)
- [contentSharingSession](https://learn.microsoft.com/graph/api/resources/contentsharingsession?view=graph-rest-1.0)
- [identitySet](https://learn.microsoft.com/graph/api/resources/identityset?view=graph-rest-1.0)
- [invitationParticipantInfo](https://learn.microsoft.com/graph/api/resources/invitationparticipantinfo?view=graph-rest-1.0)
- [mediaPrompt](https://learn.microsoft.com/graph/api/resources/mediaprompt?view=graph-rest-1.0)
- [MuteParticipantOperation](https://learn.microsoft.com/graph/api/resources/muteparticipantoperation?view=graph-rest-1.0)
- [participant](https://learn.microsoft.com/graph/api/resources/participant?view=graph-rest-1.0)
- [participantInfo](https://learn.microsoft.com/graph/api/resources/participantinfo?view=graph-rest-1.0)
- [playPromptOperation](https://learn.microsoft.com/graph/api/resources/playpromptoperation?view=graph-rest-1.0)
- [sendDtmfTonesOperation](https://learn.microsoft.com/graph/api/resources/senddtmftonesoperation?view=graph-rest-1.0)
- [serviceHostedMediaConfig](https://learn.microsoft.com/graph/api/resources/servicehostedmediaconfig?view=graph-rest-1.0)
- [toneInfo](https://learn.microsoft.com/graph/api/resources/toneinfo?view=graph-rest-1.0)
