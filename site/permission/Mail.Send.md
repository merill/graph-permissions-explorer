# Mail.Send

> Allows the app to send mail as users in the organization.

Source: https://graphpermissions.merill.net/permission/Mail.Send.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Send mail as any user
- Description: Allows the app to send mail as any user without a signed-in user.
- ID: b633e1c5-b582-4048-a93e-9f11b44c7e96
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Send mail as a user 
- Description: Allows the app to send mail as users in the organization.
- ID: e383f46e-2787-4529-855e-0e479a3ffac0
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/auth-limit-mailbox-access) to limit app access to *specific* mailboxes and not to all the mailboxes in the organization, even if the app has been granted the *Mail.Send* application permission.

*Mail.Send* is valid valid for both Microsoft accounts and work or school accounts.

With the *Mail.Send* permission, an app can send mail and save a copy to the user's Sent Items folder, even if the app isn't granted the *Mail.ReadWrite* or *Mail.ReadWrite.Shared* permission.

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/mailFolders/{id}/messages/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgForwardUserMailFolderMessage, Invoke-MgBetaForwardUserMailFolderMessage |
| POST | `/me/mailFolders/{id}/messages/{id}/reply` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReplyUserMailFolderMessage, Invoke-MgBetaReplyUserMailFolderMessage |
| POST | `/me/mailFolders/{id}/messages/{id}/replyAll` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReplyAllUserMailFolderMessage, Invoke-MgBetaReplyAllUserMailFolderMessage |
| POST | `/me/messages/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgForwardUserMessage, Invoke-MgBetaForwardUserMessage |
| POST | `/me/messages/{id}/reply` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReplyUserMessage, Invoke-MgBetaReplyUserMessage |
| POST | `/me/messages/{id}/replyAll` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReplyAllUserMessage, Invoke-MgBetaReplyAllUserMessage |
| POST | `/me/messages/{id}/send` | v1.0, beta | Application, Delegated | Application, Delegated |  | Send-MgUserMessage, Send-MgBetaUserMessage |
| POST | `/me/messages/{id}/unsubscribe` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaUnsubscribeUserMessage |
| POST | `/me/sendMail` | v1.0, beta | Application, Delegated | Application, Delegated |  | Send-MgUserMail, Send-MgBetaUserMail |
| POST | `/users/{id}/mailFolders/{id}/messages/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgForwardUserMailFolderMessage, Invoke-MgBetaForwardUserMailFolderMessage |
| POST | `/users/{id}/mailFolders/{id}/messages/{id}/reply` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReplyUserMailFolderMessage, Invoke-MgBetaReplyUserMailFolderMessage |
| POST | `/users/{id}/mailFolders/{id}/messages/{id}/replyAll` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReplyAllUserMailFolderMessage, Invoke-MgBetaReplyAllUserMailFolderMessage |
| POST | `/users/{id}/messages/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgForwardUserMessage, Invoke-MgBetaForwardUserMessage |
| POST | `/users/{id}/messages/{id}/reply` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReplyUserMessage, Invoke-MgBetaReplyUserMessage |
| POST | `/users/{id}/messages/{id}/replyAll` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReplyAllUserMessage, Invoke-MgBetaReplyAllUserMessage |
| POST | `/users/{id}/messages/{id}/send` | v1.0, beta | Application, Delegated | Application, Delegated |  | Send-MgUserMessage, Send-MgBetaUserMessage |
| POST | `/users/{id}/messages/{id}/unsubscribe` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaUnsubscribeUserMessage |
| POST | `/users/{id}/sendMail` | v1.0, beta | Application, Delegated | Application, Delegated |  | Send-MgUserMail, Send-MgBetaUserMail |

## Data it exposes

- [attachment](https://learn.microsoft.com/graph/api/resources/attachment?view=graph-rest-1.0)
- [fileAttachment](https://learn.microsoft.com/graph/api/resources/fileattachment?view=graph-rest-1.0)
- [mention](https://learn.microsoft.com/graph/api/resources/mention?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [recipient](https://learn.microsoft.com/graph/api/resources/recipient?view=graph-rest-1.0)
