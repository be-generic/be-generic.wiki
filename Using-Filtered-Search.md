### Using Filtered Search

When Entity with controller is defined, besides 6 generic endpoints described in [Using Generic APIs](https://github.com/be-generic/be-generic/wiki/Using-Generic-APIs) chapter, one more is automatically exposed - Filtered search.

To use filtered search endpoint POST /filter needs to be called, with following optional query parameters, similar to ordinary GET / endpoint:
 - page - Number of the current page. If not set, the endpoint will return non-paged data
 - pageSize - Number of entries per page. Default is 10
 - sortOrderProperty - Property of the Front-End Entity object which to sort by
 - sortOrder - Sorting direction. ASC for ascending and DESC for descending sort

Unlike GET / endpoint, POST /filter request needs to also contain a body which follows the structure of [Filter JSON Object](https://github.com/be-generic/be-generic/wiki/Filter-JSON-Object). The result, like with GET / endpoint, is a PagedResult object.

> ⚠️ **Warning** ⚠️
>
>  Resulting data from the request will be first filtered by filters set in [Defining Security](https://github.com/be-generic/be-generic/wiki/Defining-Security) page and recordsTotal will match all records the user has permissions to, while recordsFiltered will match the count of a subset of that data which matches the filter.