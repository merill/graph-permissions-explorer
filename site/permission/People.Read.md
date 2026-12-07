# People.Read

> Allows the app to read a ranked list of relevant people of the signed-in user. The list includes local contacts, contacts from social networking, your organization's directory, and people from recent communications (such as email and Skype).

Source: https://graphpermissions.merill.net/permission/People.Read.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read users' relevant people lists
- Description: Allows the app to read a ranked list of relevant people of the signed-in user. The list includes local contacts, contacts from social networking, your organization's directory, and people from recent communications (such as email and Skype).
- ID: ba47897c-39ec-4d83-8086-ee8256fa737d
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/people` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPerson, Get-MgBetaUserPerson |
| GET | `/users/{id}/people` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPerson, Get-MgBetaUserPerson |

## Data it exposes

- [person](https://learn.microsoft.com/graph/api/resources/person?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
