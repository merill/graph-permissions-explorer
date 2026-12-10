# AttackSimulation.Read.All

> Allows the app to read attack simulation and training data for an organization for the signed-in user.

Source: https://graphpermissions.merill.net/permission/AttackSimulation.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read attack simulation data of an organization
- Description: Allows the app to read attack simulation and training data for an organization without a signed-in user.
- ID: 93283d0a-6322-4fa8-966b-8c121624760d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read attack simulation data of an organization
- Description: Allows the app to read attack simulation and training data for an organization for the signed-in user.
- ID: 104a7a4b-ca76-4677-b7e7-2f4bc482f381
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (42)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/reports/getAttackSimulationRepeatOffenders` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportAttackSimulationRepeatOffender |
| GET | `/reports/getAttackSimulationSimulationUserCoverage` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportAttackSimulationUserCoverage |
| GET | `/reports/getAttackSimulationTrainingUserCoverage` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportAttackSimulationTrainingUserCoverage |
| GET | `/reports/security/getAttackSimulationRepeatOffenders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSecurityAttackSimulationRepeatOffender, Get-MgBetaReportSecurityAttackSimulationRepeatOffender |
| GET | `/reports/security/getAttackSimulationSimulationUserCoverage` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSecurityAttackSimulationUserCoverage, Get-MgBetaReportSecurityAttackSimulationUserCoverage |
| GET | `/reports/security/getAttackSimulationTrainingUserCoverage` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportSecurityAttackSimulationTrainingUserCoverage, Get-MgBetaReportSecurityAttackSimulationTrainingUserCoverage |
| GET | `/security/attackSimulation/endUserNotifications` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationEndUserNotification, Get-MgBetaSecurityAttackSimulationEndUserNotification |
| GET | `/security/attackSimulation/endUserNotifications?$filter=sourceeq'tenant'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationEndUserNotification, Get-MgBetaSecurityAttackSimulationEndUserNotification |
| GET | `/security/attacksimulation/endUserNotifications/{id}/endUserNotificationDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/landingPages?$filter=sourceeq'tenant'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationLandingPage, Get-MgBetaSecurityAttackSimulationLandingPage |
| GET | `/security/attackSimulation/landingPages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationLandingPage, Get-MgBetaSecurityAttackSimulationLandingPage |
| GET | `/security/attacksimulation/landingPages/{id}/details` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationLandingPageDetail, Get-MgBetaSecurityAttackSimulationLandingPageDetail |
| GET | `/security/attackSimulation/loginPages?$filter=sourceeq'tenant'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationLoginPage, Get-MgBetaSecurityAttackSimulationLoginPage |
| GET | `/security/attackSimulation/loginPages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationLoginPage, Get-MgBetaSecurityAttackSimulationLoginPage |
| GET | `/security/attackSimulation/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationOperation, Get-MgBetaSecurityAttackSimulationOperation |
| GET | `/security/attackSimulation/payloads?$filter=sourceeq'tenant'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationPayload, Get-MgBetaSecurityAttackSimulationPayload |
| GET | `/security/attackSimulation/payloads/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationPayload, Get-MgBetaSecurityAttackSimulationPayload |
| GET | `/security/attackSimulation/payloads/{id}/detail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/simulationAutomations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationAutomation, Get-MgBetaSecurityAttackSimulationAutomation |
| GET | `/security/attackSimulation/simulationAutomations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationAutomation, Get-MgBetaSecurityAttackSimulationAutomation |
| GET | `/security/attackSimulation/simulationAutomations/{id}/runs` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationAutomationRun, Get-MgBetaSecurityAttackSimulationAutomationRun |
| GET | `/security/attackSimulation/simulations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulation, Get-MgBetaSecurityAttackSimulation |
| GET | `/security/attackSimulation/simulations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulation, Get-MgBetaSecurityAttackSimulation |
| GET | `/security/attackSimulation/simulations/{id}/excludedAccountTarget` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/simulations/{id}/includedAccountTarget` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/simulations/{id}/landingPage` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/simulations/{id}/loginPage` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/simulations/{id}/payload` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/simulations/{id}/report/overview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/simulations/{id}/report/simulationUsers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/trainingCampaigns` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityAttackSimulationTrainingCampaign |
| GET | `/security/attackSimulation/trainingCampaigns/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityAttackSimulationTrainingCampaign |
| GET | `/security/attacksimulation/trainingCampaigns/{id}/endUserNotificationSetting` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attacksimulation/trainingCampaigns/{id}/excludedAccountTarget` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attacksimulation/trainingCampaigns/{id}/includedAccountTarget` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/trainingCampaigns/{id}/report/campaignUsers` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/trainingCampaigns/{id}/report/overview` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attacksimulation/trainingCampaigns/{id}/trainingSetting` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/trainings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationTraining, Get-MgBetaSecurityAttackSimulationTraining |
| GET | `/security/attackSimulation/trainings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationTraining, Get-MgBetaSecurityAttackSimulationTraining |
| GET | `/security/attacksimulation/trainings/{id}/languageDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationTrainingLanguageDetail, Get-MgBetaSecurityAttackSimulationTrainingLanguageDetail |
| GET | `/security/attackSimulation/trainings/{id}/languageDetails/{id}?$filter=localeeq'locale'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAttackSimulationTrainingLanguageDetail, Get-MgBetaSecurityAttackSimulationTrainingLanguageDetail |

## Data it exposes

- [accountTargetContent](https://learn.microsoft.com/graph/api/resources/accounttargetcontent?view=graph-rest-1.0)
- [attackSimulationOperation](https://learn.microsoft.com/graph/api/resources/attacksimulationoperation?view=graph-rest-1.0)
- [attackSimulationRepeatOffender](https://learn.microsoft.com/graph/api/resources/attacksimulationrepeatoffender?view=graph-rest-1.0)
- [attackSimulationSimulationUserCoverage](https://learn.microsoft.com/graph/api/resources/attacksimulationsimulationusercoverage?view=graph-rest-1.0)
- [attackSimulationTrainingUserCoverage](https://learn.microsoft.com/graph/api/resources/attacksimulationtrainingusercoverage?view=graph-rest-1.0)
- [endUserNotification](https://learn.microsoft.com/graph/api/resources/endusernotification?view=graph-rest-1.0)
- [landingPage](https://learn.microsoft.com/graph/api/resources/landingpage?view=graph-rest-1.0)
- [loginPage](https://learn.microsoft.com/graph/api/resources/loginpage?view=graph-rest-1.0)
- [payload](https://learn.microsoft.com/graph/api/resources/payload?view=graph-rest-1.0)
- [payloadDetail](https://learn.microsoft.com/graph/api/resources/payloaddetail?view=graph-rest-1.0)
- [simulation](https://learn.microsoft.com/graph/api/resources/simulation?view=graph-rest-1.0)
- [simulationAutomation](https://learn.microsoft.com/graph/api/resources/simulationautomation?view=graph-rest-1.0)
- [simulationAutomationRun](https://learn.microsoft.com/graph/api/resources/simulationautomationrun?view=graph-rest-1.0)
- [simulationReportOverview](https://learn.microsoft.com/graph/api/resources/simulationreportoverview?view=graph-rest-1.0)
- [training](https://learn.microsoft.com/graph/api/resources/training?view=graph-rest-1.0)
- [trainingCampaign](https://learn.microsoft.com/graph/api/resources/trainingcampaign?view=graph-rest-1.0)
- [trainingCampaignReportOverview](https://learn.microsoft.com/graph/api/resources/trainingcampaignreportoverview?view=graph-rest-1.0)
- [trainingLanguageDetail](https://learn.microsoft.com/graph/api/resources/traininglanguagedetail?view=graph-rest-1.0)
- [userSimulationDetails](https://learn.microsoft.com/graph/api/resources/usersimulationdetails?view=graph-rest-1.0)
