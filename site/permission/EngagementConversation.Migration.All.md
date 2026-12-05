# EngagementConversation.Migration.All

> Allows the app to create Viva Engage conversations without a signed-in user.

Source: https://graphpermissions.merill.net/permission/EngagementConversation.Migration.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write all Viva Engage conversations
- Description: Allows the app to create Viva Engage conversations without a signed-in user.
- ID: e1d2136d-eaaf-427a-a7db-f97dbe847c27
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)


## APIs (17)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/employeeexperience/attachableLinks` | beta | Application |  |  |  |
| POST | `/employeeexperience/communities/{id}/microsoft.graph.completeUploadSession` | v1.0, beta | Application |  |  |  |
| POST | `/employeeexperience/communities/{id}/microsoft.graph.createUploadSession` | v1.0, beta | Application |  |  |  |
| POST | `/employeeexperience/conversations` | beta | Application |  |  |  |
| POST | `/employeeexperience/conversations/{id}/messages` | beta | Application |  |  |  |
| POST | `/employeeexperience/conversations/{id}/messages/{id}/microsoft.graph.addReaction` | beta | Application |  |  |  |
| POST | `/employeeExperience/conversations/{id}/messages/{id}/microsoft.graph.engagementConversationMessage/microsoft.graph.markBestReply` | beta | Application |  |  |  |
| POST | `/employeeExperience/conversations/{id}/messages/{id}/microsoft.graph.engagementConversationMessage/microsoft.graph.vote` | beta | Application |  |  |  |
| POST | `/employeeexperience/conversations/{id}/messages/{id}/microsoft.graph.engagementConversationPollMessage/microsoft.graph.vote` | beta | Application |  |  |  |
| POST | `/employeeexperience/conversations/{id}/messages/{id}/replies` | beta | Application |  |  |  |
| POST | `/employeeExperience/conversations/{id}/microsoft.graph.engagementConversation/microsoft.graph.vote` | beta | Application |  |  |  |
| GET | `/employeeExperience/engagementAsyncOperations/{id}` | v1.0, beta | Application |  | Community.Read.All (Application) |  |
| POST | `/employeeexperience/networkQuestions/completeUploadSession` | beta | Application |  |  |  |
| POST | `/employeeexperience/networkQuestions/createUploadSession` | beta | Application |  |  |  |
| POST | `/users/{id}/employeeExperience/storyline/microsoft.graph.completeUploadSession` | beta | Application |  |  |  |
| POST | `/users/{id}/employeeExperience/storyline/microsoft.graph.createUploadSessions` | beta | Application |  |  |  |
| POST | `/users/{id}/employeeExperience/storyline/microsoft.graph.follow` | beta | Application |  | Storyline.ReadWrite.All (Application) |  |

## Data it exposes

- [engagementAsyncOperation](https://learn.microsoft.com/graph/api/resources/engagementasyncoperation?view=graph-rest-1.0)
