# CallRecords.Read.All

> Allows the app to read call records for all calls and online meetings without a signed-in user.

Source: https://graphpermissions.merill.net/permission/CallRecords.Read.All.html
Data checked: 2026-12-31

## Permission types

### Application

- Display name: Read all call records
- Description: Allows the app to read call records for all calls and online meetings without a signed-in user.
- ID: 45bbb07e-7321-4fd7-a8f6-3ff27e6a81c8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## Notes

The *CallRecords.Read.All* permission grants an application privileged access to [callRecords](https://docs.microsoft.com/graph/api/resources/callrecords-callrecord) for every call and online meeting within your organization, including calls to and from external phone numbers. This includes potentially sensitive details about who participated in the call, as well as technical information pertaining to these calls and meetings that can be used for network troubleshooting, such as IP addresses, device details, and other network information.

> [!IMPORTANT]
>
> - Discretion should be used when granting these permissions to applications. Call records can provide insights into the operation of your business, and so can be a target for malicious actors. Only grant these permissions to applications you trust to meet your data protection requirements.
> - Make sure that you are compliant with the laws and regulations in your area regarding data protection and confidentiality of communications. Please see the [Terms of Use](https://docs.microsoft.com/legal/microsoft-apis/terms-of-use) and consult with your legal counsel for more information.

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/communications/callRecords` | v1.0, beta | Application | Application |  |  |
| GET | `/communications/callRecords/{id}` | v1.0, beta | Application | Application |  | Get-MgCommunicationCallRecord, Get-MgBetaCommunicationCallRecord |
| GET | `/communications/callRecords/{id}/participants_v2` | v1.0, beta | Application | Application |  | Get-MgCommunicationCallRecordParticipantV2, Get-MgBetaCommunicationCallRecordParticipantV2 |
| GET | `/communications/callRecords/{id}/sessions` | v1.0, beta | Application | Application |  | Get-MgCommunicationCallRecordSession, Get-MgBetaCommunicationCallRecordSession |
| GET | `/communications/callrecords/getdirectroutingcalls` | v1.0, beta | Application |  | CallRecord-PstnCalls.Read.All (Application) |  |
| GET | `/communications/callRecords/getDirectRoutingCalls(fromDateTime={id},toDateTime={id})` | v1.0, beta | Application | Application |  |  |
| GET | `/communications/callRecords/getPstnBlockedUsersLog(fromDateTime={id},toDateTime={id})` | beta | Application | Application |  | Get-MgBetaCommunicationCallRecordPstnBlockedUserLog |
| GET | `/communications/callrecords/getpstncalls` | v1.0, beta | Application |  | CallRecord-PstnCalls.Read.All (Application) |  |
| GET | `/communications/callRecords/getPstnCalls(fromDateTime={id},toDateTime={id})` | v1.0, beta | Application | Application |  |  |
| GET | `/communications/callRecords/getPstnOnlineMeetingDialoutReport(fromDateTime={id},toDateTime={id})` | beta | Application | Application |  | Get-MgBetaCommunicationCallRecordPstnOnlineMeetingDialoutReport |
| GET | `/communications/callRecords/getSmsLog(fromDateTime={id},toDateTime={id})` | beta | Application | Application |  | Get-MgBetaCommunicationCallRecordSmLog |
| GET | `/subscriptions` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [call](https://learn.microsoft.com/graph/api/resources/call?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [directRoutingLogRow](https://learn.microsoft.com/graph/api/resources/callrecords-directroutinglogrow?view=graph-rest-1.0)
- [participant](https://learn.microsoft.com/graph/api/resources/callrecords-participant?view=graph-rest-1.0)
- [pstnBlockedUsersLogRow](https://learn.microsoft.com/graph/api/resources/callrecords-pstnblockeduserslogrow?view=graph-rest-1.0)
- [pstnCallLogRow](https://learn.microsoft.com/graph/api/resources/callrecords-pstncalllogrow?view=graph-rest-1.0)
- [pstnOnlineMeetingDialoutReport](https://learn.microsoft.com/graph/api/resources/callrecords-pstnonlinemeetingdialoutreport?view=graph-rest-1.0)
- [segment](https://learn.microsoft.com/graph/api/resources/callrecords-segment?view=graph-rest-1.0)
- [session](https://learn.microsoft.com/graph/api/resources/callrecords-session?view=graph-rest-1.0)
- [smsLogRow](https://learn.microsoft.com/graph/api/resources/callrecords-smslogrow?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
