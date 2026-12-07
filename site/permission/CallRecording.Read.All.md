# CallRecording.Read.All

> 

Source: https://graphpermissions.merill.net/permission/CallRecording.Read.All.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/onlineMeetings/{id}/recordings/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeetingRecording |
| GET | `/users/{id}/onlineMeetings/{id}/recordings/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeetingRecording |

## Data it exposes

- [adhocCall](https://learn.microsoft.com/graph/api/resources/adhoccall?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
