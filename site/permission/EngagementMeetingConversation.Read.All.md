# EngagementMeetingConversation.Read.All

> Allows the app to read Viva Engage Teams QA conversations, and to read their properties on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EngagementMeetingConversation.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all Viva Engage Teams QA conversations
- Description: Allows the app to list Viva Engage Teams QA conversations, and to read their properties without a signed-in user.
- ID: d746beae-b46e-446e-924a-5b805a5c4467
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Viva Engage Teams QA conversations
- Description: Allows the app to read Viva Engage Teams QA conversations, and to read their properties on behalf of the signed-in user.
- ID: 58c5819e-29bd-4400-ad52-82cd82a63fbd
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/communications/getAllOnlineMeetingMessages` | v1.0, beta | Application | Application |  | Get-MgCommunicationOnlineMeetingMessage, Get-MgBetaCommunicationOnlineMeetingMessage |
| GET | `/communications/onlineMeetingConversations/{id}/messages/{id}/reactions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgCommunicationOnlineMeetingConversationMessageReaction, Get-MgBetaCommunicationOnlineMeetingConversationMessageReaction |
| GET | `/communications/onlineMeetingConversations/conversations/{id}/messages/{id}/reactions` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [engagementConversationMessage](https://learn.microsoft.com/graph/api/resources/engagementconversationmessage?view=graph-rest-1.0)
- [engagementConversationMessageReaction](https://learn.microsoft.com/graph/api/resources/engagementconversationmessagereaction?view=graph-rest-1.0)
