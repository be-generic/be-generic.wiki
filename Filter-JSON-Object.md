### Filter JSON Object

Filter JSON Object is a nested structure that is used in filtering data.

#### Basic Filter

Basic composition of the filter is as follows:

```json
{
  "operator": "operator",
  "property": "propertyPath",
  "filter": "filteringValue"
}
```

Where propertyPath represents Front-End navigational path to the property we want to compare, filterValue the value we want to compare with and operator one of the operators:
 - eq - property has to equal filtering value [this is also the default operator if one is not specified]
 - neq - property has to be different from filtering value
 - lte - property has to be less then or equal filtering value
 - gte - property has to be greater or equal filtering value
 - lt - property has to be less then filtering value
 - gt - property has to be greater then filtering value
 - not null - property has to have a value (filtering value gets ignored)
 - null - property has to be without a value (filtering value gets ignored)
 - contains - property has to contain filtering value (string operation)
 - startswith - property has to start with filtering value (string operation)
 - endswith - property has to end with filtering value (string operation)
 - contains-any - **NOT FULLY TESTED YET** special operator, where entered word has to match any of given properties, but all words need to be matched

Examples of simple filter objects:

Used on Employee Entity - employees first name must be John:

```json
{
  "operator": "eq",
  "property": "firstName",
  "filter": "John"
}
```

Used on Employee Entity - all employees that have John as a manager:

```json
{
  "operator": "eq",
  "property": "manager.firstName",
  "filter": "John"
}
```


#### Composite Filter

In some cases, plain old "flat" filter will just not do. This is why filters can be grouped into composite filters with deep nesting.

Composite filter is structured as follows:

```json
{
  "conjunction": "conjunctionOperator",
  "comparisons": ["list of base filters or composite filters"]
}
```

Currently, there are only three supported conjunction operators - "and", "or" and "not".

Examples of composite filter objects:

Used on Employee Entity - employees first name must be John and last name must be Doe:

```json
{
  "conjunction": "and",
  "comparisons": [{
    "operator": "eq",
    "property": "firstName",
    "filter": "John"
  },{
    "operator": "eq",
    "property": "lastName",
    "filter": "Doe"
  }]
}
```

Used on Employee Entity - employees first or last name must start with "sm" and that employee must be in a department named "IT":

```json
{
  "conjunction": "and",
  "comparisons": [{
    "conjunction": "or",
    "comparisons": [{
      "operator": "startswith",
      "property": "firstName",
      "filter": "sm"
    },{
      "operator": "startswith",
      "property": "lastName",
      "filter": "sm"
    }]
  },{
    "property": "department.name",
    "filter": "IT"
  }]
}
```

Used on Employee Entity -  each part of words "John Doe" must be contained in either first or last name:

**(this will return only entries, where both "John" and "Doe" are contained in one of the listed properties)**

```json
{
  "conjunction": "and",
  "comparisons": [{
    "operator": "contains-any",
    "property": "firstName",
    "filter": "John Doe"
  },{
    "operator": "contains-any",
    "property": "lastName",
    "filter": "John Doe"
  }]
}
```