# Bookings.Manage.All

> Allows an app to read, write and manage bookings appointments, businesses, customers, services, and staff on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Bookings.Manage.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Manage bookings information
- Description: Allows an app to read, write and manage bookings appointments, businesses, customers, services, and staff on behalf of the signed-in user.
- ID: 6b22000a-1228-42ec-88db-b8c00399aecb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage bookings information
- Description: Allows an app to read, write and manage bookings appointments, businesses, customers, services, and staff on behalf of the signed-in user.
- ID: 7f36b48e-542f-4d3b-9bcb-8406f0ab9fdb
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (74)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/bookingbusinesses` | beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBetaBookingBusiness |
| POST | `/bookingbusinesses` | beta | Delegated | Delegated |  | New-MgBetaBookingBusiness |
| GET | `/bookingbusinesses/{id}` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBetaBookingBusiness |
| PATCH | `/bookingbusinesses/{id}` | beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | Update-MgBetaBookingBusiness |
| DELETE | `/bookingbusinesses/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaBookingBusiness |
| GET | `/bookingbusinesses/{id}/appointments` | beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBetaBookingBusinessAppointment |
| POST | `/bookingbusinesses/{id}/appointments` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | New-MgBetaBookingBusinessAppointment |
| GET | `/bookingbusinesses/{id}/appointments/{id}` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBetaBookingBusinessAppointment |
| PATCH | `/bookingbusinesses/{id}/appointments/{id}` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | Update-MgBetaBookingBusinessAppointment |
| DELETE | `/bookingbusinesses/{id}/appointments/{id}` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | Remove-MgBetaBookingBusinessAppointment |
| POST | `/bookingbusinesses/{id}/appointments/{id}/cancel` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) |  |
| GET | `/bookingbusinesses/{id}/calendarview` | beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBetaBookingBusinessCalendarView |
| GET | `/bookingbusinesses/{id}/customers` | beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBetaBookingBusinessCustomer |
| POST | `/bookingbusinesses/{id}/customers` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | New-MgBetaBookingBusinessCustomer |
| GET | `/bookingbusinesses/{id}/customers/{id}` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBetaBookingBusinessCustomer |
| PATCH | `/bookingbusinesses/{id}/customers/{id}` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | Update-MgBetaBookingBusinessCustomer |
| DELETE | `/bookingbusinesses/{id}/customers/{id}` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | Remove-MgBetaBookingBusinessCustomer |
| GET | `/bookingbusinesses/{id}/customquestions` | beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBetaBookingBusinessCustomQuestion |
| POST | `/bookingbusinesses/{id}/customquestions` | beta | Application, Delegated |  | Bookings.ReadWrite.All (Application), BookingsAppointment.ReadWrite.All (Delegated) | New-MgBetaBookingBusinessCustomQuestion |
| GET | `/bookingbusinesses/{id}/customquestions/{id}` | beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBetaBookingBusinessCustomQuestion |
| PATCH | `/bookingbusinesses/{id}/customquestions/{id}` | beta | Application, Delegated |  | Bookings.ReadWrite.All (Application), BookingsAppointment.ReadWrite.All (Delegated) | Update-MgBetaBookingBusinessCustomQuestion |
| DELETE | `/bookingbusinesses/{id}/customquestions/{id}` | beta | Application, Delegated |  | Bookings.ReadWrite.All (Application), BookingsAppointment.ReadWrite.All (Delegated) | Remove-MgBetaBookingBusinessCustomQuestion |
| POST | `/bookingbusinesses/{id}/getstaffavailability` | beta | Application |  | Calendars.ReadWrite (Application) |  |
| POST | `/bookingbusinesses/{id}/publish` | beta | Application, Delegated | Application, Delegated |  | Publish-MgBetaBookingBusiness |
| GET | `/bookingbusinesses/{id}/services` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBetaBookingBusinessService |
| POST | `/bookingbusinesses/{id}/services` | beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | New-MgBetaBookingBusinessService |
| GET | `/bookingbusinesses/{id}/services/{id}` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBetaBookingBusinessService |
| PATCH | `/bookingbusinesses/{id}/services/{id}` | beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | Update-MgBetaBookingBusinessService |
| DELETE | `/bookingbusinesses/{id}/services/{id}` | beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | Remove-MgBetaBookingBusinessService |
| GET | `/bookingbusinesses/{id}/staffmembers` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBetaBookingBusinessStaffMember |
| POST | `/bookingbusinesses/{id}/staffmembers` | beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | New-MgBetaBookingBusinessStaffMember |
| GET | `/bookingbusinesses/{id}/staffmembers/{id}` | beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBetaBookingBusinessStaffMember |
| PATCH | `/bookingbusinesses/{id}/staffmembers/{id}` | beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | Update-MgBetaBookingBusinessStaffMember |
| DELETE | `/bookingbusinesses/{id}/staffmembers/{id}` | beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | Remove-MgBetaBookingBusinessStaffMember |
| POST | `/bookingbusinesses/{id}/unpublish` | beta | Application, Delegated | Application, Delegated |  | Unpublish-MgBetaBookingBusiness |
| GET | `/bookingcurrencies` | beta | Delegated |  | Bookings.Read.All (Delegated) | Get-MgBetaBookingCurrency |
| GET | `/bookingcurrencies/{id}` | beta | Delegated |  | Bookings.Read.All (Delegated) | Get-MgBetaBookingCurrency |
| GET | `/solutions/bookingBusinesses` | v1.0, beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBookingBusiness |
| POST | `/solutions/bookingBusinesses` | v1.0, beta | Delegated | Delegated |  | New-MgBookingBusiness |
| GET | `/solutions/bookingBusinesses/{id}` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBookingBusiness |
| PATCH | `/solutions/bookingBusinesses/{id}` | v1.0, beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | Update-MgBookingBusiness |
| DELETE | `/solutions/bookingBusinesses/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBookingBusiness |
| GET | `/solutions/bookingBusinesses/{id}/appointments` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBookingBusinessAppointment |
| POST | `/solutions/bookingBusinesses/{id}/appointments` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | New-MgBookingBusinessAppointment |
| GET | `/solutions/bookingBusinesses/{id}/appointments/{id}` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBookingBusinessAppointment |
| PATCH | `/solutions/bookingBusinesses/{id}/appointments/{id}` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | Update-MgBookingBusinessAppointment |
| DELETE | `/solutions/bookingBusinesses/{id}/appointments/{id}` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | Remove-MgBookingBusinessAppointment |
| POST | `/solutions/bookingBusinesses/{id}/appointments/{id}/cancel` | v1.0, beta | Application, Delegated |  | Bookings.ReadWrite.All (Application), BookingsAppointment.ReadWrite.All (Delegated) | Stop-MgBookingBusinessAppointment, Stop-MgBetaBookingBusinessAppointment |
| GET | `/solutions/bookingBusinesses/{id}/calendarView?start={id}&end={id}` | v1.0, beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBookingBusinessCalendarView |
| GET | `/solutions/bookingBusinesses/{id}/customers` | v1.0, beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBookingBusinessCustomer |
| POST | `/solutions/bookingBusinesses/{id}/customers` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | New-MgBookingBusinessCustomer |
| GET | `/solutions/bookingBusinesses/{id}/customers/{id}` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBookingBusinessCustomer |
| PATCH | `/solutions/bookingBusinesses/{id}/customers/{id}` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | Update-MgBookingBusinessCustomer |
| DELETE | `/solutions/bookingBusinesses/{id}/customers/{id}` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application) | Remove-MgBookingBusinessCustomer |
| GET | `/solutions/bookingBusinesses/{id}/customQuestions` | v1.0, beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBookingBusinessCustomQuestion |
| POST | `/solutions/bookingBusinesses/{id}/customQuestions` | v1.0, beta | Application, Delegated |  | Bookings.ReadWrite.All (Application), BookingsAppointment.ReadWrite.All (Delegated) | New-MgBookingBusinessCustomQuestion |
| GET | `/solutions/bookingBusinesses/{id}/customQuestions/{id}` | v1.0, beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBookingBusinessCustomQuestion |
| PATCH | `/solutions/bookingBusinesses/{id}/customQuestions/{id}` | v1.0, beta | Application, Delegated |  | Bookings.ReadWrite.All (Application), BookingsAppointment.ReadWrite.All (Delegated) | Update-MgBookingBusinessCustomQuestion |
| DELETE | `/solutions/bookingBusinesses/{id}/customQuestions/{id}` | v1.0, beta | Application, Delegated |  | Bookings.ReadWrite.All (Application), BookingsAppointment.ReadWrite.All (Delegated) | Remove-MgBookingBusinessCustomQuestion |
| POST | `/solutions/bookingBusinesses/{id}/getStaffAvailability` | v1.0, beta | Application |  | Bookings.Read.All (Application) | Get-MgBookingBusinessStaffAvailability, Get-MgBetaBookingBusinessStaffAvailability |
| POST | `/solutions/bookingBusinesses/{id}/publish` | v1.0, beta | Application, Delegated | Application, Delegated |  | Publish-MgBookingBusiness |
| GET | `/solutions/bookingBusinesses/{id}/services` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBookingBusinessService |
| POST | `/solutions/bookingBusinesses/{id}/services` | v1.0, beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | New-MgBookingBusinessService |
| GET | `/solutions/bookingBusinesses/{id}/services/{id}` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBookingBusinessService |
| PATCH | `/solutions/bookingBusinesses/{id}/services/{id}` | v1.0, beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | Update-MgBookingBusinessService |
| DELETE | `/solutions/bookingBusinesses/{id}/services/{id}` | v1.0, beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | Remove-MgBookingBusinessService |
| GET | `/solutions/bookingBusinesses/{id}/staffMembers` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBookingBusinessStaffMember |
| POST | `/solutions/bookingBusinesses/{id}/staffMembers` | v1.0, beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | New-MgBookingBusinessStaffMember |
| GET | `/solutions/bookingBusinesses/{id}/staffMembers/{id}` | v1.0, beta | Application, Delegated |  | BookingsAppointment.ReadWrite.All (Application), Bookings.Read.All (Delegated) | Get-MgBookingBusinessStaffMember |
| PATCH | `/solutions/bookingBusinesses/{id}/staffMembers/{id}` | v1.0, beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | Update-MgBookingBusinessStaffMember |
| DELETE | `/solutions/bookingBusinesses/{id}/staffMembers/{id}` | v1.0, beta | Application, Delegated |  | Bookings.ReadWrite.All (Application) | Remove-MgBookingBusinessStaffMember |
| POST | `/solutions/bookingBusinesses/{id}/unpublish` | v1.0, beta | Application, Delegated | Application, Delegated |  | Unpublish-MgBookingBusiness |
| GET | `/solutions/bookingCurrencies` | v1.0, beta | Delegated |  | Bookings.Read.All (Delegated) | Get-MgBookingCurrency |
| GET | `/solutions/bookingCurrencies/{id}` | v1.0, beta | Delegated |  | Bookings.Read.All (Delegated) | Get-MgBookingCurrency |

## Data it exposes

- [bookingAppointment](https://learn.microsoft.com/graph/api/resources/bookingappointment?view=graph-rest-1.0)
- [bookingBusiness](https://learn.microsoft.com/graph/api/resources/bookingbusiness?view=graph-rest-1.0)
- [bookingCurrency](https://learn.microsoft.com/graph/api/resources/bookingcurrency?view=graph-rest-1.0)
- [bookingCustomer](https://learn.microsoft.com/graph/api/resources/bookingcustomer?view=graph-rest-1.0)
- [bookingCustomerInformation](https://learn.microsoft.com/graph/api/resources/bookingcustomerinformation?view=graph-rest-1.0)
- [bookingCustomQuestion](https://learn.microsoft.com/graph/api/resources/bookingcustomquestion?view=graph-rest-1.0)
- [bookingNamedEntity](https://learn.microsoft.com/graph/api/resources/bookingnamedentity?view=graph-rest-1.0)
- [bookingQuestionAssignment](https://learn.microsoft.com/graph/api/resources/bookingquestionassignment?view=graph-rest-1.0)
- [bookingReminder](https://learn.microsoft.com/graph/api/resources/bookingreminder?view=graph-rest-1.0)
- [bookingSchedulingPolicy](https://learn.microsoft.com/graph/api/resources/bookingschedulingpolicy?view=graph-rest-1.0)
- [bookingService](https://learn.microsoft.com/graph/api/resources/bookingservice?view=graph-rest-1.0)
- [bookingStaffMember](https://learn.microsoft.com/graph/api/resources/bookingstaffmember?view=graph-rest-1.0)
- [bookingWorkHours](https://learn.microsoft.com/graph/api/resources/bookingworkhours?view=graph-rest-1.0)
- [dateTimeTimeZone](https://learn.microsoft.com/graph/api/resources/datetimetimezone?view=graph-rest-1.0)
- [Location](https://learn.microsoft.com/graph/api/resources/location?view=graph-rest-1.0)
- [phone](https://learn.microsoft.com/graph/api/resources/phone?view=graph-rest-1.0)
- [physicalAddress](https://learn.microsoft.com/graph/api/resources/physicaladdress?view=graph-rest-1.0)
- [staffAvailabilityItem](https://learn.microsoft.com/graph/api/resources/staffavailabilityitem?view=graph-rest-1.0)
