# VirtualAppointment.Read

> Allows an application to read virtual appointments for the signed-in user. Only an organizer or participant user can read their virtual appointments.  

Source: https://graphpermissions.merill.net/permission/VirtualAppointment.Read.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read a user's virtual appointments
- Description: Allows an application to read virtual appointments for the signed-in user. Only an organizer or participant user can read their virtual appointments.  
- ID: 27470298-d3b8-4b9c-aad4-6334312a3eac
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/onlineMeetings/{id}/getVirtualAppointmentJoinWebUrl` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeetingVirtualAppointmentJoinWebUrl, Get-MgBetaUserOnlineMeetingVirtualAppointmentJoinWebUrl |
| GET | `/users/{id}/onlineMeetings/{id}/getVirtualAppointmentJoinWebUrl` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeetingVirtualAppointmentJoinWebUrl, Get-MgBetaUserOnlineMeetingVirtualAppointmentJoinWebUrl |
