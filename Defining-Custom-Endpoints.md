### Defining Custom Endpoints

Custom Endpoints are endpoints that represent flattened and filtered data based on Entities.
They are defined in the table gba.Endpoint using the following columns:
 - EndpointPath - the path to access the endpoint. Path need to be composed of at least 3 components (for example: employee/with-manager/flat)
 - StartingEntityId - Id of the Entity where path querying will start
 - RoleId - Id of the role which can access the endpoint. If null any user can use the endpoint, even unauthenticated users
 - Filter - Predefined [Filter JSON Object](https://github.com/be-generic/be-generic/wiki/Filter-JSON-Object) to filter returned entities with placeholders that will be (safely) replaced with query parameters as strings, starting with $ and name of the query parameter
 - DefaultPageNumber - Predefined page number
 - DefaultPageSize - Predefined page size
 - DefaultSortOrderProperty - Predefined Front-End property that is used to sort the data
 - DefaultSortOrder - ASC for ascending sort or DESC for descending sort

After defining the Endpoint, endpoint properties can be defined using gba.EndpointProperty table through the following columns:
 - EndpointId - Id of the targeted endpoint
 - PropertyName - Name of the property in the DTO object that will be sent to client
 - PropertyPath - Navigation path to the property using DTO properties and entities defined using gba.Entities and gba.Properties

Example of a valid filter that expects query parameter managerId (Endpoint created on entity Employee):
``` json
{
  "operator": "eq",
  "property": "manager.id",
  "filter": "$managerId"
}
```

Example of a valid property path to display manager name (Endpoint created on entity Employee):
``` C#
PropertyName = "managerName";
PropertyPath = "manager.firstName";
```