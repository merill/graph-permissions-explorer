# CallTranscripts.Read.All

> Allows the app to read all transcripts of calls, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CallTranscripts.Read.All.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all call transcripts
- Description: Allows the app to read call transcripts for all calls without a signed-in user.
- ID: 4cd61b6d-8692-40bf-9d90-7f38db5e5fce
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all transcripts of calls. 
- Description: Allows the app to read all transcripts of calls, on behalf of the signed-in user.
- ID: fbace248-5d8e-441c-85ca-cc19221a69a2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/adhocCalls/{id}/transcripts` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/adhocCalls/{id}/transcripts/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/adhocCalls/{id}/transcripts/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/adhocCalls/{id}/transcripts/{id}/metadataContent` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/onlineMeetings/{id}/transcripts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingTranscript, Get-MgBetaUserOnlineMeetingTranscript |
| GET | `/users/{id}/adhocCalls/{id}/transcripts` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/adhocCalls/{id}/transcripts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/adhocCalls/{id}/transcripts/{id}/content` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/adhocCalls/{id}/transcripts/{id}/metadataContent` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/adhocCalls/getAllTranscripts` | v1.0, beta | Application | Application |  |  |
| GET | `/users/{id}/adhocCalls/getAllTranscripts(userId={id},startDateTime={id},endDateTime={id})` | v1.0, beta | Application | Application |  |  |
| GET | `/users/{id}/onlineMeetings/{id}/transcripts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingTranscript, Get-MgBetaUserOnlineMeetingTranscript |

## Data it exposes

- [adhocCall](https://learn.microsoft.com/graph/api/resources/adhoccall?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
