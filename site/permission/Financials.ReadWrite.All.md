# Financials.ReadWrite.All

> Allows the app to read and write financials data on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Financials.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write financials data
- Description: Allows the app to read and write financials data on behalf of the signed-in user.
- ID: f534bf13-55d4-45a9-8f3c-c92fe64d6131
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (82)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/financials/companies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompany |
| GET | `/financials/companies/{id}/accounts/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyAccount |
| GET | `/financials/companies/{id}/agedAccountsPayable` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyAgedAccountPayable |
| GET | `/financials/companies/{id}/agedAccountsReceivable` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyAgedAccountReceivable |
| GET | `/financials/companies/{id}/companyInformation/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyInformation |
| PATCH | `/financials/companies/{id}/companyInformation/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyInformation |
| POST | `/financials/companies/{id}/countriesRegions` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyCountryRegion |
| GET | `/financials/companies/{id}/countriesRegions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyCountryRegion |
| PATCH | `/financials/companies/{id}/countriesRegions/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyCountryRegion |
| DELETE | `/financials/companies/{id}/countriesRegions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyCountryRegion |
| POST | `/financials/companies/{id}/currencies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyCurrency |
| GET | `/financials/companies/{id}/currencies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyCurrency |
| PATCH | `/financials/companies/{id}/currencies/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyCurrency |
| DELETE | `/financials/companies/{id}/currencies/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyCurrency |
| POST | `/financials/companies/{id}/customerPaymentJournals` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyCustomerPaymentJournal |
| POST | `/financials/companies/{id}/customerpaymentjournals/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/financials/companies/{id}/customerPaymentJournals/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyCustomerPaymentJournal |
| PATCH | `/financials/companies/{id}/customerPaymentJournals/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyCustomerPaymentJournal |
| DELETE | `/financials/companies/{id}/customerPaymentJournals/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyCustomerPaymentJournal |
| POST | `/financials/companies/{id}/customerPaymentJournals/{id}/customerPayments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyCustomerPaymentJournalCustomerPayment |
| POST | `/financials/companies/{id}/customerpaymentjournals/{id}/customerpayments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/financials/companies/{id}/customerPaymentJournals/{id}/customerPayments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyCustomerPaymentJournalCustomerPayment |
| PATCH | `/financials/companies/{id}/customerPaymentJournals/{id}/customerPayments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyCustomerPaymentJournalCustomerPayment |
| DELETE | `/financials/companies/{id}/customerPaymentJournals/{id}/customerPayments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyCustomerPaymentJournalCustomerPayment |
| POST | `/financials/companies/{id}/customers` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyCustomer |
| GET | `/financials/companies/{id}/customers/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyCustomer |
| PATCH | `/financials/companies/{id}/customers/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyCustomer |
| DELETE | `/financials/companies/{id}/customers/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyCustomer |
| GET | `/financials/companies/{id}/dimensions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyDimension |
| GET | `/financials/companies/{id}/dimensions/{id}/dimensionValues/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/financials/companies/{id}/employees` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyEmployee |
| GET | `/financials/companies/{id}/employees/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyEmployee |
| PATCH | `/financials/companies/{id}/employees/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyEmployee |
| DELETE | `/financials/companies/{id}/employees/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyEmployee |
| GET | `/financials/companies/{id}/generalLedgerEntries/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyGeneralLedgerEntry |
| POST | `/financials/companies/{id}/itemCategories` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyItemCategory |
| GET | `/financials/companies/{id}/itemCategories/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyItemCategory |
| PATCH | `/financials/companies/{id}/itemCategories/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyItemCategory |
| DELETE | `/financials/companies/{id}/itemCategories/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyItemCategory |
| POST | `/financials/companies/{id}/items` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyItem |
| GET | `/financials/companies/{id}/items/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyItem |
| PATCH | `/financials/companies/{id}/items/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyItem |
| DELETE | `/financials/companies/{id}/items/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyItem |
| POST | `/financials/companies/{id}/journals` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyJournal |
| GET | `/financials/companies/{id}/journals/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyJournal |
| POST | `/financials/companies/{id}/journals/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/financials/companies/{id}/journals/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyJournal |
| DELETE | `/financials/companies/{id}/journals/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyJournal |
| POST | `/financials/companies/{id}/journals/{id}/journalLines` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/financials/companies/{id}/journals/{id}/journallines/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/financials/companies/{id}/journals/{id}/journalLines/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/financials/companies/{id}/journals/{id}/journalLines/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/financials/companies/{id}/journals/{id}/journalLines/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/financials/companies/{id}/paymentMethods` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyPaymentMethod |
| GET | `/financials/companies/{id}/paymentMethods/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyPaymentMethod |
| PATCH | `/financials/companies/{id}/paymentMethods/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyPaymentMethod |
| DELETE | `/financials/companies/{id}/paymentMethods/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyPaymentMethod |
| POST | `/financials/companies/{id}/paymentTerms` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyPaymentTerm |
| GET | `/financials/companies/{id}/paymentTerms/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyPaymentTerm |
| PATCH | `/financials/companies/{id}/paymentTerms/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyPaymentTerm |
| DELETE | `/financials/companies/{id}/paymentTerms/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyPaymentTerm |
| POST | `/financials/companies/{id}/shipmentMethods` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyShipmentMethod |
| GET | `/financials/companies/{id}/shipmentMethods/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyShipmentMethod |
| PATCH | `/financials/companies/{id}/shipmentMethods/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyShipmentMethod |
| DELETE | `/financials/companies/{id}/shipmentMethods/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyShipmentMethod |
| POST | `/financials/companies/{id}/taxAreas` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyTaxArea |
| POST | `/financials/companies/{id}/taxareas/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/financials/companies/{id}/taxAreas/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyTaxArea |
| PATCH | `/financials/companies/{id}/taxAreas/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyTaxArea |
| DELETE | `/financials/companies/{id}/taxAreas/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyTaxArea |
| POST | `/financials/companies/{id}/taxGroups` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyTaxGroup |
| GET | `/financials/companies/{id}/taxGroups/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyTaxGroup |
| PATCH | `/financials/companies/{id}/taxGroups/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyTaxGroup |
| DELETE | `/financials/companies/{id}/taxGroups/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyTaxGroup |
| POST | `/financials/companies/{id}/unitsOfMeasure` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyUnitOfMeasure |
| GET | `/financials/companies/{id}/unitsOfMeasure/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyUnitOfMeasure |
| PATCH | `/financials/companies/{id}/unitsOfMeasure/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyUnitOfMeasure |
| DELETE | `/financials/companies/{id}/unitsOfMeasure/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyUnitOfMeasure |
| POST | `/financials/companies/{id}/vendors` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaFinancialCompanyVendor |
| GET | `/financials/companies/{id}/vendors/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaFinancialCompanyVendor |
| PATCH | `/financials/companies/{id}/vendors/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaFinancialCompanyVendor |
| DELETE | `/financials/companies/{id}/vendors/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaFinancialCompanyVendor |

## Data it exposes

- [company](https://learn.microsoft.com/graph/api/resources/dynamics-companies?view=graph-rest-1.0)
- [customer](https://learn.microsoft.com/graph/api/resources/dynamics-customer?view=graph-rest-1.0)
- [item](https://learn.microsoft.com/graph/api/resources/dynamics-item?view=graph-rest-1.0)
- [paymentTerm](https://learn.microsoft.com/graph/api/resources/dynamics-paymentterms?view=graph-rest-1.0)
