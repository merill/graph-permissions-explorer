# RealTimeActivityFeed.Read.All

> Allows the app to get direct access to real-time enriched data in a meeting, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/RealTimeActivityFeed.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Access real-time enriched data in a meeting as an app
- Description: Allows the app to get direct access to real-time enriched data in a meeting, without a signed-in user.
- ID: abafe00f-ea87-4c63-b8a8-0e7bb0a88144
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Access real-time enriched data in a meeting
- Description: Allows the app to get direct access to real-time enriched data in a meeting, on behalf of the signed-in user.
- ID: db5d5bae-0c9e-444e-9390-8a5fea98c253
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/communications/realTimeActivityFeed/meetings/{id}/transcripts` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/communications/realTimeActivityFeed/subscriptions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/communications/realTimeActivityFeed/subscriptions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/copilot/communications/realTimeActivityFeed/subscriptions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/copilot/communications/realTimeActivityFeed/subscriptions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/communications/realTimeActivityFeed/subscriptions/{id}/getArtifacts` | beta | Application, Delegated | Application, Delegated |  |  |
