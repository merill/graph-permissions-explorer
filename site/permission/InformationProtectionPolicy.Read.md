# InformationProtectionPolicy.Read

> Allows an app to read information protection sensitivity labels and label policy settings, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/InformationProtectionPolicy.Read.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read user sensitivity labels and label policies.
- Description: Allows an app to read information protection sensitivity labels and label policy settings, on behalf of the signed-in user.
- ID: 4ad84827-5578-4e18-ad7a-86530b12f884
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (37)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/informationprotection/policy/labels` | beta | Delegated | Delegated |  | Get-MgBetaInformationProtectionPolicyLabel |
| GET | `/informationprotection/policy/labels/{id}` | beta | Delegated | Delegated |  | Get-MgBetaInformationProtectionPolicyLabel |
| POST | `/informationprotection/policy/labels/{id}/evaluateclassificationresults` | beta | Delegated | Delegated |  |  |
| POST | `/informationProtection/policy/labels/evaluateClassificationResults` | beta | Delegated | Delegated |  | Test-MgBetaInformationProtectionPolicyLabelClassificationResult |
| POST | `/informationProtection/policy/labels/evaluateRemoval` | beta | Delegated | Delegated |  | Test-MgBetaInformationProtectionPolicyLabelRemoval |
| POST | `/informationprotection/policy/labels/extractLabel` | beta | Delegated | Delegated |  | Invoke-MgBetaExtractInformationProtectionPolicyLabel |
| GET | `/me/informationProtection/policy/labels` | beta | Delegated | Delegated |  | Get-MgBetaUserInformationProtectionPolicyLabel |
| GET | `/me/informationProtection/policy/labels/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserInformationProtectionPolicyLabel |
| POST | `/me/informationprotection/policy/labels/evaluateapplication` | beta | Delegated | Delegated |  | Test-MgBetaUserInformationProtectionPolicyLabelApplication |
| GET | `/me/security/informationProtection/labelPolicySettings` | beta | Delegated | Delegated |  | Get-MgBetaUserSecurityInformationProtectionLabelPolicySetting |
| GET | `/me/security/informationProtection/sensitivityLabels` | beta | Delegated | Delegated |  | Get-MgBetaUserSecurityInformationProtectionSensitivityLabel |
| GET | `/me/security/informationProtection/sensitivityLabels/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserSecurityInformationProtectionSensitivityLabel |
| POST | `/me/security/informationProtection/sensitivityLabels/evaluateApplication` | beta | Delegated | Delegated |  | Test-MgBetaUserSecurityInformationProtectionSensitivityLabelApplication |
| POST | `/me/security/informationProtection/sensitivityLabels/evaluateClassificationResults` | beta | Delegated | Delegated |  | Test-MgBetaUserSecurityInformationProtectionSensitivityLabelClassificationResult |
| POST | `/me/security/informationProtection/sensitivityLabels/evaluateRemoval` | beta | Delegated | Delegated |  | Test-MgBetaUserSecurityInformationProtectionSensitivityLabelRemoval |
| POST | `/me/security/informationProtection/sensitivityLabels/extractContentLabel` | beta | Delegated | Delegated |  | Invoke-MgBetaExtractUserSecurityInformationProtectionSensitivityLabelContentLabel |
| GET | `/security/informationprotection/labelpolicysettings` | beta | Delegated | Delegated |  | Get-MgBetaSecurityInformationProtectionLabelPolicySetting |
| GET | `/security/informationprotection/sensitivitylabels` | beta | Delegated | Delegated |  | Get-MgBetaSecurityInformationProtectionSensitivityLabel |
| GET | `/security/informationprotection/sensitivitylabels/{id}` | beta | Delegated | Delegated |  | Get-MgBetaSecurityInformationProtectionSensitivityLabel |
| POST | `/security/informationprotection/sensitivitylabels/evaluateapplication` | beta | Delegated | Delegated |  | Test-MgBetaSecurityInformationProtectionSensitivityLabelApplication |
| GET | `/users/{id}/informationProtection/policy/labels` | beta | Delegated | Delegated |  | Get-MgBetaUserInformationProtectionPolicyLabel |
| GET | `/users/{id}/informationProtection/policy/labels/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserInformationProtectionPolicyLabel |
| POST | `/users/{id}/informationProtection/policy/labels/evaluateApplication` | beta | Delegated | Delegated |  | Test-MgBetaUserInformationProtectionPolicyLabelApplication |
| GET | `/users/{id}/security/informationProtection/labelPolicySettings` | beta | Delegated | Delegated |  | Get-MgBetaUserSecurityInformationProtectionLabelPolicySetting |
| GET | `/users/{id}/security/informationProtection/sensitivityLabels` | beta | Delegated | Delegated |  | Get-MgBetaUserSecurityInformationProtectionSensitivityLabel |
| GET | `/users/{id}/security/informationProtection/sensitivityLabels/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserSecurityInformationProtectionSensitivityLabel |
| POST | `/users/{id}/security/informationProtection/sensitivityLabels/evaluateApplication` | beta | Delegated | Delegated |  | Test-MgBetaUserSecurityInformationProtectionSensitivityLabelApplication |
| POST | `/users/{id}/security/informationProtection/sensitivityLabels/evaluateClassificationResults` | beta | Delegated | Delegated |  | Test-MgBetaUserSecurityInformationProtectionSensitivityLabelClassificationResult |
| POST | `/users/{id}/security/informationProtection/sensitivityLabels/evaluateRemoval` | beta | Delegated | Delegated |  | Test-MgBetaUserSecurityInformationProtectionSensitivityLabelRemoval |
| POST | `/users/{id}/security/informationProtection/sensitivityLabels/extractContentLabel` | beta | Delegated | Delegated |  | Invoke-MgBetaExtractUserSecurityInformationProtectionSensitivityLabelContentLabel |
| POST | `/users/me/security/informationprotection/sensitivitylabels/evaluateclassificationresults` | beta | Delegated | Delegated |  |  |
| POST | `/users/me/security/informationprotection/sensitivitylabels/evaluateremoval` | beta | Delegated | Delegated |  |  |
| POST | `/users/me/security/informationprotection/sensitivitylabels/extractcontentlabel` | beta | Delegated | Delegated |  |  |
| POST | `/users/security/informationprotection/sensitivitylabels/evaluateclassificationresults` | beta | Delegated | Delegated |  |  |
| POST | `/users/security/informationprotection/sensitivitylabels/evaluateremoval` | beta | Delegated | Delegated |  |  |
| POST | `/users/security/informationprotection/sensitivitylabels/extractcontentlabel` | beta | Delegated | Delegated |  |  |
| POST | `me/informationProtection/policy/labels/evaluateApplication` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [addcontentfooteraction](https://learn.microsoft.com/graph/api/resources/addcontentfooteraction?view=graph-rest-1.0)
- [addcontentheaderaction](https://learn.microsoft.com/graph/api/resources/addcontentheaderaction?view=graph-rest-1.0)
- [applylabelaction](https://learn.microsoft.com/graph/api/resources/applylabelaction?view=graph-rest-1.0)
- [classificationresult](https://learn.microsoft.com/graph/api/resources/classificationresult?view=graph-rest-1.0)
- [contentinfo](https://learn.microsoft.com/graph/api/resources/contentinfo?view=graph-rest-1.0)
- [customaction](https://learn.microsoft.com/graph/api/resources/customaction?view=graph-rest-1.0)
- [downgradejustification](https://learn.microsoft.com/graph/api/resources/downgradejustification?view=graph-rest-1.0)
- [informationprotectionaction](https://learn.microsoft.com/graph/api/resources/informationprotectionaction?view=graph-rest-1.0)
- [informationprotectioncontentlabel](https://learn.microsoft.com/graph/api/resources/informationprotectioncontentlabel?view=graph-rest-1.0)
- [informationprotectionlabel](https://learn.microsoft.com/graph/api/resources/informationprotectionlabel?view=graph-rest-1.0)
- [justifyaction](https://learn.microsoft.com/graph/api/resources/justifyaction?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/keyvaluepair?view=graph-rest-1.0)
- [labelingoptions](https://learn.microsoft.com/graph/api/resources/labelingoptions?view=graph-rest-1.0)
- [metadataaction](https://learn.microsoft.com/graph/api/resources/metadataaction?view=graph-rest-1.0)
- [protectadhocaction](https://learn.microsoft.com/graph/api/resources/protectadhocaction?view=graph-rest-1.0)
- [protectdonotforwardaction](https://learn.microsoft.com/graph/api/resources/protectdonotforwardaction?view=graph-rest-1.0)
- [recommendlabelaction](https://learn.microsoft.com/graph/api/resources/recommendlabelaction?view=graph-rest-1.0)
- [removecontentfooteraction](https://learn.microsoft.com/graph/api/resources/removecontentfooteraction?view=graph-rest-1.0)
- [removecontentheaderaction](https://learn.microsoft.com/graph/api/resources/removecontentheaderaction?view=graph-rest-1.0)
- [removeprotectionaction](https://learn.microsoft.com/graph/api/resources/removeprotectionaction?view=graph-rest-1.0)
- [removewatermarkaction](https://learn.microsoft.com/graph/api/resources/removewatermarkaction?view=graph-rest-1.0)
- [addContentFooterAction](https://learn.microsoft.com/graph/api/resources/security-addcontentfooteraction?view=graph-rest-1.0)
- [addContentHeaderAction](https://learn.microsoft.com/graph/api/resources/security-addcontentheaderaction?view=graph-rest-1.0)
- [addWatermarkAction](https://learn.microsoft.com/graph/api/resources/security-addwatermarkaction?view=graph-rest-1.0)
- [applyLabelAction](https://learn.microsoft.com/graph/api/resources/security-applylabelaction?view=graph-rest-1.0)
- [classificationResult](https://learn.microsoft.com/graph/api/resources/security-classificationresult?view=graph-rest-1.0)
- [contentInfo](https://learn.microsoft.com/graph/api/resources/security-contentinfo?view=graph-rest-1.0)
- [contentLabel](https://learn.microsoft.com/graph/api/resources/security-contentlabel?view=graph-rest-1.0)
- [customAction](https://learn.microsoft.com/graph/api/resources/security-customaction?view=graph-rest-1.0)
- [downgradeJustification](https://learn.microsoft.com/graph/api/resources/security-downgradejustification?view=graph-rest-1.0)
- [informationProtectionAction](https://learn.microsoft.com/graph/api/resources/security-informationprotectionaction?view=graph-rest-1.0)
- [informationProtectionPolicySetting](https://learn.microsoft.com/graph/api/resources/security-informationprotectionpolicysetting?view=graph-rest-1.0)
- [justifyAction](https://learn.microsoft.com/graph/api/resources/security-justifyaction?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/security-keyvaluepair?view=graph-rest-1.0)
- [labelingOptions](https://learn.microsoft.com/graph/api/resources/security-labelingoptions?view=graph-rest-1.0)
- [metadataAction](https://learn.microsoft.com/graph/api/resources/security-metadataaction?view=graph-rest-1.0)
- [protectAdhocAction](https://learn.microsoft.com/graph/api/resources/security-protectadhocaction?view=graph-rest-1.0)
- [protectByTemplateAction](https://learn.microsoft.com/graph/api/resources/security-protectbytemplateaction?view=graph-rest-1.0)
- [protectDoNotForwardAction](https://learn.microsoft.com/graph/api/resources/security-protectdonotforwardaction?view=graph-rest-1.0)
- [recommendLabelAction](https://learn.microsoft.com/graph/api/resources/security-recommendlabelaction?view=graph-rest-1.0)
- [removeContentFooterAction](https://learn.microsoft.com/graph/api/resources/security-removecontentfooteraction?view=graph-rest-1.0)
- [removeContentHeaderAction](https://learn.microsoft.com/graph/api/resources/security-removecontentheaderaction?view=graph-rest-1.0)
- [removeProtectionAction](https://learn.microsoft.com/graph/api/resources/security-removeprotectionaction?view=graph-rest-1.0)
- [removeWatermarkAction](https://learn.microsoft.com/graph/api/resources/security-removewatermarkaction?view=graph-rest-1.0)
- [sensitivityLabel](https://learn.microsoft.com/graph/api/resources/security-sensitivitylabel?view=graph-rest-1.0)
