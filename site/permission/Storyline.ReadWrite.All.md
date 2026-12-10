# Storyline.ReadWrite.All

> Allows the app to modify the Viva Engage storyline and read all storyline properties on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Storyline.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all Viva Engage storylines
- Description: Allows the app to modify Viva Engage storylines, read all storylines properties, update storyline properties, and delete storyline properties without a signed-in user.
- ID: 6eff534b-699e-44d9-af61-a4182f0ec37e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all Viva Engage storylines
- Description: Allows the app to modify the Viva Engage storyline and read all storyline properties on behalf of the signed-in user.
- ID: fd1d61cb-4e4b-4d15-a6d2-161348681d84
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/employeeExperience/storyline` | beta | Application, Delegated |  |  |  |
| POST | `/users/{id}/employeeExperience/storyline/follow` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/employeeExperience/storyline/followers` | beta | Delegated |  |  |  |
| GET | `/users/{id}/employeeExperience/storyline/followings` | beta | Delegated |  |  |  |
| POST | `/users/{id}/employeeExperience/storyline/unfollow` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [engagementIdentitySet](https://learn.microsoft.com/graph/api/resources/engagementidentityset?view=graph-rest-1.0)
- [storyline](https://learn.microsoft.com/graph/api/resources/storyline?view=graph-rest-1.0)
- [storylineFollower](https://learn.microsoft.com/graph/api/resources/storylinefollower?view=graph-rest-1.0)
- [storylineFollowing](https://learn.microsoft.com/graph/api/resources/storylinefollowing?view=graph-rest-1.0)
