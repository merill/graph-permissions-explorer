# CallRecord-PstnCalls.Read.All

> Allows the app to read all PSTN and direct routing call log data without a signed-in user.

Source: https://graphpermissions.merill.net/permission/CallRecord-PstnCalls.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read PSTN and direct routing call log data
- Description: Allows the app to read all PSTN and direct routing call log data without a signed-in user.
- ID: a2611786-80b3-417e-adaa-707d4261a5f0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## Notes

The *CallRecord-PstnCalls.Read.All* permission grants an application access to [PSTN (calling plans)](https://docs.microsoft.com/graph/api/callrecords-callrecord-getpstncalls) and direct routing call logs. This includes potentially sensitive information about users as well as calls to and from external phone numbers.

> [!IMPORTANT]
>
> - Discretion should be used when granting these permissions to applications. Call records can provide insights into the operation of your business, and so can be a target for malicious actors. Only grant these permissions to applications you trust to meet your data protection requirements.
> - Make sure that you are compliant with the laws and regulations in your area regarding data protection and confidentiality of communications. Please see the [Terms of Use](https://docs.microsoft.com/legal/microsoft-apis/terms-of-use) and consult with your legal counsel for more information.

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/communications/callrecords/getdirectroutingcalls` | v1.0, beta | Application | Application |  |  |
| GET | `/communications/callrecords/getpstnblockeduserslog(fromdatetime={id},todatetime={id})` | v1.0, beta | Application | Application |  | Get-MgBetaCommunicationCallRecordPstnBlockedUserLog |
| GET | `/communications/callrecords/getpstncalls` | v1.0, beta | Application | Application |  |  |
| GET | `/communications/callrecords/getpstnonlinemeetingdialoutreport(fromdatetime={id},todatetime={id})` | v1.0, beta | Application | Application |  | Get-MgBetaCommunicationCallRecordPstnOnlineMeetingDialoutReport |
| GET | `/communications/callrecords/getsmslog(fromdatetime={id},todatetime={id})` | v1.0, beta | Application | Application |  | Get-MgBetaCommunicationCallRecordSmLog |
