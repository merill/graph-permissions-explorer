# Reports.Read.All

> Allows an app to read all service usage reports on behalf of the signed-in user.  Services that provide usage reports include Office 365 and Azure Active Directory.

Source: https://graphpermissions.merill.net/permission/Reports.Read.All.html
Last changed: 2026-12-19 (3 APIs added, 3 removed)
Data checked: 2026-12-21

## Permission types

### Application

- Display name: Read all usage reports
- Description: Allows an app to read all service usage reports without a signed-in user.  Services that provide usage reports include Office 365 and Azure Active Directory.
- ID: 230c1aed-a721-4c5d-9cb4-a90514e508ef
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all usage reports
- Description: Allows an app to read all service usage reports on behalf of the signed-in user.  Services that provide usage reports include Office 365 and Azure Active Directory.
- ID: 02e97553-ed7b-43d0-ab3c-f8bace0d040c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (220)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/admin/catalog/packages/{id}/agentUsage` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/admin/catalog/packages/agentUsage` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/reports/getmicrosoft365copilotemissions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/reports/getmicrosoft365copilotusageuserdetail(period={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/reports/getmicrosoft365copilotusageuserdetailbydate(date={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/reports/getmicrosoft365copilotusercountsummary(period={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/reports/getmicrosoft365copilotusercounttrend(period={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/reports/getmicrosoftcopilotchatusageuserdetail(period={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/reports/getmicrosoftcopilotchatusageuserdetailbydate(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/reports/getmicrosoftcopilotchatusercountsummary(period={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/reports/getmicrosoftcopilotchatusercounttrend(period={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/print/reports/dailyPrintUsageByPrinter` | beta | Delegated | Delegated |  |  |
| GET | `/print/reports/dailyPrintUsageByPrinter/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/print/reports/dailyPrintUsageByUser` | beta | Delegated | Delegated |  |  |
| GET | `/print/reports/dailyPrintUsageByUser/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/print/reports/getGroupArchivedPrintJobs(groupId='{id}',startDateTime='{id}',endDateTime='{id}')` | beta | Delegated | Delegated |  |  |
| GET | `/print/reports/getPrinterArchivedPrintJobs(printerId='{id}',startDateTime='{id}',endDateTime='{id}')` | beta | Delegated | Delegated |  |  |
| GET | `/print/reports/getUserArchivedPrintJobs(userId='{id}',startDateTime='{id}',endDateTime='{id}')` | beta | Delegated | Delegated |  |  |
| GET | `/print/reports/monthlyPrintUsageByPrinter` | beta | Delegated | Delegated |  |  |
| GET | `/print/reports/monthlyPrintUsageByPrinter/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/print/reports/monthlyPrintUsageByUser` | beta | Delegated | Delegated |  |  |
| GET | `/print/reports/monthlyPrintUsageByUser/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/reports/applicationSignInDetailedSummary` | beta | Delegated | Delegated |  | Get-MgBetaReportApplicationSignInDetailedSummary |
| GET | `/reports/applicationSignInDetailedSummary/{id}` | beta | Delegated | Delegated |  | Get-MgBetaReportApplicationSignInDetailedSummary |
| GET | `/reports/azureADPremiumLicenseInsight` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportAzureAdPremiumLicenseInsight |
| GET | `/reports/conditionalaccess/getconditionalaccessagenticimpactsummary` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/conditionalaccess/getconditionalaccessperpolicyimpactsummary` | beta | Application, Delegated |  | AuditLog.Read.All (Application) |  |
| GET | `/reports/credentialUserRegistrationDetails` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportCredentialUserRegistrationDetail |
| GET | `/reports/dailyPrintUsageByPrinter` | v1.0, beta | Delegated | Delegated |  | Get-MgReportDailyPrintUsageByPrinter, Get-MgBetaReportDailyPrintUsageByPrinter |
| GET | `/reports/dailyPrintUsageByPrinter/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgReportDailyPrintUsageByPrinter, Get-MgBetaReportDailyPrintUsageByPrinter |
| GET | `/reports/dailyPrintUsageByUser` | v1.0, beta | Delegated | Delegated |  | Get-MgReportDailyPrintUsageByUser, Get-MgBetaReportDailyPrintUsageByUser |
| GET | `/reports/dailyPrintUsageByUser/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgReportDailyPrintUsageByUser, Get-MgBetaReportDailyPrintUsageByUser |
| GET | `/reports/enforcementNotices` | beta | Delegated | Delegated |  |  |
| GET | `/reports/getapiquota(period={id},servicearea={id},appid={id})` | beta | Delegated | Delegated |  |  |
| GET | `/reports/getApiUsage(period={id},serviceArea={id},appId={id})` | beta | Delegated | Delegated |  | Get-MgBetaReportApiUsage |
| GET | `/reports/getazureadapplicationsigninsummary(period={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportAzureAdApplicationSignInSummary |
| GET | `/reports/getBrowserDistributionUserCounts(period='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportBrowserDistributionUserCount |
| GET | `/reports/getBrowserUserCounts(period='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportBrowserUserCount |
| GET | `/reports/getBrowserUserDetail(period='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportBrowserUserDetail |
| GET | `/reports/getClipchampActivityUserCounts(period='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/getClipchampActivityUserCountsTrend(period='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/getClipchampActivityUserDetail(period='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/getCredentialUsageSummary(period='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportCredentialUsageSummary |
| GET | `/reports/getCredentialUserRegistrationCount` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportCredentialUserRegistrationCount |
| GET | `/reports/getEmailActivityCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportEmailActivityCount, Get-MgBetaReportEmailActivityCount |
| GET | `/reports/getEmailActivityUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportEmailActivityUserCount, Get-MgBetaReportEmailActivityUserCount |
| GET | `/reports/getEmailActivityUserDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportEmailActivityUserDetail, Get-MgBetaReportEmailActivityUserDetail |
| GET | `/reports/getEmailActivityUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportEmailActivityUserDetail, Get-MgBetaReportEmailActivityUserDetail |
| GET | `/reports/getEmailAppUsageAppsUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportEmailAppUsageAppUserCount, Get-MgBetaReportEmailAppUsageAppUserCount |
| GET | `/reports/getEmailAppUsageUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportEmailAppUsageUserCount, Get-MgBetaReportEmailAppUsageUserCount |
| GET | `/reports/getEmailAppUsageUserDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportEmailAppUsageUserDetail, Get-MgBetaReportEmailAppUsageUserDetail |
| GET | `/reports/getEmailAppUsageUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportEmailAppUsageUserDetail, Get-MgBetaReportEmailAppUsageUserDetail |
| GET | `/reports/getEmailAppUsageVersionsUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportEmailAppUsageVersionUserCount, Get-MgBetaReportEmailAppUsageVersionUserCount |
| GET | `/reports/getFormsUserActivityCounts(period='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportFormUserActivityCount |
| GET | `/reports/getFormsUserActivityUserDetail(period='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportFormUserActivityUserDetail |
| GET | `/reports/getgrouparchivedprintjobs` | beta | Delegated | Delegated |  |  |
| GET | `/reports/getGroupArchivedPrintJobs(groupId='{id}',startDateTime='{id}',endDateTime='{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgReportGroupArchivedPrintJob, Get-MgBetaReportGroupArchivedPrintJob |
| GET | `/reports/getM365AppPlatformUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportM365AppPlatformUserCount, Get-MgBetaReportM365AppPlatformUserCount |
| GET | `/reports/getM365AppUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportM365AppUserCount, Get-MgBetaReportM365AppUserCount |
| GET | `/reports/getM365AppUserDetail(date='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportM365AppUserDetail, Get-MgBetaReportM365AppUserDetail |
| GET | `/reports/getM365AppUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportM365AppUserDetail, Get-MgBetaReportM365AppUserDetail |
| GET | `/reports/getMailboxUsageDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportMailboxUsageDetail, Get-MgBetaReportMailboxUsageDetail |
| GET | `/reports/getMailboxUsageMailboxCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportMailboxUsageMailboxCount, Get-MgBetaReportMailboxUsageMailboxCount |
| GET | `/reports/getMailboxUsageQuotaStatusMailboxCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportMailboxUsageQuotaStatusMailboxCount, Get-MgBetaReportMailboxUsageQuotaStatusMailboxCount |
| GET | `/reports/getMailboxUsageStorage(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportMailboxUsageStorage, Get-MgBetaReportMailboxUsageStorage |
| GET | `/reports/getMicrosoft365CopilotUsageUserDetail(period='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportMicrosoft365CopilotUsageUserDetail |
| GET | `/reports/getMicrosoft365CopilotUserCountSummary(period='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportMicrosoft365CopilotUserCountSummary |
| GET | `/reports/getMicrosoft365CopilotUserCountTrend(period='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportMicrosoft365CopilotUserCountTrend |
| GET | `/reports/getmicrosoft365emissions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/getOffice365ActivationCounts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365ActivationCount, Get-MgBetaReportOffice365ActivationCount |
| GET | `/reports/getOffice365ActivationsUserCounts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365ActivationUserCount, Get-MgBetaReportOffice365ActivationUserCount |
| GET | `/reports/getOffice365ActivationsUserDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365ActivationUserDetail, Get-MgBetaReportOffice365ActivationUserDetail |
| GET | `/reports/getOffice365ActiveUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365ActiveUserCount, Get-MgBetaReportOffice365ActiveUserCount |
| GET | `/reports/getOffice365ActiveUserDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365ActiveUserDetail, Get-MgBetaReportOffice365ActiveUserDetail |
| GET | `/reports/getOffice365ActiveUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365ActiveUserDetail, Get-MgBetaReportOffice365ActiveUserDetail |
| GET | `/reports/getOffice365GroupsActivityCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365GroupActivityCount, Get-MgBetaReportOffice365GroupActivityCount |
| GET | `/reports/getOffice365GroupsActivityDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365GroupActivityDetail, Get-MgBetaReportOffice365GroupActivityDetail |
| GET | `/reports/getOffice365GroupsActivityDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365GroupActivityDetail, Get-MgBetaReportOffice365GroupActivityDetail |
| GET | `/reports/getOffice365GroupsActivityFileCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365GroupActivityFileCount, Get-MgBetaReportOffice365GroupActivityFileCount |
| GET | `/reports/getOffice365GroupsActivityGroupCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365GroupActivityGroupCount, Get-MgBetaReportOffice365GroupActivityGroupCount |
| GET | `/reports/getOffice365GroupsActivityStorage(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365GroupActivityStorage, Get-MgBetaReportOffice365GroupActivityStorage |
| GET | `/reports/getOffice365ServicesUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOffice365ServiceUserCount, Get-MgBetaReportOffice365ServiceUserCount |
| GET | `/reports/getOneDriveActivityFileCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOneDriveActivityFileCount, Get-MgBetaReportOneDriveActivityFileCount |
| GET | `/reports/getOneDriveActivityUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOneDriveActivityUserCount, Get-MgBetaReportOneDriveActivityUserCount |
| GET | `/reports/getOneDriveActivityUserDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOneDriveActivityUserDetail, Get-MgBetaReportOneDriveActivityUserDetail |
| GET | `/reports/getOneDriveActivityUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOneDriveActivityUserDetail, Get-MgBetaReportOneDriveActivityUserDetail |
| GET | `/reports/getOneDriveUsageAccountCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOneDriveUsageAccountCount, Get-MgBetaReportOneDriveUsageAccountCount |
| GET | `/reports/getOneDriveUsageAccountDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOneDriveUsageAccountDetail, Get-MgBetaReportOneDriveUsageAccountDetail |
| GET | `/reports/getOneDriveUsageAccountDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOneDriveUsageAccountDetail, Get-MgBetaReportOneDriveUsageAccountDetail |
| GET | `/reports/getOneDriveUsageFileCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOneDriveUsageFileCount, Get-MgBetaReportOneDriveUsageFileCount |
| GET | `/reports/getOneDriveUsageStorage(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportOneDriveUsageStorage, Get-MgBetaReportOneDriveUsageStorage |
| GET | `/reports/getprinterarchivedprintjobs` | beta | Delegated | Delegated |  |  |
| GET | `/reports/getPrinterArchivedPrintJobs(printerId='{id}',startDateTime='{id}',endDateTime='{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgReportPrinterArchivedPrintJob, Get-MgBetaReportPrinterArchivedPrintJob |
| GET | `/reports/getrelyingpartydetailedsummary` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/getRelyingPartyDetailedSummary(period='parameterValue')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportRelyingPartyDetailedSummary, Get-MgBetaReportRelyingPartyDetailedSummary |
| GET | `/reports/getSharePointActivityFileCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSharePointActivityFileCount, Get-MgBetaReportSharePointActivityFileCount |
| GET | `/reports/getSharePointActivityPages(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSharePointActivityPage, Get-MgBetaReportSharePointActivityPage |
| GET | `/reports/getSharePointActivityUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSharePointActivityUserCount, Get-MgBetaReportSharePointActivityUserCount |
| GET | `/reports/getSharePointActivityUserDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSharePointActivityUserDetail, Get-MgBetaReportSharePointActivityUserDetail |
| GET | `/reports/getSharePointActivityUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSharePointActivityUserDetail, Get-MgBetaReportSharePointActivityUserDetail |
| GET | `/reports/getSharePointApiUsage(date={id},appId='{id}',reportType='{id}')` | beta | Delegated | Delegated |  | Get-MgBetaReportSharePointApiUsage |
| GET | `/reports/getSharePointApiUsage(date={id},appId='{id}')` | beta | Delegated | Delegated |  | Get-MgBetaReportSharePointApiUsage |
| GET | `/reports/getSharePointApiUsage(date={id},reportType='{id}')` | beta | Delegated | Delegated |  | Get-MgBetaReportSharePointApiUsage |
| GET | `/reports/getSharePointApiUsage(date={id})` | beta | Delegated | Delegated |  | Get-MgBetaReportSharePointApiUsage |
| GET | `/reports/getSharePointApiUsage(period='{id}',appId='{id}',reportType='{id}')` | beta | Delegated | Delegated |  | Get-MgBetaReportSharePointApiUsage |
| GET | `/reports/getSharePointApiUsage(period='{id}',appId='{id}')` | beta | Delegated | Delegated |  | Get-MgBetaReportSharePointApiUsage |
| GET | `/reports/getSharePointApiUsage(period='{id}',reportType='{id}')` | beta | Delegated | Delegated |  | Get-MgBetaReportSharePointApiUsage |
| GET | `/reports/getSharePointApiUsage(period='{id}')` | beta | Delegated | Delegated |  | Get-MgBetaReportSharePointApiUsage |
| GET | `/reports/getSharePointApiUsage(period='{id}')?$format={id}` | beta | Delegated | Delegated |  | Get-MgBetaReportSharePointApiUsage |
| GET | `/reports/getsharepointdetailedusagemetrics(startdatetime={id},enddatetime={id},appid={id},reporttype={id})` | beta | Delegated | Delegated |  |  |
| GET | `/reports/getSharePointSiteUsageDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSharePointSiteUsageDetail, Get-MgBetaReportSharePointSiteUsageDetail |
| GET | `/reports/getSharePointSiteUsageDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSharePointSiteUsageDetail, Get-MgBetaReportSharePointSiteUsageDetail |
| GET | `/reports/getSharePointSiteUsageFileCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSharePointSiteUsageFileCount, Get-MgBetaReportSharePointSiteUsageFileCount |
| GET | `/reports/getSharePointSiteUsagePages(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSharePointSiteUsagePage, Get-MgBetaReportSharePointSiteUsagePage |
| GET | `/reports/getSharePointSiteUsageSiteCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSharePointSiteUsageSiteCount, Get-MgBetaReportSharePointSiteUsageSiteCount |
| GET | `/reports/getSharePointSiteUsageStorage(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSharePointSiteUsageStorage, Get-MgBetaReportSharePointSiteUsageStorage |
| GET | `/reports/getSkypeForBusinessActivityCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessActivityCount, Get-MgBetaReportSkypeForBusinessActivityCount |
| GET | `/reports/getSkypeForBusinessActivityUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessActivityUserCount, Get-MgBetaReportSkypeForBusinessActivityUserCount |
| GET | `/reports/getSkypeForBusinessActivityUserDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessActivityUserDetail, Get-MgBetaReportSkypeForBusinessActivityUserDetail |
| GET | `/reports/getSkypeForBusinessActivityUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessActivityUserDetail, Get-MgBetaReportSkypeForBusinessActivityUserDetail |
| GET | `/reports/getSkypeForBusinessDeviceUsageDistributionUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessDeviceUsageDistributionUserCount, Get-MgBetaReportSkypeForBusinessDeviceUsageDistributionUserCount |
| GET | `/reports/getSkypeForBusinessDeviceUsageUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessDeviceUsageUserCount, Get-MgBetaReportSkypeForBusinessDeviceUsageUserCount |
| GET | `/reports/getSkypeForBusinessDeviceUsageUserDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessDeviceUsageUserDetail, Get-MgBetaReportSkypeForBusinessDeviceUsageUserDetail |
| GET | `/reports/getSkypeForBusinessDeviceUsageUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessDeviceUsageUserDetail, Get-MgBetaReportSkypeForBusinessDeviceUsageUserDetail |
| GET | `/reports/getSkypeForBusinessOrganizerActivityCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessOrganizerActivityCount, Get-MgBetaReportSkypeForBusinessOrganizerActivityCount |
| GET | `/reports/getSkypeForBusinessOrganizerActivityMinuteCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessOrganizerActivityMinuteCount, Get-MgBetaReportSkypeForBusinessOrganizerActivityMinuteCount |
| GET | `/reports/getSkypeForBusinessOrganizerActivityUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessOrganizerActivityUserCount, Get-MgBetaReportSkypeForBusinessOrganizerActivityUserCount |
| GET | `/reports/getSkypeForBusinessParticipantActivityCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessParticipantActivityCount, Get-MgBetaReportSkypeForBusinessParticipantActivityCount |
| GET | `/reports/getSkypeForBusinessParticipantActivityMinuteCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessParticipantActivityMinuteCount, Get-MgBetaReportSkypeForBusinessParticipantActivityMinuteCount |
| GET | `/reports/getSkypeForBusinessParticipantActivityUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessParticipantActivityUserCount, Get-MgBetaReportSkypeForBusinessParticipantActivityUserCount |
| GET | `/reports/getSkypeForBusinessPeerToPeerActivityCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessPeerToPeerActivityCount, Get-MgBetaReportSkypeForBusinessPeerToPeerActivityCount |
| GET | `/reports/getSkypeForBusinessPeerToPeerActivityMinuteCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessPeerToPeerActivityMinuteCount, Get-MgBetaReportSkypeForBusinessPeerToPeerActivityMinuteCount |
| GET | `/reports/getSkypeForBusinessPeerToPeerActivityUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSkypeForBusinessPeerToPeerActivityUserCount, Get-MgBetaReportSkypeForBusinessPeerToPeerActivityUserCount |
| GET | `/reports/getTeamsDeviceUsageDistributionTotalUserCounts(period='D7')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportTeamDeviceUsageDistributionTotalUserCount |
| GET | `/reports/getTeamsDeviceUsageDistributionUserCounts(period='{id}')` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgReportTeamDeviceUsageDistributionUserCount |
| GET | `/reports/getTeamsDeviceUsageDistributionUserCounts(period='D7')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportTeamDeviceUsageDistributionUserCount |
| GET | `/reports/getTeamsDeviceUsageTotalUserCounts(period='D7')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportTeamDeviceUsageTotalUserCount |
| GET | `/reports/getTeamsDeviceUsageUserCounts(period='{id}')` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgReportTeamDeviceUsageUserCount |
| GET | `/reports/getTeamsDeviceUsageUserCounts(period='D7')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportTeamDeviceUsageUserCount |
| GET | `/reports/getTeamsDeviceUsageUserDetail(date='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportTeamDeviceUsageUserDetail, Get-MgBetaReportTeamDeviceUsageUserDetail |
| GET | `/reports/getTeamsDeviceUsageUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportTeamDeviceUsageUserDetail, Get-MgBetaReportTeamDeviceUsageUserDetail |
| GET | `/reports/getTeamsTeamActivityCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportTeamActivityCount, Get-MgBetaReportTeamActivityCount |
| GET | `/reports/getTeamsTeamActivityDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportTeamActivityDetail, Get-MgBetaReportTeamActivityDetail |
| GET | `/reports/getTeamsTeamActivityDistributionCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportTeamActivityDistributionCount, Get-MgBetaReportTeamActivityDistributionCount |
| GET | `/reports/getTeamsTeamCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportTeamCount, Get-MgBetaReportTeamCount |
| GET | `/reports/getTeamsUserActivityCounts(period='{id}')` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgReportTeamUserActivityCount |
| GET | `/reports/getTeamsUserActivityCounts(period='D7')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportTeamUserActivityCount |
| GET | `/reports/getTeamsUserActivityDistributionTotalUserCounts(period='D7')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportTeamUserActivityDistributionTotalUserCount |
| GET | `/reports/getTeamsUserActivityDistributionUserCounts(period='D7')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportTeamUserActivityDistributionUserCount |
| GET | `/reports/getTeamsUserActivityTotalCounts(period='D7')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportTeamUserActivityTotalCount |
| GET | `/reports/getTeamsUserActivityTotalDistributionCounts(period='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportTeamUserActivityTotalDistributionCount |
| GET | `/reports/getTeamsUserActivityTotalUserCounts(period='D7')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportTeamUserActivityTotalUserCount |
| GET | `/reports/getTeamsUserActivityUserCounts(period='{id}')` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgReportTeamUserActivityUserCount |
| GET | `/reports/getTeamsUserActivityUserCounts(period='D7')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportTeamUserActivityUserCount |
| GET | `/reports/getTeamsUserActivityUserDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportTeamUserActivityUserDetail, Get-MgBetaReportTeamUserActivityUserDetail |
| GET | `/reports/getTeamsUserActivityUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportTeamUserActivityUserDetail, Get-MgBetaReportTeamUserActivityUserDetail |
| GET | `/reports/getuserarchivedprintjobs` | beta | Delegated | Delegated |  |  |
| GET | `/reports/getUserArchivedPrintJobs(userId='{id}',startDateTime='{id}',endDateTime='{id}')` | v1.0, beta | Delegated | Delegated |  | Get-MgReportUserArchivedPrintJob, Get-MgBetaReportUserArchivedPrintJob |
| GET | `/reports/getYammerActivityCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerActivityCount, Get-MgBetaReportYammerActivityCount |
| GET | `/reports/getYammerActivityUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerActivityUserCount, Get-MgBetaReportYammerActivityUserCount |
| GET | `/reports/getYammerActivityUserDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerActivityUserDetail, Get-MgBetaReportYammerActivityUserDetail |
| GET | `/reports/getYammerActivityUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerActivityUserDetail, Get-MgBetaReportYammerActivityUserDetail |
| GET | `/reports/getYammerDeviceUsageDistributionUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerDeviceUsageDistributionUserCount, Get-MgBetaReportYammerDeviceUsageDistributionUserCount |
| GET | `/reports/getYammerDeviceUsageUserCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerDeviceUsageUserCount, Get-MgBetaReportYammerDeviceUsageUserCount |
| GET | `/reports/getYammerDeviceUsageUserDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerDeviceUsageUserDetail, Get-MgBetaReportYammerDeviceUsageUserDetail |
| GET | `/reports/getYammerDeviceUsageUserDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerDeviceUsageUserDetail, Get-MgBetaReportYammerDeviceUsageUserDetail |
| GET | `/reports/getYammerGroupsActivityCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerGroupActivityCount, Get-MgBetaReportYammerGroupActivityCount |
| GET | `/reports/getYammerGroupsActivityDetail(date={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerGroupActivityDetail, Get-MgBetaReportYammerGroupActivityDetail |
| GET | `/reports/getYammerGroupsActivityDetail(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerGroupActivityDetail, Get-MgBetaReportYammerGroupActivityDetail |
| GET | `/reports/getYammerGroupsActivityGroupCounts(period='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportYammerGroupActivityGroupCount, Get-MgBetaReportYammerGroupActivityGroupCount |
| GET | `/reports/identityAnalytics/groups` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportIdentityAnalyticGroup |
| GET | `/reports/identityAnalytics/groups/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportIdentityAnalyticGroup |
| GET | `/reports/identityanalytics/serviceprincipals` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/identityanalytics/serviceprincipals/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/microsoftAppsFileStorageContainerUsageSummary` | beta | Delegated | Delegated |  | Get-MgBetaReportMicrosoftAppFileStorageContainerUsageSummary |
| GET | `/reports/monthlyPrintUsageByPrinter` | v1.0, beta | Delegated | Delegated |  | Get-MgReportMonthlyPrintUsageByPrinter, Get-MgBetaReportMonthlyPrintUsageByPrinter |
| GET | `/reports/monthlyPrintUsageByPrinter/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgReportMonthlyPrintUsageByPrinter, Get-MgBetaReportMonthlyPrintUsageByPrinter |
| GET | `/reports/monthlyPrintUsageByUser` | v1.0, beta | Delegated | Delegated |  | Get-MgReportMonthlyPrintUsageByUser, Get-MgBetaReportMonthlyPrintUsageByUser |
| GET | `/reports/monthlyPrintUsageByUser/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgReportMonthlyPrintUsageByUser, Get-MgBetaReportMonthlyPrintUsageByUser |
| GET | `/reports/resourcePolicy/applicationComplianceTrend` | beta | Application, Delegated |  |  |  |
| GET | `/reports/resourcePolicy/complianceReports` | beta | Application, Delegated |  |  |  |
| GET | `/reports/resourcePolicy/impactedApplications` | beta | Application, Delegated |  |  |  |
| GET | `/reports/resourcePolicy/nonCompliantPolicies` | beta | Application, Delegated |  |  |  |
| GET | `/reports/resourcePolicy/policyComplianceTrend` | beta | Application, Delegated |  |  |  |
| GET | `/reports/serviceActivity/getMetricsForAgentIdAutonomousSignInFailure(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForAgentIdAutonomousSignInSuccess(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForAgentIdInteractiveSignInFailure(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForAgentIdInteractiveSignInSuccess(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForConditionalAccessBlockedSignIn(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForConditionalAccessCompliantDevicesSignInSuccess` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForConditionalAccessCompliantDevicesSignInSuccess(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForConditionalAccessManagedDevicesSignInSuccess` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForConditionalAccessManagedDevicesSignInSuccess(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForDynamicMembershipChangeBacklog(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForDynamicMembershipChangesApplied(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForDynamicMembershipChangesEvaluated(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForMfaSignInFailure` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForMfaSignInFailure(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForMfaSignInSuccess` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForMfaSignInSuccess(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessInternetAppPolicyAllowedApps(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessInternetAppPolicyAllowedUsers(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessInternetAppPolicyBlockedApps(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessInternetAppPolicyBlockedUsers(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessPrivateAppsAllowedByConnector(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessPrivateAppsBlockedByConnector(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessPrivateAppUsersAllowedByConnector(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessPrivateAppUsersBlockedByConnector(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessRemoteNetworkBranchesAlive(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessRemoteNetworkBranchesBGPConnected(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessRemoteNetworkBranchesBGPDisconnected(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessRemoteNetworkBranchesTunnelConnected(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForNetworkAccessRemoteNetworkBranchesTunnelDisconnected(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForSamlSignInSuccess` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMetricsForSamlSignInSuccess(inclusiveIntervalStartDateTime={id},exclusiveIntervalEndDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/sla/azureADAuthentication` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportSlaAzureAdAuthentication |
| GET | `/reports/userCredentialUsageDetails` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserCredentialUsageDetail |
| GET | `/tenantRelationships/managedTenants/credentialUserRegistrationsSummaries` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantCredentialUserRegistrationSummary |
| GET | `/tenantRelationships/managedTenants/credentialUserRegistrationsSummaries/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantCredentialUserRegistrationSummary |
| GET | `reports/getAzureADApplicationSignInSummary(period='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [applicationSignInDetailedSummary](https://learn.microsoft.com/graph/api/resources/applicationsignindetailedsummary?view=graph-rest-1.0)
- [applicationSignInSummary](https://learn.microsoft.com/graph/api/resources/applicationsigninsummary?view=graph-rest-1.0)
- [archivedPrintJob](https://learn.microsoft.com/graph/api/resources/archivedprintjob?view=graph-rest-1.0)
- [azureADAuthentication](https://learn.microsoft.com/graph/api/resources/azureadauthentication?view=graph-rest-1.0)
- [azureADPremiumLicenseInsight](https://learn.microsoft.com/graph/api/resources/azureadpremiumlicenseinsight?view=graph-rest-1.0)
- [credentialUsageSummary](https://learn.microsoft.com/graph/api/resources/credentialusagesummary?view=graph-rest-1.0)
- [credentialUserRegistrationCount](https://learn.microsoft.com/graph/api/resources/credentialuserregistrationcount?view=graph-rest-1.0)
- [credentialUserRegistrationDetails](https://learn.microsoft.com/graph/api/resources/credentialuserregistrationdetails?view=graph-rest-1.0)
- [groupAnalytics](https://learn.microsoft.com/graph/api/resources/groupanalytics?view=graph-rest-1.0)
- [identityAnalyticsRoot](https://learn.microsoft.com/graph/api/resources/identityanalyticsroot?view=graph-rest-1.0)
- [credentialUserRegistrationsSummary](https://learn.microsoft.com/graph/api/resources/managedtenants-credentialuserregistrationssummary?view=graph-rest-1.0)
- [microsoftAppsFileStorageContainerUsage](https://learn.microsoft.com/graph/api/resources/microsoftappsfilestoragecontainerusage?view=graph-rest-1.0)
- [office365ActiveUserCounts](https://learn.microsoft.com/graph/api/resources/office365activeusercounts?view=graph-rest-1.0)
- [office365ActiveUserDetail](https://learn.microsoft.com/graph/api/resources/office365activeuserdetail?view=graph-rest-1.0)
- [office365GroupsActivityCounts](https://learn.microsoft.com/graph/api/resources/office365groupsactivitycounts?view=graph-rest-1.0)
- [office365GroupsActivityDetail](https://learn.microsoft.com/graph/api/resources/office365groupsactivitydetail?view=graph-rest-1.0)
- [office365GroupsActivityFileCounts](https://learn.microsoft.com/graph/api/resources/office365groupsactivityfilecounts?view=graph-rest-1.0)
- [office365GroupsActivityGroupCounts](https://learn.microsoft.com/graph/api/resources/office365groupsactivitygroupcounts?view=graph-rest-1.0)
- [office365GroupsActivityStorage](https://learn.microsoft.com/graph/api/resources/office365groupsactivitystorage?view=graph-rest-1.0)
- [office365ServicesUserCounts](https://learn.microsoft.com/graph/api/resources/office365servicesusercounts?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printUsageByPrinter](https://learn.microsoft.com/graph/api/resources/printusagebyprinter?view=graph-rest-1.0)
- [printUsageByUser](https://learn.microsoft.com/graph/api/resources/printusagebyuser?view=graph-rest-1.0)
- [relyingPartyDetailedSummary](https://learn.microsoft.com/graph/api/resources/relyingpartydetailedsummary?view=graph-rest-1.0)
- [report](https://learn.microsoft.com/graph/api/resources/report?view=graph-rest-1.0)
- [reportRoot](https://learn.microsoft.com/graph/api/resources/reportroot?view=graph-rest-1.0)
- [serviceActivityValueMetric](https://learn.microsoft.com/graph/api/resources/serviceactivityvaluemetric?view=graph-rest-1.0)
- [sharePointApiUsageDataPoint](https://learn.microsoft.com/graph/api/resources/sharepointapiusagedatapoint?view=graph-rest-1.0)
- [userCredentialUsageDetails](https://learn.microsoft.com/graph/api/resources/usercredentialusagedetails?view=graph-rest-1.0)
- [userRegistrationDetails](https://learn.microsoft.com/graph/api/resources/userregistrationdetails?view=graph-rest-1.0)
