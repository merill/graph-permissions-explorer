# BookingsAppointment.ReadWrite.All

> Allows an app to read and write bookings appointments and customers, and additionally allows read businesses information, services, and staff on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/BookingsAppointment.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all Bookings related resources.
- Description: Allows an app to read and write Bookings appointments and customers, and additionally allows reading businesses, services, and staff without a signed-in user.
- ID: 9769393e-5a9f-4302-9e3d-7e018ecb64a7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write booking appointments
- Description: Allows an app to read and write bookings appointments and customers, and additionally allows read businesses information, services, and staff on behalf of the signed-in user.
- ID: 02a5a114-36a6-46ff-a102-954d89d9ab02
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (51)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/bookingbusinesses` | beta | Delegated |  | Bookings.Read.All (Delegated) | Get-MgBetaBookingBusiness |
| GET | `/bookingbusinesses/{id}` | beta | Application, Delegated | Application | Bookings.Read.All (Delegated) | Get-MgBetaBookingBusiness |
| DELETE | `/bookingbusinesses/{id}` | beta | Application | Application |  | Remove-MgBetaBookingBusiness |
| GET | `/bookingbusinesses/{id}/appointments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaBookingBusinessAppointment |
| POST | `/bookingbusinesses/{id}/appointments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaBookingBusinessAppointment |
| GET | `/bookingbusinesses/{id}/appointments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaBookingBusinessAppointment |
| PATCH | `/bookingbusinesses/{id}/appointments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaBookingBusinessAppointment |
| DELETE | `/bookingbusinesses/{id}/appointments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaBookingBusinessAppointment |
| POST | `/bookingbusinesses/{id}/appointments/{id}/cancel` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/bookingbusinesses/{id}/calendarview` | beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBetaBookingBusinessCalendarView |
| GET | `/bookingbusinesses/{id}/customers` | beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBetaBookingBusinessCustomer |
| POST | `/bookingbusinesses/{id}/customers` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaBookingBusinessCustomer |
| GET | `/bookingbusinesses/{id}/customers/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaBookingBusinessCustomer |
| PATCH | `/bookingbusinesses/{id}/customers/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaBookingBusinessCustomer |
| DELETE | `/bookingbusinesses/{id}/customers/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaBookingBusinessCustomer |
| GET | `/bookingbusinesses/{id}/customquestions` | beta | Delegated | Delegated |  | Get-MgBetaBookingBusinessCustomQuestion |
| POST | `/bookingbusinesses/{id}/customquestions` | beta | Delegated | Delegated |  | New-MgBetaBookingBusinessCustomQuestion |
| GET | `/bookingbusinesses/{id}/customquestions/{id}` | beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBetaBookingBusinessCustomQuestion |
| PATCH | `/bookingbusinesses/{id}/customquestions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaBookingBusinessCustomQuestion |
| DELETE | `/bookingbusinesses/{id}/customquestions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaBookingBusinessCustomQuestion |
| GET | `/bookingbusinesses/{id}/services` | beta | Application, Delegated | Application | Bookings.Read.All (Delegated) | Get-MgBetaBookingBusinessService |
| GET | `/bookingbusinesses/{id}/services/{id}` | beta | Application, Delegated | Application | Bookings.Read.All (Delegated) | Get-MgBetaBookingBusinessService |
| GET | `/bookingbusinesses/{id}/staffmembers` | beta | Application, Delegated | Application | Bookings.Read.All (Delegated) | Get-MgBetaBookingBusinessStaffMember |
| GET | `/bookingbusinesses/{id}/staffmembers/{id}` | beta | Application, Delegated | Application | Bookings.Read.All (Delegated) | Get-MgBetaBookingBusinessStaffMember |
| GET | `/bookingcurrencies` | beta | Delegated |  | Bookings.Read.All (Delegated) | Get-MgBetaBookingCurrency |
| GET | `/bookingcurrencies/{id}` | beta | Delegated |  | Bookings.Read.All (Delegated) | Get-MgBetaBookingCurrency |
| GET | `/solutions/bookingBusinesses` | v1.0, beta | Delegated |  | Bookings.Read.All (Delegated) | Get-MgBookingBusiness |
| GET | `/solutions/bookingBusinesses/{id}` | v1.0, beta | Application, Delegated | Application | Bookings.Read.All (Delegated) | Get-MgBookingBusiness |
| GET | `/solutions/bookingBusinesses/{id}/appointments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBookingBusinessAppointment |
| POST | `/solutions/bookingBusinesses/{id}/appointments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBookingBusinessAppointment |
| GET | `/solutions/bookingBusinesses/{id}/appointments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBookingBusinessAppointment |
| PATCH | `/solutions/bookingBusinesses/{id}/appointments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBookingBusinessAppointment |
| DELETE | `/solutions/bookingBusinesses/{id}/appointments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBookingBusinessAppointment |
| POST | `/solutions/bookingBusinesses/{id}/appointments/{id}/cancel` | v1.0, beta | Delegated | Delegated |  | Stop-MgBookingBusinessAppointment, Stop-MgBetaBookingBusinessAppointment |
| GET | `/solutions/bookingBusinesses/{id}/calendarView?start={id}&end={id}` | v1.0, beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBookingBusinessCalendarView |
| GET | `/solutions/bookingBusinesses/{id}/customers` | v1.0, beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBookingBusinessCustomer |
| POST | `/solutions/bookingBusinesses/{id}/customers` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBookingBusinessCustomer |
| GET | `/solutions/bookingBusinesses/{id}/customers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBookingBusinessCustomer |
| PATCH | `/solutions/bookingBusinesses/{id}/customers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBookingBusinessCustomer |
| DELETE | `/solutions/bookingBusinesses/{id}/customers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBookingBusinessCustomer |
| GET | `/solutions/bookingBusinesses/{id}/customQuestions` | v1.0, beta | Delegated | Delegated |  | Get-MgBookingBusinessCustomQuestion |
| POST | `/solutions/bookingBusinesses/{id}/customQuestions` | v1.0, beta | Delegated | Delegated |  | New-MgBookingBusinessCustomQuestion |
| GET | `/solutions/bookingBusinesses/{id}/customQuestions/{id}` | v1.0, beta | Application, Delegated |  | Bookings.Read.All (Application) | Get-MgBookingBusinessCustomQuestion |
| PATCH | `/solutions/bookingBusinesses/{id}/customQuestions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBookingBusinessCustomQuestion |
| DELETE | `/solutions/bookingBusinesses/{id}/customQuestions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBookingBusinessCustomQuestion |
| GET | `/solutions/bookingBusinesses/{id}/services` | v1.0, beta | Application, Delegated | Application | Bookings.Read.All (Delegated) | Get-MgBookingBusinessService |
| GET | `/solutions/bookingBusinesses/{id}/services/{id}` | v1.0, beta | Application, Delegated | Application | Bookings.Read.All (Delegated) | Get-MgBookingBusinessService |
| GET | `/solutions/bookingBusinesses/{id}/staffMembers` | v1.0, beta | Application, Delegated | Application | Bookings.Read.All (Delegated) | Get-MgBookingBusinessStaffMember |
| GET | `/solutions/bookingBusinesses/{id}/staffMembers/{id}` | v1.0, beta | Application, Delegated | Application | Bookings.Read.All (Delegated) | Get-MgBookingBusinessStaffMember |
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
- [bookingReminder](https://learn.microsoft.com/graph/api/resources/bookingreminder?view=graph-rest-1.0)
- [bookingService](https://learn.microsoft.com/graph/api/resources/bookingservice?view=graph-rest-1.0)
- [bookingStaffMember](https://learn.microsoft.com/graph/api/resources/bookingstaffmember?view=graph-rest-1.0)
- [dateTimeTimeZone](https://learn.microsoft.com/graph/api/resources/datetimetimezone?view=graph-rest-1.0)
- [Location](https://learn.microsoft.com/graph/api/resources/location?view=graph-rest-1.0)
- [phone](https://learn.microsoft.com/graph/api/resources/phone?view=graph-rest-1.0)
- [physicalAddress](https://learn.microsoft.com/graph/api/resources/physicaladdress?view=graph-rest-1.0)
