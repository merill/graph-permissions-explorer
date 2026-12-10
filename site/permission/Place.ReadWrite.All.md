# Place.ReadWrite.All

> Allows the app to manage organization places (conference rooms and room lists) for calendar events and other applications, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Place.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write organization places
- Description: Allows the app to manage organization places (conference rooms and room lists) for calendar events and other applications, on behalf of the signed-in user.
- ID: f1f5e9aa-ad18-4b97-883e-6aa7e95b7a5f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write organization places
- Description: Allows the app to manage organization places (conference rooms and room lists) for calendar events and other applications, on behalf of the signed-in user.
- ID: 4c06a06a-098a-4063-868e-5dfee3827264
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (43)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/places` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPlace, New-MgBetaPlace |
| PATCH | `/places` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/places/{id}` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) |  |
| PATCH | `/places/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPlace, Update-MgBetaPlace |
| DELETE | `/places/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPlace, Remove-MgBetaPlace |
| PATCH | `/places/{id}/customProperties` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/places/{id}/descendants` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Invoke-MgDescendantPlace, Invoke-MgBetaDescendantPlace |
| POST | `/places/{id}/microsoft.graph.building/ingestMapFile` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/places/{id}/microsoft.graph.building/map` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsBuildingMap, Get-MgBetaPlaceAsBuildingMap |
| PATCH | `/places/{id}/microsoft.graph.building/map` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPlaceAsBuildingMap, Update-MgBetaPlaceAsBuildingMap |
| DELETE | `/places/{id}/microsoft.graph.building/map` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPlaceAsBuildingMap, Remove-MgBetaPlaceAsBuildingMap |
| GET | `/places/{id}/microsoft.graph.building/map/footprints` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsBuildingMapFootprint, Get-MgBetaPlaceAsBuildingMapFootprint |
| GET | `/places/{id}/microsoft.graph.building/map/footprints/{id}` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsBuildingMapFootprint, Get-MgBetaPlaceAsBuildingMapFootprint |
| PATCH | `/places/{id}/microsoft.graph.building/map/footprints/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPlaceAsBuildingMapFootprint, Update-MgBetaPlaceAsBuildingMapFootprint |
| DELETE | `/places/{id}/microsoft.graph.building/map/footprints/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPlaceAsBuildingMapFootprint, Remove-MgBetaPlaceAsBuildingMapFootprint |
| GET | `/places/{id}/microsoft.graph.building/map/levels` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsBuildingMapLevel, Get-MgBetaPlaceAsBuildingMapLevel |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsBuildingMapLevel, Get-MgBetaPlaceAsBuildingMapLevel |
| PATCH | `/places/{id}/microsoft.graph.building/map/levels/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPlaceAsBuildingMapLevel, Update-MgBetaPlaceAsBuildingMapLevel |
| DELETE | `/places/{id}/microsoft.graph.building/map/levels/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPlaceAsBuildingMapLevel, Remove-MgBetaPlaceAsBuildingMapLevel |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/fixtures` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsBuildingMapLevelFixture, Get-MgBetaPlaceAsBuildingMapLevelFixture |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/fixtures/{id}` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsBuildingMapLevelFixture, Get-MgBetaPlaceAsBuildingMapLevelFixture |
| PATCH | `/places/{id}/microsoft.graph.building/map/levels/{id}/fixtures/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPlaceAsBuildingMapLevelFixture, Update-MgBetaPlaceAsBuildingMapLevelFixture |
| DELETE | `/places/{id}/microsoft.graph.building/map/levels/{id}/fixtures/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPlaceAsBuildingMapLevelFixture, Remove-MgBetaPlaceAsBuildingMapLevelFixture |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/sections` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsBuildingMapLevelSection, Get-MgBetaPlaceAsBuildingMapLevelSection |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/sections/{id}` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsBuildingMapLevelSection, Get-MgBetaPlaceAsBuildingMapLevelSection |
| PATCH | `/places/{id}/microsoft.graph.building/map/levels/{id}/sections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPlaceAsBuildingMapLevelSection, Update-MgBetaPlaceAsBuildingMapLevelSection |
| DELETE | `/places/{id}/microsoft.graph.building/map/levels/{id}/sections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPlaceAsBuildingMapLevelSection, Remove-MgBetaPlaceAsBuildingMapLevelSection |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/units` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsBuildingMapLevelUnit, Get-MgBetaPlaceAsBuildingMapLevelUnit |
| GET | `/places/{id}/microsoft.graph.building/map/levels/{id}/units/{id}` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsBuildingMapLevelUnit, Get-MgBetaPlaceAsBuildingMapLevelUnit |
| PATCH | `/places/{id}/microsoft.graph.building/map/levels/{id}/units/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPlaceAsBuildingMapLevelUnit, Update-MgBetaPlaceAsBuildingMapLevelUnit |
| DELETE | `/places/{id}/microsoft.graph.building/map/levels/{id}/units/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPlaceAsBuildingMapLevelUnit, Remove-MgBetaPlaceAsBuildingMapLevelUnit |
| GET | `/places/{id}/microsoft.graph.roomlist/rooms` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsRoomListRoom, Get-MgBetaPlaceAsRoomListRoom |
| GET | `/places/{id}/microsoft.graph.roomlist/workspaces` | v1.0, beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgPlaceAsRoomListWorkspace, Get-MgBetaPlaceAsRoomListWorkspace |
| GET | `/places/getOperation` | beta | Application, Delegated |  | Place.Read.All (Application) |  |
| GET | `/places/getOperation(id='{id}')` | beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgBetaPlaceOperation |
| GET | `/places/listOperations` | beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgBetaPlaceOperation |
| GET | `/places/microsoft.graph.building` | beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgBetaPlaceAsBuilding |
| GET | `/places/microsoft.graph.desk` | beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgBetaPlaceAsDesk |
| GET | `/places/microsoft.graph.floor` | beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgBetaPlaceAsFloor |
| GET | `/places/microsoft.graph.room` | beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgBetaPlaceAsRoom |
| GET | `/places/microsoft.graph.roomlist` | beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgBetaPlaceAsRoomList |
| GET | `/places/microsoft.graph.section` | beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgBetaPlaceAsSection |
| GET | `/places/microsoft.graph.workspace` | beta | Application, Delegated |  | Place.Read.All (Application) | Get-MgBetaPlaceAsWorkspace |

## Data it exposes

- [baseMapFeature](https://learn.microsoft.com/graph/api/resources/basemapfeature?view=graph-rest-1.0)
- [building](https://learn.microsoft.com/graph/api/resources/building?view=graph-rest-1.0)
- [buildingMap](https://learn.microsoft.com/graph/api/resources/buildingmap?view=graph-rest-1.0)
- [desk](https://learn.microsoft.com/graph/api/resources/desk?view=graph-rest-1.0)
- [fixtureMap](https://learn.microsoft.com/graph/api/resources/fixturemap?view=graph-rest-1.0)
- [floor](https://learn.microsoft.com/graph/api/resources/floor?view=graph-rest-1.0)
- [footprintMap](https://learn.microsoft.com/graph/api/resources/footprintmap?view=graph-rest-1.0)
- [importBuildingMapSetting](https://learn.microsoft.com/graph/api/resources/importbuildingmapsetting?view=graph-rest-1.0)
- [levelMap](https://learn.microsoft.com/graph/api/resources/levelmap?view=graph-rest-1.0)
- [outlookGeoCoordinates](https://learn.microsoft.com/graph/api/resources/outlookgeocoordinates?view=graph-rest-1.0)
- [physicalAddress](https://learn.microsoft.com/graph/api/resources/physicaladdress?view=graph-rest-1.0)
- [place](https://learn.microsoft.com/graph/api/resources/place?view=graph-rest-1.0)
- [placeOperation](https://learn.microsoft.com/graph/api/resources/placeoperation?view=graph-rest-1.0)
- [places-api-overview](https://learn.microsoft.com/graph/api/resources/places-api-overview?view=graph-rest-1.0)
- [room](https://learn.microsoft.com/graph/api/resources/room?view=graph-rest-1.0)
- [roomList](https://learn.microsoft.com/graph/api/resources/roomlist?view=graph-rest-1.0)
- [section](https://learn.microsoft.com/graph/api/resources/section?view=graph-rest-1.0)
- [sectionMap](https://learn.microsoft.com/graph/api/resources/sectionmap?view=graph-rest-1.0)
- [stringDictionary](https://learn.microsoft.com/graph/api/resources/stringdictionary?view=graph-rest-1.0)
- [unitMap](https://learn.microsoft.com/graph/api/resources/unitmap?view=graph-rest-1.0)
- [workspace](https://learn.microsoft.com/graph/api/resources/workspace?view=graph-rest-1.0)
