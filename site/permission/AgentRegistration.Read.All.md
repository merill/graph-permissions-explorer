# AgentRegistration.Read.All

> Allows the user to read all agent registration information

Source: https://graphpermissions.merill.net/permission/AgentRegistration.Read.All.html
Last changed: 2026-12-16 (1 moved to v1.0)
Data checked: 2026-12-23

## Permission types

### Application

- Display name: Read all agent registrations
- Description: Allows the app to read agent registration information without a signed-in user.
- ID: d3acceb6-4673-47c0-aeac-582f2c7cf72c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all agent registrations
- Description: Allows the user to read all agent registration information
- ID: ef96ce0b-b2ea-4ae4-a783-108212d8ecee
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/agentRegistrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
