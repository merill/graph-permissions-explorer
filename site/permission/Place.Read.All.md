# Place.Read.All

> Allows the app to read your company's places (conference rooms and room lists) for calendar events and other applications, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Place.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all company places
- Description: Allows the app to read company places (conference rooms and room lists) for calendar events and other applications, without a signed-in user.
- ID: 913b9306-0ce1-42b8-9137-6a7df690a760
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all company places
- Description: Allows the app to read your company's places (conference rooms and room lists) for calendar events and other applications, on behalf of the signed-in user.
- ID: cb8f45a0-5c2e-4ea1-b803-84b870a7d7ec
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (26)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/places/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/places/{id}/descendants` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgDescendantPlace, Invoke-MgBetaDescendantPlace |
| GET | `/places/{id}/descendants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/places/{id}/microsoft.graph.building/map` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsBuildingMap, Get-MgBetaPlaceAsBuildingMap |
| GET | `/places/{id}/microsoft.graph.building/map/footprints` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsBuildingMapFootprint, Get-MgBetaPlaceAsBuildingMapFootprint |
| GET | `/places/{id}/microsoft.graph.building/map/footprints/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsBuildingMapFootprint, Get-MgBetaPlaceAsBuildingMapFootprint |
| GET | `/places/{id}/microsoft.graph.building/map/levels` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsBuildingMapLevel, Get-MgBetaPlaceAsBuildingMapLevel |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsBuildingMapLevel, Get-MgBetaPlaceAsBuildingMapLevel |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/fixtures` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsBuildingMapLevelFixture, Get-MgBetaPlaceAsBuildingMapLevelFixture |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/fixtures/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsBuildingMapLevelFixture, Get-MgBetaPlaceAsBuildingMapLevelFixture |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/sections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsBuildingMapLevelSection, Get-MgBetaPlaceAsBuildingMapLevelSection |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/sections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsBuildingMapLevelSection, Get-MgBetaPlaceAsBuildingMapLevelSection |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/units` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsBuildingMapLevelUnit, Get-MgBetaPlaceAsBuildingMapLevelUnit |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/units/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsBuildingMapLevelUnit, Get-MgBetaPlaceAsBuildingMapLevelUnit |
| GET | `/places/{id}/microsoft.graph.roomlist/rooms` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsRoomListRoom, Get-MgBetaPlaceAsRoomListRoom |
| GET | `/places/{id}/microsoft.graph.roomlist/workspaces` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPlaceAsRoomListWorkspace, Get-MgBetaPlaceAsRoomListWorkspace |
| GET | `/places/getOperation` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/places/getOperation(id='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPlaceOperation |
| GET | `/places/listOperations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPlaceOperation |
| GET | `/places/microsoft.graph.building` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPlaceAsBuilding |
| GET | `/places/microsoft.graph.desk` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPlaceAsDesk |
| GET | `/places/microsoft.graph.floor` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPlaceAsFloor |
| GET | `/places/microsoft.graph.room` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPlaceAsRoom |
| GET | `/places/microsoft.graph.roomlist` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPlaceAsRoomList |
| GET | `/places/microsoft.graph.section` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPlaceAsSection |
| GET | `/places/microsoft.graph.workspace` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPlaceAsWorkspace |

## Data it exposes

- [building](https://learn.microsoft.com/graph/api/resources/building?view=graph-rest-1.0)
- [buildingMap](https://learn.microsoft.com/graph/api/resources/buildingmap?view=graph-rest-1.0)
- [desk](https://learn.microsoft.com/graph/api/resources/desk?view=graph-rest-1.0)
- [fixtureMap](https://learn.microsoft.com/graph/api/resources/fixturemap?view=graph-rest-1.0)
- [floor](https://learn.microsoft.com/graph/api/resources/floor?view=graph-rest-1.0)
- [footprintMap](https://learn.microsoft.com/graph/api/resources/footprintmap?view=graph-rest-1.0)
- [levelMap](https://learn.microsoft.com/graph/api/resources/levelmap?view=graph-rest-1.0)
- [place](https://learn.microsoft.com/graph/api/resources/place?view=graph-rest-1.0)
- [placeOperation](https://learn.microsoft.com/graph/api/resources/placeoperation?view=graph-rest-1.0)
- [places-api-overview](https://learn.microsoft.com/graph/api/resources/places-api-overview?view=graph-rest-1.0)
- [room](https://learn.microsoft.com/graph/api/resources/room?view=graph-rest-1.0)
- [roomList](https://learn.microsoft.com/graph/api/resources/roomlist?view=graph-rest-1.0)
- [section](https://learn.microsoft.com/graph/api/resources/section?view=graph-rest-1.0)
- [sectionMap](https://learn.microsoft.com/graph/api/resources/sectionmap?view=graph-rest-1.0)
- [unitMap](https://learn.microsoft.com/graph/api/resources/unitmap?view=graph-rest-1.0)
- [workspace](https://learn.microsoft.com/graph/api/resources/workspace?view=graph-rest-1.0)
