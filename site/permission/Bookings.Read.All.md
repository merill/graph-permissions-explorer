# Bookings.Read.All

> Allows an app to read bookings appointments, businesses, customers, services, and staff on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Bookings.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all Bookings related resources.
- Description: Allows an app to read Bookings appointments, businesses, customers, services, and staff without a signed-in user.  
- ID: 6e98f277-b046-4193-a4f2-6bf6a78cd491
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read bookings information
- Description: Allows an app to read bookings appointments, businesses, customers, services, and staff on behalf of the signed-in user.
- ID: 33b1df99-4b29-4548-9339-7a7b83eaeebc
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (42)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/bookingbusinesses` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaBookingBusiness |
| GET | `/bookingbusinesses/{id}` | beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBetaBookingBusiness |
| GET | `/bookingbusinesses/{id}/appointments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaBookingBusinessAppointment |
| POST | `/bookingbusinesses/{id}/appointments` | beta | Application |  | BookingsAppointment.ReadWrite.All (Application) | New-MgBetaBookingBusinessAppointment |
| GET | `/bookingbusinesses/{id}/appointments/{id}` | beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBetaBookingBusinessAppointment |
| PATCH | `/bookingbusinesses/{id}/appointments/{id}` | beta | Application |  | BookingsAppointment.ReadWrite.All (Application) | Update-MgBetaBookingBusinessAppointment |
| DELETE | `/bookingbusinesses/{id}/appointments/{id}` | beta | Application |  | BookingsAppointment.ReadWrite.All (Application) | Remove-MgBetaBookingBusinessAppointment |
| GET | `/bookingbusinesses/{id}/calendarview` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaBookingBusinessCalendarView |
| GET | `/bookingbusinesses/{id}/customers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaBookingBusinessCustomer |
| GET | `/bookingbusinesses/{id}/customers/{id}` | beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBetaBookingBusinessCustomer |
| PATCH | `/bookingbusinesses/{id}/customers/{id}` | beta | Application |  | BookingsAppointment.ReadWrite.All (Application) | Update-MgBetaBookingBusinessCustomer |
| DELETE | `/bookingbusinesses/{id}/customers/{id}` | beta | Application |  | BookingsAppointment.ReadWrite.All (Application) | Remove-MgBetaBookingBusinessCustomer |
| GET | `/bookingbusinesses/{id}/customquestions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaBookingBusinessCustomQuestion |
| GET | `/bookingbusinesses/{id}/customquestions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaBookingBusinessCustomQuestion |
| POST | `/bookingbusinesses/{id}/getstaffavailability` | beta | Application |  | Calendars.ReadWrite (Application) |  |
| GET | `/bookingbusinesses/{id}/services` | beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBetaBookingBusinessService |
| GET | `/bookingbusinesses/{id}/services/{id}` | beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBetaBookingBusinessService |
| GET | `/bookingbusinesses/{id}/staffmembers` | beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBetaBookingBusinessStaffMember |
| GET | `/bookingbusinesses/{id}/staffmembers/{id}` | beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBetaBookingBusinessStaffMember |
| GET | `/bookingcurrencies` | beta | Delegated | Delegated |  | Get-MgBetaBookingCurrency |
| GET | `/bookingcurrencies/{id}` | beta | Delegated | Delegated |  | Get-MgBetaBookingCurrency |
| GET | `/solutions/bookingBusinesses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBookingBusiness |
| GET | `/solutions/bookingBusinesses/{id}` | v1.0, beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBookingBusiness |
| GET | `/solutions/bookingBusinesses/{id}/appointments` | v1.0, beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBookingBusinessAppointment |
| POST | `/solutions/bookingBusinesses/{id}/appointments` | v1.0, beta | Application |  | BookingsAppointment.ReadWrite.All (Application) | New-MgBookingBusinessAppointment |
| GET | `/solutions/bookingBusinesses/{id}/appointments/{id}` | v1.0, beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBookingBusinessAppointment |
| PATCH | `/solutions/bookingBusinesses/{id}/appointments/{id}` | v1.0, beta | Application |  | BookingsAppointment.ReadWrite.All (Application) | Update-MgBookingBusinessAppointment |
| DELETE | `/solutions/bookingBusinesses/{id}/appointments/{id}` | v1.0, beta | Application |  | BookingsAppointment.ReadWrite.All (Application) | Remove-MgBookingBusinessAppointment |
| GET | `/solutions/bookingBusinesses/{id}/calendarView?start={id}&end={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBookingBusinessCalendarView |
| GET | `/solutions/bookingBusinesses/{id}/customers` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBookingBusinessCustomer |
| GET | `/solutions/bookingBusinesses/{id}/customers/{id}` | v1.0, beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBookingBusinessCustomer |
| PATCH | `/solutions/bookingBusinesses/{id}/customers/{id}` | v1.0, beta | Application |  | BookingsAppointment.ReadWrite.All (Application) | Update-MgBookingBusinessCustomer |
| DELETE | `/solutions/bookingBusinesses/{id}/customers/{id}` | v1.0, beta | Application |  | BookingsAppointment.ReadWrite.All (Application) | Remove-MgBookingBusinessCustomer |
| GET | `/solutions/bookingBusinesses/{id}/customQuestions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBookingBusinessCustomQuestion |
| GET | `/solutions/bookingBusinesses/{id}/customQuestions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBookingBusinessCustomQuestion |
| POST | `/solutions/bookingBusinesses/{id}/getStaffAvailability` | v1.0, beta | Application | Application |  | Get-MgBookingBusinessStaffAvailability, Get-MgBetaBookingBusinessStaffAvailability |
| GET | `/solutions/bookingBusinesses/{id}/services` | v1.0, beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBookingBusinessService |
| GET | `/solutions/bookingBusinesses/{id}/services/{id}` | v1.0, beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBookingBusinessService |
| GET | `/solutions/bookingBusinesses/{id}/staffMembers` | v1.0, beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBookingBusinessStaffMember |
| GET | `/solutions/bookingBusinesses/{id}/staffMembers/{id}` | v1.0, beta | Application, Delegated | Delegated | BookingsAppointment.ReadWrite.All (Application) | Get-MgBookingBusinessStaffMember |
| GET | `/solutions/bookingCurrencies` | v1.0, beta | Delegated | Delegated |  | Get-MgBookingCurrency |
| GET | `/solutions/bookingCurrencies/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBookingCurrency |

## Data it exposes

- [bookingAppointment](https://learn.microsoft.com/graph/api/resources/bookingappointment?view=graph-rest-1.0)
- [bookingBusiness](https://learn.microsoft.com/graph/api/resources/bookingbusiness?view=graph-rest-1.0)
- [bookingCurrency](https://learn.microsoft.com/graph/api/resources/bookingcurrency?view=graph-rest-1.0)
- [bookingCustomer](https://learn.microsoft.com/graph/api/resources/bookingcustomer?view=graph-rest-1.0)
- [bookingCustomerInformation](https://learn.microsoft.com/graph/api/resources/bookingcustomerinformation?view=graph-rest-1.0)
- [bookingCustomQuestion](https://learn.microsoft.com/graph/api/resources/bookingcustomquestion?view=graph-rest-1.0)
- [bookingReminder](https://learn.microsoft.com/graph/api/resources/bookingreminder?view=graph-rest-1.0)
- [bookingService](https://learn.microsoft.com/graph/api/resources/bookingservice?view=graph-rest-1.0)
- [bookingStaffMember](https://learn.microsoft.com/graph/api/resources/bookingstaffmember?view=graph-rest-1.0)
- [dateTimeTimeZone](https://learn.microsoft.com/graph/api/resources/datetimetimezone?view=graph-rest-1.0)
- [Location](https://learn.microsoft.com/graph/api/resources/location?view=graph-rest-1.0)
- [phone](https://learn.microsoft.com/graph/api/resources/phone?view=graph-rest-1.0)
- [physicalAddress](https://learn.microsoft.com/graph/api/resources/physicaladdress?view=graph-rest-1.0)
- [staffAvailabilityItem](https://learn.microsoft.com/graph/api/resources/staffavailabilityitem?view=graph-rest-1.0)
