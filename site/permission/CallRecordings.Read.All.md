# CallRecordings.Read.All

> Allows the app to read all recordings of calls, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CallRecordings.Read.All.html
Last changed: 2026-12-05 (3 APIs added)
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all call recordings
- Description: Allows the app to read call recordings for all calls without a signed-in user.
- ID: ce8fb1f1-5e1f-44a0-b102-4ec28454d0dc
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all recordings of calls. 
- Description: Allows the app to read all recordings of calls, on behalf of the signed-in user.
- ID: 63d31bd6-bcf5-40ca-8283-ba4130a66405
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/adhocCalls/{id}/recordings` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/adhocCalls/{id}/recordings/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/adhocCalls/{id}/recordings/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/onlineMeetings/{id}/recordings/{id}` | v1.0, beta | Application | Application |  | Get-MgUserOnlineMeetingRecording |
| GET | `/users/{id}/adhocCalls/{id}/recordings` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/adhocCalls/{id}/recordings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/adhocCalls/{id}/recordings/{id}/content` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/adhocCalls/getAllRecordings` | v1.0, beta | Application | Application |  |  |
| GET | `/users/{id}/adhocCalls/getAllRecordings(userId={id},startDateTime={id},endDateTime={id})` | v1.0, beta | Application | Application |  |  |
| GET | `/users/{id}/onlineMeetings/{id}/recordings/{id}` | v1.0, beta | Application | Application |  | Get-MgUserOnlineMeetingRecording |

## Data it exposes

- [adhocCall](https://learn.microsoft.com/graph/api/resources/adhoccall?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
