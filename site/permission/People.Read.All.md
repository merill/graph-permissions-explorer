# People.Read.All

> Allows the app to read a scored list of relevant people of the signed-in user or other users in the signed-in user's organization. The list can include local contacts, contacts from social networking, your organization's directory, and people from recent communications (such as email and Skype).

Source: https://graphpermissions.merill.net/permission/People.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all users' relevant people lists
- Description: Allows the app to read any user's scored list of relevant people, without a signed-in user. The list can include local contacts, contacts from social networking, your organization's directory, and people from recent communications (such as email and Skype).
- ID: b528084d-ad10-4598-8b93-929746b4d7d6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all users' relevant people lists
- Description: Allows the app to read a scored list of relevant people of the signed-in user or other users in the signed-in user's organization. The list can include local contacts, contacts from social networking, your organization's directory, and people from recent communications (such as email and Skype).
- ID: b89f9189-71a5-4e70-b041-9887f0bc7e4a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/people` | v1.0, beta | Application, Delegated | Application | People.Read (Delegated) | Get-MgUserPerson, Get-MgBetaUserPerson |
| GET | `/users/{id}/people` | v1.0, beta | Application, Delegated | Application | People.Read (Delegated) | Get-MgUserPerson, Get-MgBetaUserPerson |

## Data it exposes

- [person](https://learn.microsoft.com/graph/api/resources/person?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
