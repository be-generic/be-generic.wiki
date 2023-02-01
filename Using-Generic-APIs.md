### Using Generic APIs

When Entity with controller is defined, 6 generic endpoints are created by default:
 - GET /{id}
 - GET /
 - POST /
 - PATCH /{id}, PATCH /, PUT /{id} or PUT /
 - PATCH /return/{id}, PATCH /return, PUT /return/{id} or PUT /return
 - DELETE /{id}

#### GET /{id}

GET /{id} is standard GET operation to fetch one detailed Entity using its id. Body of the request is always empty like with all GET operations and present is only one parameter - id of the entity. Resulting data will match structure defined by tables gba.Entities, gba.Properties and gba.EntityRelation.

#### GET /

GET / is a GET operation, which returns a **paged** list of basic Entities. If has multiple optional query parameters:
 - page - Number of the current page. If not set, the endpoint will return non-paged data
 - pageSize - Number of entries per page. Default is 10
 - sortOrderProperty - Property of the Front-End Entity object which to sort by
 - sortOrder - Sorting direction. ASC for ascending and DESC for descending sort
 - filter - **[DEPRECATED]** Filter to compare to all basic properties of the entity. If any match, entry is included.

Return object is PagedResult, which is composed as:
``` json
{
  "recordsTotal": "total count of available records",
  "recordsFiltered": "total count of filtered records",
  "page": "returned page number",
  "pageSize": "returned page size",
  "data": ["list of Entity DTO objects"]
}
```

#### POST /

POST / is a standard POST operation to create one detailed Entity which is defined in the POST request body. If creation is successful, the response will contain a newly created entity as GET /{id} would be called.

#### PATCH /, PUT /, PATCH /{id}, PUT /{id}

PATCH /, PUT /, PATCH /{id} and PUT /{id} have identical behavior - if permissions allow it, properties that are specified in the request body will be updated, and all the others will be ignored. Id has to be set either in the body with appropriate property name, or as a request parameter. No return data will be passed back, only status 204.

#### PATCH /return, PUT /return, PATCH /return/{id}, PUT /return{id}

PATCH /return, PUT /return, PATCH /return/{id} and PUT /return{id} have identical behavior to regular PATCH and PUT requests, but instead of returning 204 in case of success, they return patched object id.

#### DELETE /{id}

DELETE /{id} has standard DELETE behavior - if current user has edit permissions, it will delete the entry or mark the entry as deleted (set ValidFrom or Active) if soft-delete is enabled.