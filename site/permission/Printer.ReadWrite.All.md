# Printer.ReadWrite.All

> Allows the application to read and update printers on behalf of the signed-in user. Does not allow creating (registering) or deleting (unregistering) printers.

Source: https://graphpermissions.merill.net/permission/Printer.ReadWrite.All.html
Data checked: 2026-12-31

## Permission types

### Application

- Display name: Read and update printers
- Description: Allows the application to read and update printers without a signed-in user. Does not allow creating (registering) or deleting (unregistering) printers.
- ID: f5b3f73d-6247-44df-a74c-866173fddab0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and update printers
- Description: Allows the application to read and update printers on behalf of the signed-in user. Does not allow creating (registering) or deleting (unregistering) printers.
- ID: 89f66824-725f-4b8f-928e-e1c5258dc565
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (23)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/operations/{id}` | v1.0, beta | Delegated |  | Printer.Create (Delegated) | Get-MgBetaPrintOperation, Get-MgPrintOperation |
| GET | `/print/printers` | v1.0, beta | Delegated |  | Printer.Read.All (Delegated) | Get-MgPrintPrinter, Get-MgBetaPrintPrinter |
| GET | `/print/printers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPrintPrinter, Get-MgBetaPrintPrinter |
| PATCH | `/print/printers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaPrintPrinter, Update-MgPrintPrinter |
| GET | `/print/printers/{id}/getCapabilities` | beta | Delegated |  | Printer.Read.All (Delegated) | Get-MgBetaPrintPrinterCapability |
| POST | `/print/printers/{id}/restoreFactoryDefaults` | v1.0, beta | Delegated | Delegated |  | Restore-MgBetaPrintPrinterFactoryDefault, Restore-MgPrintPrinterFactoryDefault |
| GET | `/print/printers/{id}/taskTriggers` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaPrintPrinterTaskTrigger, Get-MgPrintPrinterTaskTrigger |
| POST | `/print/printers/{id}/taskTriggers` | v1.0, beta | Delegated | Delegated |  | New-MgBetaPrintPrinterTaskTrigger, New-MgPrintPrinterTaskTrigger |
| GET | `/print/printers/{id}/taskTriggers/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaPrintPrinterTaskTrigger, Get-MgPrintPrinterTaskTrigger |
| DELETE | `/print/printers/{id}/taskTriggers/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaPrintPrinterTaskTrigger, Remove-MgPrintPrinterTaskTrigger |
| POST | `/print/printers/create` | v1.0, beta | Delegated |  | Printer.Create (Delegated) | New-MgPrintPrinter, New-MgBetaPrintPrinter |
| GET | `/print/services` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintService, Get-MgBetaPrintService |
| GET | `/print/services/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintService, Get-MgPrintService |
| GET | `/print/services/{id}/endpoints` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/services/{id}/endpoints/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/shares/{id}/printer` | v1.0, beta | Application, Delegated |  | Printer.Read.All (Application) | Get-MgPrintSharePrinter, Get-MgBetaPrintSharePrinter |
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
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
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
- [printCertificateSigningRequest](https://learn.microsoft.com/graph/api/resources/printcertificatesigningrequest?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printerCreateOperation](https://learn.microsoft.com/graph/api/resources/printercreateoperation?view=graph-rest-1.0)
- [printerDefaults](https://learn.microsoft.com/graph/api/resources/printerdefaults?view=graph-rest-1.0)
- [printerLocation](https://learn.microsoft.com/graph/api/resources/printerlocation?view=graph-rest-1.0)
- [printerStatus](https://learn.microsoft.com/graph/api/resources/printerstatus?view=graph-rest-1.0)
- [printOperation](https://learn.microsoft.com/graph/api/resources/printoperation?view=graph-rest-1.0)
- [printService](https://learn.microsoft.com/graph/api/resources/printservice?view=graph-rest-1.0)
- [printServiceEndpoint](https://learn.microsoft.com/graph/api/resources/printserviceendpoint?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [printTaskTrigger](https://learn.microsoft.com/graph/api/resources/printtasktrigger?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [pullPrintPrinterCreateOperation](https://learn.microsoft.com/graph/api/resources/pullprintprintercreateoperation?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
