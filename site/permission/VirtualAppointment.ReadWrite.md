# VirtualAppointment.ReadWrite

> Allows an application to read and write virtual appointments for the signed-in user. Only an organizer or participant user can read and write their virtual appointments. 

Source: https://graphpermissions.merill.net/permission/VirtualAppointment.ReadWrite.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read and write a user's virtual appointments  
- Description: Allows an application to read and write virtual appointments for the signed-in user. Only an organizer or participant user can read and write their virtual appointments. 
- ID: 2ccc2926-a528-4b17-b8bb-860eed29d64c
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/onlineMeetings/{id}/getVirtualAppointmentJoinWebUrl` | v1.0, beta | Delegated |  | VirtualAppointment.Read (Delegated) | Get-MgUserOnlineMeetingVirtualAppointmentJoinWebUrl, Get-MgBetaUserOnlineMeetingVirtualAppointmentJoinWebUrl |
| GET | `/users/{id}/onlineMeetings/{id}/getVirtualAppointmentJoinWebUrl` | v1.0, beta | Delegated |  | VirtualAppointment.Read (Delegated) | Get-MgUserOnlineMeetingVirtualAppointmentJoinWebUrl, Get-MgBetaUserOnlineMeetingVirtualAppointmentJoinWebUrl |
