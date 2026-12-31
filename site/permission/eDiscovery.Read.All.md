# eDiscovery.Read.All

> Allows the app to read eDiscovery objects such as cases, custodians, review sets and other related objects on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/eDiscovery.Read.All.html
Data checked: 2026-12-31

## Permission types

### Application

- Display name: Read all eDiscovery objects
- Description: Allows the app to read eDiscovery objects such as cases, custodians, review sets and other related objects without a signed-in user.
- ID: 50180013-6191-4d1e-a373-e590ff4e66af
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all eDiscovery objects
- Description: Allows the app to read eDiscovery objects such as cases, custodians, review sets and other related objects on behalf of the signed-in user.
- ID: 99201db3-7652-4d5a-809a-bdb94f85fe3c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (175)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/compliance/ediscovery/cases` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCase |
| POST | `/compliance/ediscovery/cases` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCase |
| GET | `/compliance/ediscovery/cases/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCase |
| PATCH | `/compliance/ediscovery/cases/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaComplianceEdiscoveryCase |
| DELETE | `/compliance/ediscovery/cases/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaComplianceEdiscoveryCase |
| POST | `/compliance/ediscovery/cases/{id}/close` | beta | Application, Delegated | Application, Delegated |  | Close-MgBetaComplianceEdiscoveryCase |
| GET | `/compliance/ediscovery/cases/{id}/custodians` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseCustodian |
| POST | `/compliance/ediscovery/cases/{id}/custodians` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCaseCustodian |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseCustodian |
| PATCH | `/compliance/ediscovery/cases/{id}/custodians/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaComplianceEdiscoveryCaseCustodian |
| POST | `/compliance/ediscovery/cases/{id}/custodians/{id}/activate` | beta | Application, Delegated | Application, Delegated |  | Initialize-MgBetaComplianceEdiscoveryCaseCustodian |
| POST | `/compliance/ediscovery/cases/{id}/custodians/{id}/release` | beta | Application, Delegated | Application, Delegated |  | Publish-MgBetaComplianceEdiscoveryCaseCustodian |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/siteSources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseCustodianSiteSource |
| POST | `/compliance/ediscovery/cases/{id}/custodians/{id}/siteSources` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCaseCustodianSiteSource |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/siteSources/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseCustodianSiteSource |
| DELETE | `/compliance/ediscovery/cases/{id}/custodians/{id}/siteSources/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaComplianceEdiscoveryCaseCustodianSiteSource |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/unifiedGroupSources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseCustodianUnifiedGroupSource |
| POST | `/compliance/ediscovery/cases/{id}/custodians/{id}/unifiedGroupSources` | beta | Delegated | Delegated |  | New-MgBetaComplianceEdiscoveryCaseCustodianUnifiedGroupSource |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/unifiedGroupSources/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseCustodianUnifiedGroupSource |
| DELETE | `/compliance/ediscovery/cases/{id}/custodians/{id}/unifiedGroupSources/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaComplianceEdiscoveryCaseCustodianUnifiedGroupSource |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/userSources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseCustodianUserSource |
| POST | `/compliance/ediscovery/cases/{id}/custodians/{id}/userSources` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCaseCustodianUserSource |
| GET | `/compliance/ediscovery/cases/{id}/custodians/{id}/userSources/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseCustodianUserSource |
| DELETE | `/compliance/ediscovery/cases/{id}/custodians/{id}/userSources/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaComplianceEdiscoveryCaseCustodianUserSource |
| GET | `/compliance/ediscovery/cases/{id}/legalHolds` | beta | Delegated | Delegated |  | Get-MgBetaComplianceEdiscoveryCaseLegalHold |
| POST | `/compliance/ediscovery/cases/{id}/legalHolds` | beta | Delegated | Delegated |  | New-MgBetaComplianceEdiscoveryCaseLegalHold |
| GET | `/compliance/ediscovery/cases/{id}/legalHolds/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseLegalHold |
| PATCH | `/compliance/ediscovery/cases/{id}/legalHolds/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaComplianceEdiscoveryCaseLegalHold |
| DELETE | `/compliance/ediscovery/cases/{id}/legalHolds/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaComplianceEdiscoveryCaseLegalHold |
| GET | `/compliance/ediscovery/cases/{id}/legalHolds/{id}/siteSources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseLegalHoldSiteSource |
| POST | `/compliance/ediscovery/cases/{id}/legalHolds/{id}/siteSources` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCaseLegalHoldSiteSource |
| GET | `/compliance/ediscovery/cases/{id}/legalHolds/{id}/userSources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseLegalHoldUserSource |
| POST | `/compliance/ediscovery/cases/{id}/legalHolds/{id}/userSources` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCaseLegalHoldUserSource |
| GET | `/compliance/ediscovery/cases/{id}/noncustodialDataSources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseNoncustodialDataSource |
| POST | `/compliance/ediscovery/cases/{id}/noncustodialDataSources` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCaseNoncustodialDataSource |
| GET | `/compliance/ediscovery/cases/{id}/noncustodialDataSources/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseNoncustodialDataSource |
| GET | `/compliance/ediscovery/cases/{id}/noncustodialDataSources/{id}/dataSource` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseNoncustodialDataSourceDataSource |
| POST | `/compliance/ediscovery/cases/{id}/noncustodialDataSources/{id}/release` | beta | Application, Delegated | Application, Delegated |  | Publish-MgBetaComplianceEdiscoveryCaseNoncustodialDataSource |
| GET | `/compliance/ediscovery/cases/{id}/operations` | beta | Delegated | Delegated |  | Get-MgBetaComplianceEdiscoveryCaseOperation |
| GET | `/compliance/ediscovery/cases/{id}/operations/{id}/microsoft.graph.ediscovery.caseExportOperation/getDownloadUrl` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/compliance/ediscovery/cases/{id}/reopen` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaReopenComplianceEdiscoveryCase |
| GET | `/compliance/ediscovery/cases/{id}/reviewSets` | beta | Delegated | Delegated |  | Get-MgBetaComplianceEdiscoveryCaseReviewSet |
| POST | `/compliance/ediscovery/cases/{id}/reviewSets` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCaseReviewSet |
| GET | `/compliance/ediscovery/cases/{id}/reviewSets/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseReviewSet |
| POST | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/addToReviewSet` | beta | Application, Delegated | Application, Delegated |  | Add-MgBetaComplianceEdiscoveryCaseReviewSetToReviewSet |
| POST | `/compliance/ediscovery/cases/{id}/reviewsets/{id}/export` | beta | Application, Delegated | Application, Delegated |  | Export-MgBetaComplianceEdiscoveryCaseReviewSet |
| GET | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseReviewSetQuery |
| POST | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCaseReviewSetQuery |
| GET | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseReviewSetQuery |
| PATCH | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaComplianceEdiscoveryCaseReviewSetQuery |
| DELETE | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaComplianceEdiscoveryCaseReviewSetQuery |
| POST | `/compliance/ediscovery/cases/{id}/reviewSets/{id}/queries/{id}/applyTags` | beta | Application, Delegated | Application, Delegated |  | Add-MgBetaComplianceEdiscoveryCaseReviewSetQueryTag |
| GET | `/compliance/ediscovery/cases/{id}/settings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseSetting |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseSourceCollection |
| POST | `/compliance/ediscovery/cases/{id}/sourceCollections` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCaseSourceCollection |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseSourceCollection |
| PATCH | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaComplianceEdiscoveryCaseSourceCollection |
| DELETE | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaComplianceEdiscoveryCaseSourceCollection |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/additionalSources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseSourceCollectionAdditionalSource |
| POST | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/additionalSources` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCaseSourceCollectionAdditionalSource |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/addToReviewSetOperation` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseSourceCollectionAddToReviewSetOperation |
| POST | `/compliance/ediscovery/cases/{id}/sourcecollections/{id}/custodiansources` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/custodianSources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseSourceCollectionCustodianSource |
| POST | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/custodianSources/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/estimateStatistics` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaEstimateComplianceEdiscoveryCaseSourceCollectionStatistics |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/lastEstimateStatisticsOperation` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseSourceCollectionLastEstimateStatisticsOperation |
| GET | `/compliance/ediscovery/cases/{id}/sourceCollections/{id}/noncustodialSources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseSourceCollectionNoncustodialSource |
| GET | `/compliance/ediscovery/cases/{id}/tags` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseTag |
| POST | `/compliance/ediscovery/cases/{id}/tags` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaComplianceEdiscoveryCaseTag |
| GET | `/compliance/ediscovery/cases/{id}/tags/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseTag |
| PATCH | `/compliance/ediscovery/cases/{id}/tags/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaComplianceEdiscoveryCaseTag |
| DELETE | `/compliance/ediscovery/cases/{id}/tags/{id}?forcedelete=true` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaComplianceEdiscoveryCaseTag |
| GET | `/compliance/ediscovery/cases/{id}/tags/{id}/childTags` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaComplianceEdiscoveryCaseTagChildTag |
| GET | `/compliance/ediscovery/cases/{id}/tags/asHierarchy` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaAsComplianceEdiscoveryCaseTagHierarchy |
| GET | `/security/cases/ediscoveryCases` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCase, Get-MgBetaSecurityCaseEdiscoveryCase |
| POST | `/security/cases/ediscoveryCases` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCase, New-MgBetaSecurityCaseEdiscoveryCase |
| POST | `/security/cases/ediscoveryCases('{id}')/searches('{id}')/exportReport` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/cases/ediscoveryCases('{id}')/searches('{id}')/exportResult` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoveryCases/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCase, Get-MgBetaSecurityCaseEdiscoveryCase |
| PATCH | `/security/cases/ediscoveryCases/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityCaseEdiscoveryCase, Update-MgBetaSecurityCaseEdiscoveryCase |
| DELETE | `/security/cases/ediscoveryCases/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityCaseEdiscoveryCase, Remove-MgBetaSecurityCaseEdiscoveryCase |
| GET | `/security/cases/ediscoverycases/{id}/caseDatasources` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoverycases/{id}/caseDatasources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoverycases/{id}/caseDatasources/{id}/locations` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoverycases/{id}/caseDatasources/{id}/locations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/cases/ediscoverycases/{id}/caseMembers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoveryCases/{id}/caseMembers` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseMember |
| POST | `/security/cases/ediscoveryCases/{id}/caseMembers` | v1.0 | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseMember |
| POST | `/security/cases/ediscoveryCases/{id}/close` | v1.0, beta | Application, Delegated | Application, Delegated |  | Close-MgSecurityCaseEdiscoveryCase, Close-MgBetaSecurityCaseEdiscoveryCase |
| GET | `/security/cases/ediscoveryCases/{id}/custodians` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseCustodian, Get-MgBetaSecurityCaseEdiscoveryCaseCustodian |
| POST | `/security/cases/ediscoveryCases/{id}/custodians` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseCustodian, New-MgBetaSecurityCaseEdiscoveryCaseCustodian |
| GET | `/security/cases/ediscoveryCases/{id}/custodians/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseCustodian, Get-MgBetaSecurityCaseEdiscoveryCaseCustodian |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/activate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Initialize-MgSecurityCaseEdiscoveryCaseCustodian, Initialize-MgBetaSecurityCaseEdiscoveryCaseCustodian |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/applyHold` | v1.0, beta | Application, Delegated | Application, Delegated |  | Add-MgSecurityCaseEdiscoveryCaseCustodianHold, Add-MgBetaSecurityCaseEdiscoveryCaseCustodianHold |
| GET | `/security/cases/ediscoveryCases/{id}/custodians/{id}/lastIndexOperation` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseCustodianLastIndexOperation, Get-MgBetaSecurityCaseEdiscoveryCaseCustodianLastIndexOperation |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/release` | v1.0, beta | Application, Delegated | Application, Delegated |  | Publish-MgSecurityCaseEdiscoveryCaseCustodian, Publish-MgBetaSecurityCaseEdiscoveryCaseCustodian |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/removeHold` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityCaseEdiscoveryCaseCustodianHold, Remove-MgBetaSecurityCaseEdiscoveryCaseCustodianHold |
| GET | `/security/cases/ediscoveryCases/{id}/custodians/{id}/siteSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseCustodianSiteSource, Get-MgBetaSecurityCaseEdiscoveryCaseCustodianSiteSource |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/siteSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseCustodianSiteSource, New-MgBetaSecurityCaseEdiscoveryCaseCustodianSiteSource |
| DELETE | `/security/cases/ediscoveryCases/{id}/custodians/{id}/siteSources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityCaseEdiscoveryCaseCustodianSiteSource, Remove-MgBetaSecurityCaseEdiscoveryCaseCustodianSiteSource |
| GET | `/security/cases/ediscoveryCases/{id}/custodians/{id}/unifiedGroupSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource, Get-MgBetaSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/unifiedGroupSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource, New-MgBetaSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource |
| DELETE | `/security/cases/ediscoveryCases/{id}/custodians/{id}/unifiedGroupSources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource, Remove-MgBetaSecurityCaseEdiscoveryCaseCustodianUnifiedGroupSource |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/updateIndex` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityCaseEdiscoveryCaseCustodianIndex, Update-MgBetaSecurityCaseEdiscoveryCaseCustodianIndex |
| GET | `/security/cases/ediscoveryCases/{id}/custodians/{id}/userSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseCustodianUserSource, Get-MgBetaSecurityCaseEdiscoveryCaseCustodianUserSource |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/{id}/userSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseCustodianUserSource, New-MgBetaSecurityCaseEdiscoveryCaseCustodianUserSource |
| DELETE | `/security/cases/ediscoveryCases/{id}/custodians/{id}/userSources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityCaseEdiscoveryCaseCustodianUserSource, Remove-MgBetaSecurityCaseEdiscoveryCaseCustodianUserSource |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/applyHold` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/removeHold` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/cases/ediscoveryCases/{id}/custodians/updateIndex` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/cases/ediscoverycases/{id}/exportDownload` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoveryCases/{id}/legalHolds` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCaseEdiscoveryCaseLegalHold |
| POST | `/security/cases/ediscoveryCases/{id}/legalHolds` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityCaseEdiscoveryCaseLegalHold |
| GET | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCaseEdiscoveryCaseLegalHold |
| PATCH | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityCaseEdiscoveryCaseLegalHold |
| DELETE | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityCaseEdiscoveryCaseLegalHold |
| POST | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/disablePolicy` | beta | Application, Delegated | Application, Delegated |  | Disable-MgBetaSecurityCaseEdiscoveryCaseLegalHoldPolicy |
| POST | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/enablePolicy` | beta | Application, Delegated | Application, Delegated |  | Enable-MgBetaSecurityCaseEdiscoveryCaseLegalHoldPolicy |
| GET | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/siteSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCaseEdiscoveryCaseLegalHoldSiteSource |
| POST | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/siteSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityCaseEdiscoveryCaseLegalHoldSiteSource |
| DELETE | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/siteSources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityCaseEdiscoveryCaseLegalHoldSiteSource |
| GET | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/userSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCaseEdiscoveryCaseLegalHoldUserSource |
| POST | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/userSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityCaseEdiscoveryCaseLegalHoldUserSource |
| DELETE | `/security/cases/ediscoveryCases/{id}/legalHolds/{id}/userSources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityCaseEdiscoveryCaseLegalHoldUserSource |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseNoncustodialDataSource, New-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSource |
| GET | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseNoncustodialDataSource, Get-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSource |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/{id}/applyHold` | v1.0, beta | Application, Delegated | Application, Delegated |  | Add-MgSecurityCaseEdiscoveryCaseNoncustodialDataSourceHold, Add-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSourceHold |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/{id}/release` | v1.0, beta | Application, Delegated | Application, Delegated |  | Publish-MgSecurityCaseEdiscoveryCaseNoncustodialDataSource, Publish-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSource |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/{id}/removeHold` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityCaseEdiscoveryCaseNoncustodialDataSourceHold, Remove-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSourceHold |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/{id}/updateIndex` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityCaseEdiscoveryCaseNoncustodialDataSourceIndex, Update-MgBetaSecurityCaseEdiscoveryCaseNoncustodialDataSourceIndex |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/applyHold` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/cases/ediscoveryCases/{id}/noncustodialDataSources/removeHold` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/cases/ediscoverycases/{id}/noncustodialdatasources/updateindex` | v1.0, beta | Application, Delegated |  | eDiscovery.ReadWrite.All (Application) |  |
| GET | `/security/cases/ediscoveryCases/{id}/noncustodialSources/{id}/lastIndexOperation` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoveryCases/{id}/operations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseOperation, Get-MgBetaSecurityCaseEdiscoveryCaseOperation |
| GET | `/security/cases/ediscoveryCases/{id}/operations/{id}/microsoft.graph.security.ediscoveryExportOperation/getDownloadUrl` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/cases/ediscoveryCases/{id}/reopen` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReopenSecurityCaseEdiscoveryCase, Invoke-MgBetaReopenSecurityCaseEdiscoveryCase |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseReviewSet, Get-MgBetaSecurityCaseEdiscoveryCaseReviewSet |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseReviewSet, New-MgBetaSecurityCaseEdiscoveryCaseReviewSet |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseReviewSet, Get-MgBetaSecurityCaseEdiscoveryCaseReviewSet |
| PATCH | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityCaseEdiscoveryCaseReviewSet, Update-MgBetaSecurityCaseEdiscoveryCaseReviewSet |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/addToReviewSet` | v1.0, beta | Application, Delegated | Application, Delegated |  | Add-MgSecurityCaseEdiscoveryCaseReviewSetToReviewSet, Add-MgBetaSecurityCaseEdiscoveryCaseReviewSetToReviewSet |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/export` | v1.0, beta | Application, Delegated | Application, Delegated |  | Export-MgSecurityCaseEdiscoveryCaseReviewSet, Export-MgBetaSecurityCaseEdiscoveryCaseReviewSet |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/files` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetFile |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/files/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetFile |
| GET | `/security/cases/ediscoverycases/{id}/reviewsets/{id}/files/{id}/custodian` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetFileCustodian |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/files/{id}/tags/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetFileTag |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/files/{id}/tags/{id}/childTags/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/files/{id}/tags/{id}/parent` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseReviewSetQuery, Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseReviewSetQuery, New-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseReviewSetQuery, Get-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| PATCH | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityCaseEdiscoveryCaseReviewSetQuery, Update-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries/{id}/applyTags` | v1.0, beta | Application, Delegated | Application, Delegated |  | Add-MgSecurityCaseEdiscoveryCaseReviewSetQueryTag, Add-MgBetaSecurityCaseEdiscoveryCaseReviewSetQueryTag |
| POST | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries/{id}/export` | v1.0, beta | Application, Delegated | Application, Delegated |  | Export-MgSecurityCaseEdiscoveryCaseReviewSetQuery, Export-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| GET | `/security/cases/ediscoveryCases/{id}/reviewSets/{id}/queries/{id}/run` | beta | Application, Delegated | Application, Delegated |  | Start-MgBetaSecurityCaseEdiscoveryCaseReviewSetQuery |
| GET | `/security/cases/ediscoveryCases/{id}/searches` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseSearch, Get-MgBetaSecurityCaseEdiscoveryCaseSearch |
| POST | `/security/cases/ediscoveryCases/{id}/searches` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseSearch, New-MgBetaSecurityCaseEdiscoveryCaseSearch |
| GET | `/security/cases/ediscoveryCases/{id}/searches/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseSearch, Get-MgBetaSecurityCaseEdiscoveryCaseSearch |
| PATCH | `/security/cases/ediscoveryCases/{id}/searches/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityCaseEdiscoveryCaseSearch, Update-MgBetaSecurityCaseEdiscoveryCaseSearch |
| DELETE | `/security/cases/ediscoveryCases/{id}/searches/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityCaseEdiscoveryCaseSearch, Remove-MgBetaSecurityCaseEdiscoveryCaseSearch |
| POST | `/security/cases/ediscoveryCases/{id}/searches/{id}/estimateStatistics` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgEstimateSecurityCaseEdiscoveryCaseSearchStatistics, Invoke-MgBetaEstimateSecurityCaseEdiscoveryCaseSearchStatistics |
| POST | `/security/cases/ediscoveryCases/{id}/searches/{id}/exportReport` | v1.0, beta | Application, Delegated | Application, Delegated |  | Export-MgSecurityCaseEdiscoveryCaseSearchReport, Export-MgBetaSecurityCaseEdiscoveryCaseSearchReport |
| POST | `/security/cases/ediscoveryCases/{id}/searches/{id}/exportResult` | v1.0, beta | Application, Delegated | Application, Delegated |  | Export-MgSecurityCaseEdiscoveryCaseSearchResult, Export-MgBetaSecurityCaseEdiscoveryCaseSearchResult |
| GET | `/security/cases/ediscoveryCases/{id}/searches/{id}/lastEstimateStatisticsOperation` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseSearchLastEstimateStatisticsOperation, Get-MgBetaSecurityCaseEdiscoveryCaseSearchLastEstimateStatisticsOperation |
| GET | `/security/cases/ediscoveryCases/{id}/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseSetting, Get-MgBetaSecurityCaseEdiscoveryCaseSetting |
| GET | `/security/cases/ediscoveryCases/{id}/tags` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseTag, Get-MgBetaSecurityCaseEdiscoveryCaseTag |
| POST | `/security/cases/ediscoveryCases/{id}/tags` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityCaseEdiscoveryCaseTag, New-MgBetaSecurityCaseEdiscoveryCaseTag |
| GET | `/security/cases/ediscoveryCases/{id}/tags/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityCaseEdiscoveryCaseTag, Get-MgBetaSecurityCaseEdiscoveryCaseTag |
| PATCH | `/security/cases/ediscoveryCases/{id}/tags/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityCaseEdiscoveryCaseTag, Update-MgBetaSecurityCaseEdiscoveryCaseTag |
| DELETE | `/security/cases/ediscoveryCases/{id}/tags/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSecurityCaseEdiscoveryCaseTag, Remove-MgBetaSecurityCaseEdiscoveryCaseTag |
| GET | `/security/cases/ediscoveryCases/{id}/tags/asHierarchy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgAsSecurityCaseEdiscoveryCaseTagHierarchy, Invoke-MgBetaAsSecurityCaseEdiscoveryCaseTagHierarchy |
| GET | `security/cases/ediscoveryCases/{id}/caseMembers` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `security/cases/ediscoveryCases/{id}/caseMembers` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `security/cases/ediscoveryCases/{id}/caseMembers/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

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
- [ediscoveryReviewSet](https://learn.microsoft.com/graph/api/resources/security-ediscoveryreviewset?view=graph-rest-1.0)
- [ediscoveryReviewSetQuery](https://learn.microsoft.com/graph/api/resources/security-ediscoveryreviewsetquery?view=graph-rest-1.0)
- [ediscoveryReviewTag](https://learn.microsoft.com/graph/api/resources/security-ediscoveryreviewtag?view=graph-rest-1.0)
- [ediscoverySearch](https://learn.microsoft.com/graph/api/resources/security-ediscoverysearch?view=graph-rest-1.0)
- [ediscoverySearchExportOperation](https://learn.microsoft.com/graph/api/resources/security-ediscoverysearchexportoperation?view=graph-rest-1.0)
- [siteSource](https://learn.microsoft.com/graph/api/resources/security-sitesource?view=graph-rest-1.0)
- [unifiedGroupSource](https://learn.microsoft.com/graph/api/resources/security-unifiedgroupsource?view=graph-rest-1.0)
- [userSource](https://learn.microsoft.com/graph/api/resources/security-usersource?view=graph-rest-1.0)
