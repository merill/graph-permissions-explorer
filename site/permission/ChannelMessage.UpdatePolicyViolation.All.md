# ChannelMessage.UpdatePolicyViolation.All

> Allows the app to update Microsoft Teams channel messages by patching a set of Data Loss Prevention (DLP) policy violation properties to handle the output of DLP processing.

Source: https://graphpermissions.merill.net/permission/ChannelMessage.UpdatePolicyViolation.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Flag channel messages for violating policy
- Description: Allows the app to update Microsoft Teams channel messages by patching a set of Data Loss Prevention (DLP) policy violation properties to handle the output of DLP processing.
- ID: 4d02b0cc-d90b-441f-8d82-4fb55c34d6bb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}` | v1.0 | Application | Application |  |  |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}/replies/{id}` | v1.0 | Application | Application |  |  |
| PATCH | `/teams/{id}/channels/{id}/messages/{id}` | v1.0, beta | Application | Application |  | Update-MgTeamChannelMessage, Update-MgBetaTeamChannelMessage |
| PATCH | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}` | v1.0, beta | Application | Application |  | Update-MgTeamChannelMessageReply, Update-MgBetaTeamChannelMessageReply |
