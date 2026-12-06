# ExchangeMessageTrace.Read.All

> Allows the app to search the email message trace on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ExchangeMessageTrace.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Search the email message trace
- Description: Allows the app to search the email message trace, without a signed-in user.
- ID: 89b20d8a-76e2-4057-867b-9961f800b9a4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Search the email message trace
- Description: Allows the app to search the email message trace on behalf of the signed-in user.
- ID: b2e7d27e-14e7-41ad-bb15-a88ceb9c3e90
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/exchange/tracing/messageTraces` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/exchange/tracing/messagetraces/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/exchange/tracing/messageTraces/{id}/getDetailsByRecipient(recipientAddress='parameterValue')` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [exchangeMessageTrace](https://learn.microsoft.com/graph/api/resources/exchangemessagetrace?view=graph-rest-1.0)
- [exchangeMessageTraceDetail](https://learn.microsoft.com/graph/api/resources/exchangemessagetracedetail?view=graph-rest-1.0)
