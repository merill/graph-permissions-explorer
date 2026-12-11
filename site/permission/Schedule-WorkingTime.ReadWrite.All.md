# Schedule-WorkingTime.ReadWrite.All

> Allows the app to trigger the working time policies and read the working time status for other users in your organization, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/Schedule-WorkingTime.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Trigger working time policies and read the working time status
- Description: Allows the app to trigger the working time policies and read the working time status for other users in your organization, without a signed-in user.
- ID: 0b21c159-dbf4-4dbb-a6f6-490e412c716e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/solutions` | v1.0, beta | Application | Application |  |  |
| GET | `/users/{id}/solutions/schedule` | v1.0, beta | Application | Application |  |  |
| GET | `/users/{id}/solutions/workingTimeSchedule` | v1.0, beta | Application | Application |  |  |
| POST | `/users/{id}/solutions/workingTimeSchedule/endWorkingTime` | v1.0, beta | Application | Application |  |  |
| POST | `/users/{id}/solutions/workingTimeSchedule/startWorkingTime` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [workingTimeSchedule](https://learn.microsoft.com/graph/api/resources/workingtimeschedule?view=graph-rest-1.0)
