# AttackSimulation.ReadWrite.All

> Allows the app to read, create, and update attack simulation and training data for an organization for the signed-in user.

Source: https://graphpermissions.merill.net/permission/AttackSimulation.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read, create, and update all attack simulation data of an organization
- Description: Allows the app to read, create, and update attack simulation and training data for an organization without a signed-in user.
- ID: e125258e-8c8a-42a8-8f55-ab502afa52f3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read, create, and update attack simulation data of an organization
- Description: Allows the app to read, create, and update attack simulation and training data for an organization for the signed-in user.
- ID: 27608d7c-2c66-4cad-a657-951d575f5a60
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (15)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/attackSimulation/endUserNotifications` | beta | Application, Delegated |  | AttackSimulation.Read.All (Application) | Get-MgBetaSecurityAttackSimulationEndUserNotification |
| GET | `/security/attackSimulation/landingPages/{id}` | beta | Application, Delegated |  | AttackSimulation.Read.All (Application) | Get-MgBetaSecurityAttackSimulationLandingPage |
| GET | `/security/attackSimulation/loginPages/{id}` | beta | Application, Delegated |  | AttackSimulation.Read.All (Application) | Get-MgBetaSecurityAttackSimulationLoginPage |
| GET | `/security/attackSimulation/payloads/{id}/detail` | v1.0, beta | Application, Delegated |  | AttackSimulation.Read.All (Application) |  |
| POST | `/security/attackSimulation/simulations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityAttackSimulation, New-MgBetaSecurityAttackSimulation |
| PATCH | `/security/attackSimulation/simulations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/attackSimulation/simulations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityAttackSimulation, Remove-MgBetaSecurityAttackSimulation |
| GET | `/security/attackSimulation/simulations/{id}/landingPage` | beta | Application, Delegated |  | AttackSimulation.Read.All (Application) |  |
| GET | `/security/attackSimulation/simulations/{id}/loginPage` | beta | Application, Delegated |  | AttackSimulation.Read.All (Application) |  |
| POST | `/security/attackSimulation/trainingCampaigns` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityAttackSimulationTrainingCampaign |
| DELETE | `/security/attacksimulation/trainingCampaigns/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityAttackSimulationTrainingCampaign |
| PATCH | `/security/attackSimulation/trainingCampaigns/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityAttackSimulationTrainingCampaign |
| DELETE | `/security/attackSimulation/trainingCampaigns/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/attackSimulation/trainings/{id}` | beta | Application, Delegated |  | AttackSimulation.Read.All (Application) | Get-MgBetaSecurityAttackSimulationTraining |
| GET | `/security/attackSimulation/trainings/{id}/languageDetails/{id}?$filter=localeeq'locale'` | v1.0, beta | Application, Delegated |  | AttackSimulation.Read.All (Application) | Get-MgSecurityAttackSimulationTrainingLanguageDetail, Get-MgBetaSecurityAttackSimulationTrainingLanguageDetail |

## Data it exposes

- [accountTargetContent](https://learn.microsoft.com/graph/api/resources/accounttargetcontent?view=graph-rest-1.0)
- [campaignSchedule](https://learn.microsoft.com/graph/api/resources/campaignschedule?view=graph-rest-1.0)
- [emailIdentity](https://learn.microsoft.com/graph/api/resources/emailidentity?view=graph-rest-1.0)
- [endUserNotification](https://learn.microsoft.com/graph/api/resources/endusernotification?view=graph-rest-1.0)
- [endUserNotificationSetting](https://learn.microsoft.com/graph/api/resources/endusernotificationsetting?view=graph-rest-1.0)
- [landingPage](https://learn.microsoft.com/graph/api/resources/landingpage?view=graph-rest-1.0)
- [loginPage](https://learn.microsoft.com/graph/api/resources/loginpage?view=graph-rest-1.0)
- [oAuthConsentAppDetail](https://learn.microsoft.com/graph/api/resources/oauthconsentappdetail?view=graph-rest-1.0)
- [payload](https://learn.microsoft.com/graph/api/resources/payload?view=graph-rest-1.0)
- [payloadDetail](https://learn.microsoft.com/graph/api/resources/payloaddetail?view=graph-rest-1.0)
- [simulation](https://learn.microsoft.com/graph/api/resources/simulation?view=graph-rest-1.0)
- [training](https://learn.microsoft.com/graph/api/resources/training?view=graph-rest-1.0)
- [trainingCampaign](https://learn.microsoft.com/graph/api/resources/trainingcampaign?view=graph-rest-1.0)
- [trainingLanguageDetail](https://learn.microsoft.com/graph/api/resources/traininglanguagedetail?view=graph-rest-1.0)
- [trainingSetting](https://learn.microsoft.com/graph/api/resources/trainingsetting?view=graph-rest-1.0)
