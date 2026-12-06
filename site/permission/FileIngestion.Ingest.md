# FileIngestion.Ingest

> Allows the app to ingest SharePoint and OneDrive content to make it available in the search index, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/FileIngestion.Ingest.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Ingest SharePoint and OneDrive content to make it available in the search index
- Description: Allows the app to ingest SharePoint and OneDrive content to make it available in the search index, without a signed-in user.
- ID: 65891b00-2fd9-4e33-be27-04a53132e3df
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/rp/onpremises/spoons/api/v1/ingest('{id}')` | beta | Application | Application |  |  |
| PATCH | `/rp/onpremises/spoons/api/v1/ingest('{id}')` | beta | Application | Application |  |  |
| DELETE | `/rp/onpremises/spoons/api/v1/ingest('{id}')` | beta | Application | Application |  |  |
