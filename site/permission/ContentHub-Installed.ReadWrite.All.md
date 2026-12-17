# ContentHub-Installed.ReadWrite.All

> Allows the app to read which Content Hub security content packages and content items your organization has installed, and to create, update, and delete installed packages and package-scoped content items in your organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ContentHub-Installed.ReadWrite.All.html
Data checked: 2026-12-17

## Permission types

### Application

- Display name: Read and write Content Hub installed packages
- Description: Allows the app to read which Content Hub security content packages and content items the organization has installed, and to create, update, and delete installed packages and package-scoped content items in the organization, without a signed-in user.
- ID: 0c6404f6-8e7a-413b-adc0-e9b750d959c8
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write Content Hub installed packages
- Description: Allows the app to read which Content Hub security content packages and content items your organization has installed, and to create, update, and delete installed packages and package-scoped content items in your organization, on behalf of the signed-in user.
- ID: 6e84bce8-6b4b-4249-80b9-04fe0dc4ca08
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/contentManagement/installedPackageContents` | beta | Application, Delegated |  | ContentHub-Installed.Read.All (Application) |  |
| GET | `/security/contentManagement/installedPackages` | beta | Application, Delegated |  | ContentHub-Installed.Read.All (Application) |  |
| GET | `/security/contentManagement/installedPackages/{id}` | beta | Application, Delegated |  | ContentHub-Installed.Read.All (Application) |  |
| PATCH | `/security/contentManagement/installedPackages/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/contentManagement/installedPackages/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/contentManagement/installedPackages/{id}/contents` | beta | Application, Delegated |  | ContentHub-Installed.Read.All (Application) |  |
| GET | `/security/contentManagement/installedPackages/{id}/contents/{id}` | beta | Application, Delegated |  | ContentHub-Installed.Read.All (Application) |  |
| PATCH | `/security/contentManagement/installedPackages/{id}/contents/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/contentManagement/installedPackages/{id}/contents/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [contentItem](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-contentitem?view=graph-rest-1.0)
- [contentPackage](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-contentpackage?view=graph-rest-1.0)
- [installedContentItem](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-installedcontentitem?view=graph-rest-1.0)
- [installedPackage](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-1.0)
