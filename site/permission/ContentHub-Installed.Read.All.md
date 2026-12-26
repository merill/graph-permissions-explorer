# ContentHub-Installed.Read.All

> Allows the app to read which Content Hub security content packages and package-scoped content items your organization has installed and at what versions, on behalf of the signed-in user. Does not grant access to the published catalog or the ability to install, update, or remove installed content.

Source: https://graphpermissions.merill.net/permission/ContentHub-Installed.Read.All.html
Data checked: 2026-12-26

## Permission types

### Application

- Display name: Read Content Hub installed packages
- Description: Allows the app to read which Content Hub security content packages and package-scoped content items the organization has installed and at what versions, without a signed-in user. Does not grant access to the published catalog or the ability to install, update, or remove installed content.
- ID: cc44d51e-040e-4631-a93a-1982ea54b428
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read Content Hub installed packages
- Description: Allows the app to read which Content Hub security content packages and package-scoped content items your organization has installed and at what versions, on behalf of the signed-in user. Does not grant access to the published catalog or the ability to install, update, or remove installed content.
- ID: 324ffa40-1e6c-4101-8757-802306798c4d
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/contentManagement/installedPackageContents` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/contentManagement/installedPackages` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/contentManagement/installedPackages/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/contentManagement/installedPackages/{id}/contents` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/contentManagement/installedPackages/{id}/contents/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [contentPackage](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-contentpackage?view=graph-rest-1.0)
- [installedContentItem](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-installedcontentitem?view=graph-rest-1.0)
- [installedPackage](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-1.0)
