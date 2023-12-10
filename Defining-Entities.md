### Defining Entities

To define a new Entity (ERP-DTO mapping), the tables Entities and Properties in gba schema are used.

Each Entity entry is representing 2 DTO object, Detailed object and Base object:
- Base object is returned when Entity is referenced in another Entity or multiple entries of the Entity are searched for (GET /, POST /filter, ...). 
- Detailed object is returned when a call to get one entity by its id is called (GET /id)

Entity is defined first by entering a new object in the entities array, where each property has the following meaning:
 - controllerName - Endpoint used to perform CRUD on this entity
 - tableName - Name of the SQL table that represents root for this Entity
 - objectName - Name of the object used to differentiate it from other Entities that rely on the same table (for example Employee table is used for EmployeeDTO and ManagerDTO, but we want to display different data for each DTO object)
 - softDeleteColumn - Name of SQL column of type BIT which tells us if entry is active. Generated EF and Be-Generic Backend backend will filter out any entry that is not active anymore. If you're using this, we would recommend partitioning the entity table by this column to improve performance

> ⚠️ **Warning** ⚠️
>
> softDeleteColumn functionality is not tested yet and we recommend you don't use it for now. It's in the documentation for future reference.

After creating Entities, we need to determine which properties each Entity has.
To do this, we enter a new entry in entity object, properties array, where the following entries decide the behaviour:
 - propertyName - Name of the column that will be mapped to FE property
 - isKey - true, if this is primary key (or should be used when joining with other tables)
 - modelPropertyName - Name of the property as sent to FE
 - isReadOnly - Will prevent the property to be written to
 - referencingEntityId - Only used when property is referencing another entity. It will change property value with nested object representing referenced Entities base model
 - relatedPropertyName - Only used when property is referencing another entity. If set to anything but null, it will cause the referenced entity to have a new property with specified name, which will represent a list of current Entity. For example, if we set RelatedPropertyPropertyName of ManagerId to "Subordinates", every manager will also include a list of subordinates
 - isHidden - Set to true if you're planning to use this property as a navigation or filter property, but it should not be displayed or edited as part of this entity
 - defaultValue - If set to a specific value, the column gets the value on creation. Currently only vaule supported is $user for current user.