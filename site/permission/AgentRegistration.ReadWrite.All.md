# AgentRegistration.ReadWrite.All

> Allows the user to read and write all agent registration information

Source: https://graphpermissions.merill.net/permission/AgentRegistration.ReadWrite.All.html
Last changed: 2026-12-16 (4 moved to v1.0)
Data checked: 2026-12-17

## Permission types

### Application

- Display name: Read and write all agent registrations
- Description: Allows the app to read and write agent registration information without a signed-in user.
- ID: 39fb8c64-7bd3-4107-8515-14d6e55ddda4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all agent registrations
- Description: Allows the user to read and write all agent registration information
- ID: 20f263bf-7d50-4e66-912c-16b4b4194fd4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/copilot/agentRegistrations` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/agentRegistrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/copilot/agentRegistrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/copilot/agentRegistrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
