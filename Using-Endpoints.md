### Using Endpoints

With each entry in gba.Endpoint table a new GET API is exposed. These endpoints can be called in a similar manner to [Get / APIs](https://github.com/be-generic/be-generic/wiki/Using-Generic-APIs#get-), but in addition to standard parameters of that APIs, user can also provide own query parameters that are then applied to placeholders in filter.

Result is flattened DTO object based on the definition specified in gba.EndpointProperty table.

Like with GET /, the return object is PagedResult, composed as:
``` json
{
  "recordsTotal": "total count of available records",
  "recordsFiltered": "total count of filtered records",
  "page": "returned page number",
  "pageSize": "returned page size",
  "data": ["list of Entity DTO objects"]
}
```

Example of calling Endpoint defined in example of [Endpoint filter definition](https://github.com/be-generic/be-generic/wiki/Defining-Custom-Endpoints):
```
GET https://localhost/api/custom/endpoint/for/employees/?managerId=b075a16e-bc35-4ad2-9010-5a957957b5ae
```