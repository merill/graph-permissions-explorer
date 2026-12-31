# eDiscovery.ReadWrite.All

> Allows the app to read and write eDiscovery objects such as cases, custodians, review sets and other related objects on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/eDiscovery.ReadWrite.All.html
Data checked: 2026-12-31

## Permission types

### Application

- Display name: Read and write all eDiscovery objects
- Description: Allows the app to read and write eDiscovery objects such as cases, custodians, review sets and other related objects without a signed-in user.
- ID: b2620db1-3bf7-4c5b-9cb9-576d29eac736
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all eDiscovery objects
- Description: Allows the app to read and write eDiscovery objects such as cases, custodians, review sets and other related objects on behalf of the signed-in user.
- ID: acb8f680-0834-4146-b69e-4ab1b39745ad
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (201)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/compliance/ediscovery/cases` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCase |
| POST | `/compliance/ediscovery/cases` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCase |
| GET | `/compliance/ediscovery/cases/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCase |
| PATCH | `/compliance/ediscovery/cases/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgBetaComplianceEdiscoveryCase |
| DELETE | `/compliance/ediscovery/cases/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgBetaComplianceEdiscoveryCase |
| POST | `/compliance/ediscovery/cases/{id}/close` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Close-MgBetaComplianceEdiscoveryCase |
| GET | `/compliance/ediscovery/cases/{id}/custodians` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseCustodian |
| POST | `/compliance/ediscovery/cases/{id}/custodians` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCaseCustodian |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseCustodian |
| PATCH | `/compliance/ediscovery/cases/{id}/custodians/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgBetaComplianceEdiscoveryCaseCustodian |
| POST | `/compliance/ediscovery/cases/{id}/custodians/{id}/activate` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Initialize-MgBetaComplianceEdiscoveryCaseCustodian |
| POST | `/compliance/ediscovery/cases/{id}/custodians/{id}/release` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Publish-MgBetaComplianceEdiscoveryCaseCustodian |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/siteSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseCustodianSiteSource |
| POST | `/compliance/ediscovery/cases/{id}/custodians/{id}/siteSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCaseCustodianSiteSource |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/siteSources/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseCustodianSiteSource |
| DELETE | `/compliance/ediscovery/cases/{id}/custodians/{id}/siteSources/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgBetaComplianceEdiscoveryCaseCustodianSiteSource |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/unifiedGroupSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseCustodianUnifiedGroupSource |
| POST | `/compliance/ediscovery/cases/{id}/custodians/{id}/unifiedGroupSources` | beta | Delegated |  | eDiscovery.Read.All (Delegated) | New-MgBetaComplianceEdiscoveryCaseCustodianUnifiedGroupSource |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/unifiedGroupSources/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseCustodianUnifiedGroupSource |
| DELETE | `/compliance/ediscovery/cases/{id}/custodians/{id}/unifiedGroupSources/{id}` | beta | Delegated |  | eDiscovery.Read.All (Delegated) | Remove-MgBetaComplianceEdiscoveryCaseCustodianUnifiedGroupSource |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/userSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseCustodianUserSource |
| POST | `/compliance/ediscovery/cases/{id}/custodians/{id}/userSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCaseCustodianUserSource |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/userSources/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseCustodianUserSource |
| DELETE | `/compliance/ediscovery/cases/{id}/custodians/{id}/userSources/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgBetaComplianceEdiscoveryCaseCustodianUserSource |
| GET | `/compliance/ediscovery/cases/{id}/legalHolds` | beta | Delegated |  | eDiscovery.Read.All (Delegated) | Get-MgBetaComplianceEdiscoveryCaseLegalHold |
| POST | `/compliance/ediscovery/cases/{id}/legalHolds` | beta | Delegated |  | eDiscovery.Read.All (Delegated) | New-MgBetaComplianceEdiscoveryCaseLegalHold |
| GET | `/compliance/ediscovery/cases/{id}/legalHolds/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseLegalHold |
| PATCH | `/compliance/ediscovery/cases/{id}/legalHolds/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgBetaComplianceEdiscoveryCaseLegalHold |
| DELETE | `/compliance/ediscovery/cases/{id}/legalHolds/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgBetaComplianceEdiscoveryCaseLegalHold |
| GET | `/compliance/ediscovery/cases/{id}/legalHolds/{id}/siteSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseLegalHoldSiteSource |
| POST | `/compliance/ediscovery/cases/{id}/legalHolds/{id}/siteSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCaseLegalHoldSiteSource |
| GET | `/compliance/ediscovery/cases/{id}/legalHolds/{id}/userSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseLegalHoldUserSource |
| POST | `/compliance/ediscovery/cases/{id}/legalHolds/{id}/userSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCaseLegalHoldUserSource |
| GET | `/compliance/ediscovery/cases/{id}/noncustodialDataSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseNoncustodialDataSource |
| POST | `/compliance/ediscovery/cases/{id}/noncustodialDataSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCaseNoncustodialDataSource |
| GET | `/compliance/ediscovery/cases/{id}/noncustodialDataSources/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseNoncustodialDataSource |
| GET | `/compliance/ediscovery/cases/{id}/noncustodialDataSources/{id}/dataSource` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseNoncustodialDataSourceDataSource |
| POST | `/compliance/ediscovery/cases/{id}/noncustodialDataSources/{id}/release` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Publish-MgBetaComplianceEdiscoveryCaseNoncustodialDataSource |
| GET | `/compliance/ediscovery/cases/{id}/operations` | beta | Delegated |  | eDiscovery.Read.All (Delegated) | Get-MgBetaComplianceEdiscoveryCaseOperation |
| GET | `/compliance/ediscovery/cases/{id}/operations/{id}/microsoft.graph.ediscovery.caseExportOperation/getDownloadUrl` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| POST | `/compliance/ediscovery/cases/{id}/reopen` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Invoke-MgBetaReopenComplianceEdiscoveryCase |
| GET | `/compliance/ediscovery/cases/{id}/reviewSets` | beta | Delegated |  | eDiscovery.Read.All (Delegated) | Get-MgBetaComplianceEdiscoveryCaseReviewSet |
| POST | `/compliance/ediscovery/cases/{id}/reviewSets` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCaseReviewSet |
| GET | `/compliance/ediscovery/cases/{id}/reviewSets/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseReviewSet |
| POST | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/addToReviewSet` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Add-MgBetaComplianceEdiscoveryCaseReviewSetToReviewSet |
| POST | `/compliance/ediscovery/cases/{id}/reviewsets/{id}/export` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Export-MgBetaComplianceEdiscoveryCaseReviewSet |
| GET | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseReviewSetQuery |
| POST | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCaseReviewSetQuery |
| GET | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseReviewSetQuery |
| PATCH | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgBetaComplianceEdiscoveryCaseReviewSetQuery |
| DELETE | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgBetaComplianceEdiscoveryCaseReviewSetQuery |
| POST | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries/{id}/applyTags` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Add-MgBetaComplianceEdiscoveryCaseReviewSetQueryTag |
| GET | `/compliance/ediscovery/cases/{id}/settings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseSetting |
| PATCH | `/compliance/ediscovery/cases/{id}/settings` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaComplianceEdiscoveryCaseSetting |
| POST | `/compliance/ediscovery/cases/{id}/settings/resetToDefault` | beta | Application, Delegated | Application, Delegated |  | Reset-MgBetaComplianceEdiscoveryCaseSettingToDefault |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseSourceCollection |
| POST | `/compliance/ediscovery/cases/{id}/sourceCollections` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCaseSourceCollection |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseSourceCollection |
| PATCH | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgBetaComplianceEdiscoveryCaseSourceCollection |
| DELETE | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgBetaComplianceEdiscoveryCaseSourceCollection |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/additionalSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseSourceCollectionAdditionalSource |
| POST | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/additionalSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCaseSourceCollectionAdditionalSource |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/addToReviewSetOperation` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseSourceCollectionAddToReviewSetOperation |
| POST | `/compliance/ediscovery/cases/{id}/sourcecollections/{id}/custodiansources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/custodianSources` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseSourceCollectionCustodianSource |
| POST | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/custodianSources/$ref` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| POST | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/estimateStatistics` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Invoke-MgBetaEstimateComplianceEdiscoveryCaseSourceCollectionStatistics |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/lastEstimateStatisticsOperation` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseSourceCollectionLastEstimateStatisticsOperation |
| POST | `/compliance/ediscovery/cases/{id}/sourcecollections/{id}/noncustodialsources` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/noncustodialSources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseSourceCollectionNoncustodialSource |
| POST | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/noncustodialSources/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/purgeData` | beta | Application, Delegated | Application, Delegated |  | Clear-MgBetaComplianceEdiscoveryCaseSourceCollectionData |
| GET | `/compliance/ediscovery/cases/{id}/tags` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseTag |
| POST | `/compliance/ediscovery/cases/{id}/tags` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaComplianceEdiscoveryCaseTag |
| GET | `/compliance/ediscovery/cases/{id}/tags/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseTag |
| PATCH | `/compliance/ediscovery/cases/{id}/tags/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgBetaComplianceEdiscoveryCaseTag |
| DELETE | `/compliance/ediscovery/cases/{id}/tags/{id}?forcedelete=true` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgBetaComplianceEdiscoveryCaseTag |
| GET | `/compliance/ediscovery/cases/{id}/tags/{id}/childTags` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaComplianceEdiscoveryCaseTagChildTag |
| GET | `/compliance/ediscovery/cases/{id}/tags/asHierarchy` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Invoke-MgBetaAsComplianceEdiscoveryCaseTagHierarchy |
| GET | `/security/cases/ediscoveryCases` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCase, Get-MgBetaSecurityCaseEdiscoveryCase |
| POST | `/security/cases/ediscoveryCases` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgSecurityCaseEdiscoveryCase, New-MgBetaSecurityCaseEdiscoveryCase |
| POST | `/security/cases/ediscoveryCases('{id}')/searches('{id}')/exportReport` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| POST | `/security/cases/ediscoveryCases('{id}')/searches('{id}')/exportResult` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| GET | `/security/cases/ediscoveryCases/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCase, Get-MgBetaSecurityCaseEdiscoveryCase |
| PATCH | `/security/cases/ediscoveryCases/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgSecurityCaseEdiscoveryCase, Update-MgBetaSecurityCaseEdiscoveryCase |
| DELETE | `/security/cases/ediscoveryCases/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgSecurityCaseEdiscoveryCase, Remove-MgBetaSecurityCaseEdiscoveryCase |
| GET | `/security/cases/ediscoverycases/{id}/caseDatasources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| POST | `/security/cases/ediscoverycases/{id}/caseDatasources` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoverycases/{id}/caseDatasources/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| DELETE | `/security/cases/ediscoverycases/{id}/caseDatasources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoverycases/{id}/caseDatasources/{id}/locations` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| GET | `/security/cases/ediscoverycases/{id}/caseDatasources/{id}/locations/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| DELETE | `/security/cases/ediscoverycases/{id}/caseMembers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoveryCases/{id}/caseMembers` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseMember |
| POST | `/security/cases/ediscoveryCases/{id}/caseMembers` | v1.0 | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseMember |
| DELETE | `/security/cases/ediscoveryCases/{id}/caseMembers/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Remove-MgSecurityCaseEdiscoveryCaseMember |
| POST | `/security/cases/ediscoveryCases/{id}/close` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Close-MgSecurityCaseEdiscoveryCase, Close-MgBetaSecurityCaseEdiscoveryCase |
| GET | `/security/cases/ediscoveryCases/{id}/custodians` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseCustodian, Get-MgBetaSecurityCaseEdiscoveryCaseCustodian |
| POST | `/security/cases/ediscoveryCases/{id}/custodians` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgSecurityCaseEdiscoveryCaseCustodian, New-MgBetaSecurityCaseEdiscoveryCaseCustodian |
| GET | `/security/cases/ediscoveryCases/{id}/custodians/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseCustodian, Get-MgBetaSecurityCaseEdiscoveryCaseCustodian |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/activate` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Initialize-MgSecurityCaseEdiscoveryCaseCustodian, Initialize-MgBetaSecurityCaseEdiscoveryCaseCustodian |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/applyHold` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Add-MgSecurityCaseEdiscoveryCaseCustodianHold, Add-MgBetaSecurityCaseEdiscoveryCaseCustodianHold |
| GET | `/security/cases/ediscoveryCases/{id}/custodians/{id}/lastIndexOperation` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseCustodianLastIndexOperation, Get-MgBetaSecurityCaseEdiscoveryCaseCustodianLastIndexOperation |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/release` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Publish-MgSecurityCaseEdiscoveryCaseCustodian, Publish-MgBetaSecurityCaseEdiscoveryCaseCustodian |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/removeHold` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgSecurityCaseEdiscoveryCaseCustodianHold, Remove-MgBetaSecurityCaseEdiscoveryCaseCustodianHold |
| GET | `/security/cases/ediscoveryCases/{id}/custodians/{id}/siteSources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseCustodianSiteSource, Get-MgBetaSecurityCaseEdiscoveryCaseCustodianSiteSource |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/siteSources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgSecurityCaseEdiscoveryCaseCustodianSiteSource, New-MgBetaSecurityCaseEdiscoveryCaseCustodianSiteSource |
| DELETE | `/security/cases/ediscoveryCases/{id}/custodians/{id}/siteSources/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgSecurityCaseEdiscoveryCaseCustodianSiteSource, Remove-MgBetaSecurityCaseEdiscoveryCaseCustodianSiteSource |
| GET | `/security/cases/ediscoveryCases/{id}/custodians/{id}/unifiedGroupSources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource, Get-MgBetaSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/unifiedGroupSources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource, New-MgBetaSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource |
| DELETE | `/security/cases/ediscoveryCases/{id}/custodians/{id}/unifiedGroupSources/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource, Remove-MgBetaSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/updateIndex` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgSecurityCaseEdiscoveryCaseCustodianIndex, Update-MgBetaSecurityCaseEdiscoveryCaseCustodianIndex |
| GET | `/security/cases/ediscoveryCases/{id}/custodians/{id}/userSources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseCustodianUserSource, Get-MgBetaSecurityCaseEdiscoveryCaseCustodianUserSource |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/userSources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgSecurityCaseEdiscoveryCaseCustodianUserSource, New-MgBetaSecurityCaseEdiscoveryCaseCustodianUserSource |
| DELETE | `/security/cases/ediscoveryCases/{id}/custodians/{id}/userSources/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgSecurityCaseEdiscoveryCaseCustodianUserSource, Remove-MgBetaSecurityCaseEdiscoveryCaseCustodianUserSource |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/applyHold` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/removeHold` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/updateIndex` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| POST | `/security/cases/ediscoverycases/{id}/exportDownload` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| GET | `/security/cases/ediscoveryCases/{id}/legalHolds` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaSecurityCaseEdiscoveryCaseLegalHold |
| POST | `/security/cases/ediscoveryCases/{id}/legalHolds` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaSecurityCaseEdiscoveryCaseLegalHold |
| GET | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaSecurityCaseEdiscoveryCaseLegalHold |
| PATCH | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgBetaSecurityCaseEdiscoveryCaseLegalHold |
| DELETE | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgBetaSecurityCaseEdiscoveryCaseLegalHold |
| POST | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/disablePolicy` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Disable-MgBetaSecurityCaseEdiscoveryCaseLegalHoldPolicy |
| POST | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/enablePolicy` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Enable-MgBetaSecurityCaseEdiscoveryCaseLegalHoldPolicy |
| POST | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/retryPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaRetrySecurityCaseEdiscoveryCaseLegalHoldPolicy |
| GET | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/siteSources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaSecurityCaseEdiscoveryCaseLegalHoldSiteSource |
| POST | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/siteSources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaSecurityCaseEdiscoveryCaseLegalHoldSiteSource |
| DELETE | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/siteSources/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgBetaSecurityCaseEdiscoveryCaseLegalHoldSiteSource |
| GET | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/userSources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaSecurityCaseEdiscoveryCaseLegalHoldUserSource |
| POST | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/userSources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgBetaSecurityCaseEdiscoveryCaseLegalHoldUserSource |
| DELETE | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/userSources/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgBetaSecurityCaseEdiscoveryCaseLegalHoldUserSource |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgSecurityCaseEdiscoveryCaseNoncustodialDataSource, New-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSource |
| GET | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseNoncustodialDataSource, Get-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSource |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/{id}/applyHold` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Add-MgSecurityCaseEdiscoveryCaseNoncustodialDataSourceHold, Add-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSourceHold |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/{id}/release` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Publish-MgSecurityCaseEdiscoveryCaseNoncustodialDataSource, Publish-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSource |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/{id}/removeHold` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgSecurityCaseEdiscoveryCaseNoncustodialDataSourceHold, Remove-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSourceHold |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/{id}/updateIndex` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgSecurityCaseEdiscoveryCaseNoncustodialDataSourceIndex, Update-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSourceIndex |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/applyHold` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/removeHold` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| POST | `/security/cases/ediscoverycases/{id}/noncustodialdatasources/updateindex` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoveryCases/{id}/noncustodialSources/{id}/lastIndexOperation` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| GET | `/security/cases/ediscoveryCases/{id}/operations` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseOperation, Get-MgBetaSecurityCaseEdiscoveryCaseOperation |
| GET | `/security/cases/ediscoveryCases/{id}/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseOperation, Get-MgBetaSecurityCaseEdiscoveryCaseOperation |
| GET | `/security/cases/ediscoveryCases/{id}/operations/{id}/microsoft.graph.security.ediscoveryExportOperation/getDownloadUrl` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| POST | `/security/cases/ediscoveryCases/{id}/reopen` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Invoke-MgReopenSecurityCaseEdiscoveryCase, Invoke-MgBetaReopenSecurityCaseEdiscoveryCase |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseReviewSet, Get-MgBetaSecurityCaseEdiscoveryCaseReviewSet |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgSecurityCaseEdiscoveryCaseReviewSet, New-MgBetaSecurityCaseEdiscoveryCaseReviewSet |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseReviewSet, Get-MgBetaSecurityCaseEdiscoveryCaseReviewSet |
| PATCH | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgSecurityCaseEdiscoveryCaseReviewSet, Update-MgBetaSecurityCaseEdiscoveryCaseReviewSet |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/addToReviewSet` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Add-MgSecurityCaseEdiscoveryCaseReviewSetToReviewSet, Add-MgBetaSecurityCaseEdiscoveryCaseReviewSetToReviewSet |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/export` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Export-MgSecurityCaseEdiscoveryCaseReviewSet, Export-MgBetaSecurityCaseEdiscoveryCaseReviewSet |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/files` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetFile |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/files/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetFile |
| GET | `/security/cases/ediscoverycases/{id}/reviewsets/{id}/files/{id}/custodian` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetFileCustodian |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/files/{id}/tags/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetFileTag |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/files/{id}/tags/{id}/childTags/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/files/{id}/tags/{id}/parent` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseReviewSetQuery, Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgSecurityCaseEdiscoveryCaseReviewSetQuery, New-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseReviewSetQuery, Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| PATCH | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityCaseEdiscoveryCaseReviewSetQuery, Update-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| DELETE | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityCaseEdiscoveryCaseReviewSetQuery, Remove-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries/{id}/applyTags` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Add-MgSecurityCaseEdiscoveryCaseReviewSetQueryTag, Add-MgBetaSecurityCaseEdiscoveryCaseReviewSetQueryTag |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries/{id}/export` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Export-MgSecurityCaseEdiscoveryCaseReviewSetQuery, Export-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries/{id}/run` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Start-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| GET | `/security/cases/ediscoveryCases/{id}/searches` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseSearch, Get-MgBetaSecurityCaseEdiscoveryCaseSearch |
| POST | `/security/cases/ediscoveryCases/{id}/searches` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgSecurityCaseEdiscoveryCaseSearch, New-MgBetaSecurityCaseEdiscoveryCaseSearch |
| GET | `/security/cases/ediscoveryCases/{id}/searches/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseSearch, Get-MgBetaSecurityCaseEdiscoveryCaseSearch |
| PATCH | `/security/cases/ediscoveryCases/{id}/searches/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgSecurityCaseEdiscoveryCaseSearch, Update-MgBetaSecurityCaseEdiscoveryCaseSearch |
| DELETE | `/security/cases/ediscoveryCases/{id}/searches/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgSecurityCaseEdiscoveryCaseSearch, Remove-MgBetaSecurityCaseEdiscoveryCaseSearch |
| GET | `/security/cases/ediscoveryCases/{id}/searches/{id}/additionalSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseSearchAdditionalSource, Get-MgBetaSecurityCaseEdiscoveryCaseSearchAdditionalSource |
| POST | `/security/cases/ediscoveryCases/{id}/searches/{id}/additionalSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseSearchAdditionalSource, New-MgBetaSecurityCaseEdiscoveryCaseSearchAdditionalSource |
| POST | `/security/cases/ediscoverycases/{id}/searches/{id}/custodiansources` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoveryCases/{id}/searches/{id}/custodianSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseSearchCustodianSource, Get-MgBetaSecurityCaseEdiscoveryCaseSearchCustodianSource |
| DELETE | `/security/cases/ediscoverycases/{id}/searches/{id}/custodiansources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/cases/ediscoveryCases/{id}/searches/{id}/custodianSources/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/cases/ediscoveryCases/{id}/searches/{id}/custodianSources/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/cases/ediscoveryCases/{id}/searches/{id}/estimateStatistics` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Invoke-MgEstimateSecurityCaseEdiscoveryCaseSearchStatistics, Invoke-MgBetaEstimateSecurityCaseEdiscoveryCaseSearchStatistics |
| POST | `/security/cases/ediscoveryCases/{id}/searches/{id}/exportReport` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Export-MgSecurityCaseEdiscoveryCaseSearchReport, Export-MgBetaSecurityCaseEdiscoveryCaseSearchReport |
| POST | `/security/cases/ediscoveryCases/{id}/searches/{id}/exportResult` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Export-MgSecurityCaseEdiscoveryCaseSearchResult, Export-MgBetaSecurityCaseEdiscoveryCaseSearchResult |
| GET | `/security/cases/ediscoveryCases/{id}/searches/{id}/lastEstimateStatisticsOperation` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseSearchLastEstimateStatisticsOperation, Get-MgBetaSecurityCaseEdiscoveryCaseSearchLastEstimateStatisticsOperation |
| POST | `/security/cases/ediscoverycases/{id}/searches/{id}/noncustodialsources` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoveryCases/{id}/searches/{id}/noncustodialSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseSearchNoncustodialSource, Get-MgBetaSecurityCaseEdiscoveryCaseSearchNoncustodialSource |
| DELETE | `/security/cases/ediscoverycases/{id}/searches/{id}/noncustodialsources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/cases/ediscoveryCases/{id}/searches/{id}/noncustodialSources/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/cases/ediscoveryCases/{id}/searches/{id}/noncustodialSources/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/cases/ediscoveryCases/{id}/searches/{id}/purgeData` | v1.0, beta | Application, Delegated | Application, Delegated |  | Clear-MgSecurityCaseEdiscoveryCaseSearchData, Clear-MgBetaSecurityCaseEdiscoveryCaseSearchData |
| GET | `/security/cases/ediscoveryCases/{id}/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseSetting, Get-MgBetaSecurityCaseEdiscoveryCaseSetting |
| PATCH | `/security/cases/ediscoveryCases/{id}/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityCaseEdiscoveryCaseSetting, Update-MgBetaSecurityCaseEdiscoveryCaseSetting |
| POST | `/security/cases/ediscoveryCases/{id}/settings/resetToDefault` | v1.0, beta | Application, Delegated | Application, Delegated |  | Reset-MgSecurityCaseEdiscoveryCaseSettingToDefault, Reset-MgBetaSecurityCaseEdiscoveryCaseSettingToDefault |
| GET | `/security/cases/ediscoveryCases/{id}/tags` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseTag, Get-MgBetaSecurityCaseEdiscoveryCaseTag |
| POST | `/security/cases/ediscoveryCases/{id}/tags` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | New-MgSecurityCaseEdiscoveryCaseTag, New-MgBetaSecurityCaseEdiscoveryCaseTag |
| GET | `/security/cases/ediscoveryCases/{id}/tags/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Get-MgSecurityCaseEdiscoveryCaseTag, Get-MgBetaSecurityCaseEdiscoveryCaseTag |
| PATCH | `/security/cases/ediscoveryCases/{id}/tags/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Update-MgSecurityCaseEdiscoveryCaseTag, Update-MgBetaSecurityCaseEdiscoveryCaseTag |
| DELETE | `/security/cases/ediscoveryCases/{id}/tags/{id}` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Remove-MgSecurityCaseEdiscoveryCaseTag, Remove-MgBetaSecurityCaseEdiscoveryCaseTag |
| GET | `/security/cases/ediscoveryCases/{id}/tags/asHierarchy` | v1.0, beta | Application, Delegated |  | eDiscovery.Read.All (Application) | Invoke-MgAsSecurityCaseEdiscoveryCaseTagHierarchy, Invoke-MgBetaAsSecurityCaseEdiscoveryCaseTagHierarchy |
| GET | `security/cases/ediscoveryCases/{id}/caseMembers` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| POST | `security/cases/ediscoveryCases/{id}/caseMembers` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |
| DELETE | `security/cases/ediscoveryCases/{id}/caseMembers/{id}` | beta | Application, Delegated |  | eDiscovery.Read.All (Application) |  |

## Data it exposes

- [addToReviewSetOperation](https://learn.microsoft.com/graph/api/resources/ediscovery-addtoreviewsetoperation?view=graph-rest-1.0)
- [case](https://learn.microsoft.com/graph/api/resources/ediscovery-case?view=graph-rest-1.0)
- [caseExportOperation](https://learn.microsoft.com/graph/api/resources/ediscovery-caseexportoperation?view=graph-rest-1.0)
- [caseOperation](https://learn.microsoft.com/graph/api/resources/ediscovery-caseoperation?view=graph-rest-1.0)
- [custodian](https://learn.microsoft.com/graph/api/resources/ediscovery-custodian?view=graph-rest-1.0)
- [dataSource](https://learn.microsoft.com/graph/api/resources/ediscovery-datasource?view=graph-rest-1.0)
- [estimateStatisticsOperation](https://learn.microsoft.com/graph/api/resources/ediscovery-estimatestatisticsoperation?view=graph-rest-1.0)
- [legalHold](https://learn.microsoft.com/graph/api/resources/ediscovery-legalhold?view=graph-rest-1.0)
- [noncustodialDataSource](https://learn.microsoft.com/graph/api/resources/ediscovery-noncustodialdatasource?view=graph-rest-1.0)
- [purgeDataOperation](https://learn.microsoft.com/graph/api/resources/ediscovery-purgedataoperation?view=graph-rest-1.0)
- [reviewSet](https://learn.microsoft.com/graph/api/resources/ediscovery-reviewset?view=graph-rest-1.0)
- [reviewSetQuery](https://learn.microsoft.com/graph/api/resources/ediscovery-reviewsetquery?view=graph-rest-1.0)
- [siteSource](https://learn.microsoft.com/graph/api/resources/ediscovery-sitesource?view=graph-rest-1.0)
- [sourceCollection](https://learn.microsoft.com/graph/api/resources/ediscovery-sourcecollection?view=graph-rest-1.0)
- [tag](https://learn.microsoft.com/graph/api/resources/ediscovery-tag?view=graph-rest-1.0)
- [unifiedGroupSource](https://learn.microsoft.com/graph/api/resources/ediscovery-unifiedgroupsource?view=graph-rest-1.0)
- [userSource](https://learn.microsoft.com/graph/api/resources/ediscovery-usersource?view=graph-rest-1.0)
- [caseOperation](https://learn.microsoft.com/graph/api/resources/security-caseoperation?view=graph-rest-1.0)
- [dataSource](https://learn.microsoft.com/graph/api/resources/security-datasource?view=graph-rest-1.0)
- [ediscoveryAddToReviewSetOperation](https://learn.microsoft.com/graph/api/resources/security-ediscoveryaddtoreviewsetoperation?view=graph-rest-1.0)
- [ediscoveryCase](https://learn.microsoft.com/graph/api/resources/security-ediscoverycase?view=graph-rest-1.0)
- [ediscoveryCaseMember](https://learn.microsoft.com/graph/api/resources/security-ediscoverycasemember?view=graph-rest-1.0)
- [ediscoveryCaseSettings](https://learn.microsoft.com/graph/api/resources/security-ediscoverycasesettings?view=graph-rest-1.0)
- [ediscoveryCustodian](https://learn.microsoft.com/graph/api/resources/security-ediscoverycustodian?view=graph-rest-1.0)
- [ediscoveryEstimateOperation](https://learn.microsoft.com/graph/api/resources/security-ediscoveryestimateoperation?view=graph-rest-1.0)
- [ediscoveryExportOperation](https://learn.microsoft.com/graph/api/resources/security-ediscoveryexportoperation?view=graph-rest-1.0)
- [ediscoveryFile](https://learn.microsoft.com/graph/api/resources/security-ediscoveryfile?view=graph-rest-1.0)
- [ediscoveryHoldOperation](https://learn.microsoft.com/graph/api/resources/security-ediscoveryholdoperation?view=graph-rest-1.0)
- [ediscoveryHoldPolicy](https://learn.microsoft.com/graph/api/resources/security-ediscoveryholdpolicy?view=graph-rest-1.0)
- [ediscoveryIndexOperation](https://learn.microsoft.com/graph/api/resources/security-ediscoveryindexoperation?view=graph-rest-1.0)
- [ediscoveryNoncustodialDataSource](https://learn.microsoft.com/graph/api/resources/security-ediscoverynoncustodialdatasource?view=graph-rest-1.0)
- [ediscoveryPurgeDataOperation](https://learn.microsoft.com/graph/api/resources/security-ediscoverypurgedataoperation?view=graph-rest-1.0)
- [ediscoveryReviewSet](https://learn.microsoft.com/graph/api/resources/security-ediscoveryreviewset?view=graph-rest-1.0)
- [ediscoveryReviewSetQuery](https://learn.microsoft.com/graph/api/resources/security-ediscoveryreviewsetquery?view=graph-rest-1.0)
- [ediscoveryReviewTag](https://learn.microsoft.com/graph/api/resources/security-ediscoveryreviewtag?view=graph-rest-1.0)
- [ediscoverySearch](https://learn.microsoft.com/graph/api/resources/security-ediscoverysearch?view=graph-rest-1.0)
- [ediscoverySearchExportOperation](https://learn.microsoft.com/graph/api/resources/security-ediscoverysearchexportoperation?view=graph-rest-1.0)
- [ocrSettings](https://learn.microsoft.com/graph/api/resources/security-ocrsettings?view=graph-rest-1.0)
- [redundancyDetectionSettings](https://learn.microsoft.com/graph/api/resources/security-redundancydetectionsettings?view=graph-rest-1.0)
- [siteSource](https://learn.microsoft.com/graph/api/resources/security-sitesource?view=graph-rest-1.0)
- [topicModelingSettings](https://learn.microsoft.com/graph/api/resources/security-topicmodelingsettings?view=graph-rest-1.0)
- [unifiedGroupSource](https://learn.microsoft.com/graph/api/resources/security-unifiedgroupsource?view=graph-rest-1.0)
- [userSource](https://learn.microsoft.com/graph/api/resources/security-usersource?view=graph-rest-1.0)
