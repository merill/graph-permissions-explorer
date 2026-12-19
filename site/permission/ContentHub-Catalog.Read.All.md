# ContentHub-Catalog.Read.All

> Allows the app to read the Content Hub catalog of published security content packages and the content items they ship, on behalf of the signed-in user. Does not grant access to what your organization has installed.

Source: https://graphpermissions.merill.net/permission/ContentHub-Catalog.Read.All.html
Data checked: 2026-12-19

## Permission types

### Application

- Display name: Read the Content Hub catalog
- Description: Allows the app to read the Content Hub catalog of published security content packages and the content items they ship, without a signed-in user. Does not grant access to what the organization has installed.
- ID: 73fac914-e726-4af5-9a46-62f65f7b0a8b
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read the Content Hub catalog
- Description: Allows the app to read the Content Hub catalog of published security content packages and the content items they ship, on behalf of the signed-in user. Does not grant access to what your organization has installed.
- ID: 31da6e02-bb98-49de-b898-6c4017bf4d80
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/contentManagement/packageContents` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/contentManagement/packages` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/contentManagement/packages/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/contentManagement/packages/{id}/contents` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/contentManagement/packages/{id}/contents/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [contentItem](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-contentitem?view=graph-rest-1.0)
- [contentPackage](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-contentpackage?view=graph-rest-1.0)
