# ThreatIntelligence.Read.All

> Allows the app to read threat intelligence information, such as indicators, observations, and articles, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ThreatIntelligence.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read all Threat Intelligence Information
- Description: Allows the app to read threat intelligence information, such as indicators, observations, and and articles, without a signed in user.
- ID: e0b77adb-e790-44a3-b0a0-257d06303687
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all threat intelligence information
- Description: Allows the app to read threat intelligence information, such as indicators, observations, and articles, on behalf of the signed-in user.
- ID: f266d9c0-ccb9-4fb8-a228-01ac0d8d6627
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (43)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/threatIntelligence/articleIndicators/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceArticleIndicator, Get-MgBetaSecurityThreatIntelligenceArticleIndicator |
| GET | `/security/threatIntelligence/articles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceArticle, Get-MgBetaSecurityThreatIntelligenceArticle |
| GET | `/security/threatIntelligence/articles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceArticle, Get-MgBetaSecurityThreatIntelligenceArticle |
| GET | `/security/threatIntelligence/articles/{id}/indicators` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatIntelligence/hostComponents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostComponent, Get-MgBetaSecurityThreatIntelligenceHostComponent |
| GET | `/security/threatIntelligence/hostCookies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostCookie, Get-MgBetaSecurityThreatIntelligenceHostCookie |
| GET | `/security/threatIntelligence/hostPairs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostPair, Get-MgBetaSecurityThreatIntelligenceHostPair |
| GET | `/security/threatIntelligence/hostPorts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostPort, Get-MgBetaSecurityThreatIntelligenceHostPort |
| GET | `/security/threatIntelligence/hosts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHost, Get-MgBetaSecurityThreatIntelligenceHost |
| GET | `/security/threatIntelligence/hosts/{id}/childHostPairs` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostChildHostPair, Get-MgBetaSecurityThreatIntelligenceHostChildHostPair |
| GET | `/security/threatIntelligence/hosts/{id}/components` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatIntelligence/hosts/{id}/cookies` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatIntelligence/hosts/{id}/hostPairs` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatIntelligence/hosts/{id}/parentHostPairs` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostParentHostPair, Get-MgBetaSecurityThreatIntelligenceHostParentHostPair |
| GET | `/security/threatIntelligence/hosts/{id}/passiveDns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostPassiveDns, Get-MgBetaSecurityThreatIntelligenceHostPassiveDns |
| GET | `/security/threatIntelligence/hosts/{id}/passiveDnsReverse` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostPassiveDnsReverse, Get-MgBetaSecurityThreatIntelligenceHostPassiveDnsReverse |
| GET | `/security/threatIntelligence/hosts/{id}/ports` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatIntelligence/hosts/{id}/reputation` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostReputation, Get-MgBetaSecurityThreatIntelligenceHostReputation |
| GET | `/security/threatIntelligence/hosts/{id}/sslCertificates` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatIntelligence/hosts/{id}/subdomains` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostSubdomain, Get-MgBetaSecurityThreatIntelligenceHostSubdomain |
| GET | `/security/threatIntelligence/hosts/{id}/trackers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatIntelligence/hosts/{id}/whois` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostWhoi, Get-MgBetaSecurityThreatIntelligenceHostWhoi |
| GET | `/security/threatIntelligence/hosts/{id}/whois/history` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatIntelligence/hostSslCertificates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostSslCertificate, Get-MgBetaSecurityThreatIntelligenceHostSslCertificate |
| GET | `/security/threatIntelligence/hostTrackers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceHostTracker, Get-MgBetaSecurityThreatIntelligenceHostTracker |
| GET | `/security/threatIntelligence/intelligenceProfileIndicators/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceProfileIndicator, Get-MgBetaSecurityThreatIntelligenceProfileIndicator |
| GET | `/security/threatintelligence/intelprofileindicators/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatIntelligence/intelProfiles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceIntelProfile, Get-MgBetaSecurityThreatIntelligenceIntelProfile |
| GET | `/security/threatIntelligence/intelProfiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceIntelProfile, Get-MgBetaSecurityThreatIntelligenceIntelProfile |
| GET | `/security/threatIntelligence/intelProfiles/{id}/indicators` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceIntelProfileIndicator, Get-MgBetaSecurityThreatIntelligenceIntelProfileIndicator |
| GET | `/security/threatIntelligence/passiveDnsRecords/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligencePassiveDnsRecord, Get-MgBetaSecurityThreatIntelligencePassiveDnsRecord |
| GET | `/security/threatIntelligence/sslCertificates` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityThreatIntelligenceSslCertificate |
| GET | `/security/threatIntelligence/sslCertificates?$search="{id}:{id}"` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceSslCertificate |
| GET | `/security/threatIntelligence/sslCertificates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceSslCertificate, Get-MgBetaSecurityThreatIntelligenceSslCertificate |
| GET | `/security/threatIntelligence/subdomains/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceSubdomain, Get-MgBetaSecurityThreatIntelligenceSubdomain |
| GET | `/security/threatIntelligence/vulnerabilities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceVulnerability, Get-MgBetaSecurityThreatIntelligenceVulnerability |
| GET | `/security/threatIntelligence/vulnerabilities/{id}/components` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceVulnerabilityComponent, Get-MgBetaSecurityThreatIntelligenceVulnerabilityComponent |
| GET | `/security/threatIntelligence/vulnerabilities/{id}/components/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceVulnerabilityComponent, Get-MgBetaSecurityThreatIntelligenceVulnerabilityComponent |
| GET | `/security/threatIntelligence/whoisHistoryRecord/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatIntelligence/whoisRecords?$search="{id}"` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceWhoisRecord, Get-MgBetaSecurityThreatIntelligenceWhoisRecord |
| GET | `/security/threatIntelligence/whoisRecords/{id}/history` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityThreatIntelligenceWhoisRecordHistory, Get-MgBetaSecurityThreatIntelligenceWhoisRecordHistory |
| GET | `https://graph.microsoft.com/v1.0/security/auditLog/queries/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `security/threatIntelligence/sslCertificates/{id}/relatedHosts` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [article](https://learn.microsoft.com/graph/api/resources/security-article?view=graph-rest-1.0)
- [articleIndicator](https://learn.microsoft.com/graph/api/resources/security-articleindicator?view=graph-rest-1.0)
- [auditLogQuery](https://learn.microsoft.com/graph/api/resources/security-auditlogquery?view=graph-rest-1.0)
- [host](https://learn.microsoft.com/graph/api/resources/security-host?view=graph-rest-1.0)
- [hostComponent](https://learn.microsoft.com/graph/api/resources/security-hostcomponent?view=graph-rest-1.0)
- [hostCookie](https://learn.microsoft.com/graph/api/resources/security-hostcookie?view=graph-rest-1.0)
- [hostname](https://learn.microsoft.com/graph/api/resources/security-hostname?view=graph-rest-1.0)
- [hostPair](https://learn.microsoft.com/graph/api/resources/security-hostpair?view=graph-rest-1.0)
- [hostPort](https://learn.microsoft.com/graph/api/resources/security-hostport?view=graph-rest-1.0)
- [hostReputation](https://learn.microsoft.com/graph/api/resources/security-hostreputation?view=graph-rest-1.0)
- [hostSslCertificate](https://learn.microsoft.com/graph/api/resources/security-hostsslcertificate?view=graph-rest-1.0)
- [hostTracker](https://learn.microsoft.com/graph/api/resources/security-hosttracker?view=graph-rest-1.0)
- [intelligenceProfile](https://learn.microsoft.com/graph/api/resources/security-intelligenceprofile?view=graph-rest-1.0)
- [intelligenceProfileIndicator](https://learn.microsoft.com/graph/api/resources/security-intelligenceprofileindicator?view=graph-rest-1.0)
- [ipAddress](https://learn.microsoft.com/graph/api/resources/security-ipaddress?view=graph-rest-1.0)
- [passiveDnsRecord](https://learn.microsoft.com/graph/api/resources/security-passivednsrecord?view=graph-rest-1.0)
- [sslCertificate](https://learn.microsoft.com/graph/api/resources/security-sslcertificate?view=graph-rest-1.0)
- [sslCertificateEntity](https://learn.microsoft.com/graph/api/resources/security-sslcertificateentity?view=graph-rest-1.0)
- [subdomain](https://learn.microsoft.com/graph/api/resources/security-subdomain?view=graph-rest-1.0)
- [vulnerability](https://learn.microsoft.com/graph/api/resources/security-vulnerability?view=graph-rest-1.0)
- [vulnerabilityComponent](https://learn.microsoft.com/graph/api/resources/security-vulnerabilitycomponent?view=graph-rest-1.0)
- [whoisContact](https://learn.microsoft.com/graph/api/resources/security-whoiscontact?view=graph-rest-1.0)
- [whoisHistoryRecord](https://learn.microsoft.com/graph/api/resources/security-whoishistoryrecord?view=graph-rest-1.0)
- [whoisRecord](https://learn.microsoft.com/graph/api/resources/security-whoisrecord?view=graph-rest-1.0)
