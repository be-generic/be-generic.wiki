### Defining Entity Relations

To define one-to-many and one-to-one relation between entities, please consult columns ReferencingEntityId, RelatedPropertyName and DisplayInRelatedEntityBaseModel on the page [Defining Entities](https://github.com/be-generic/be-generic/wiki/Defining-Entities).

To define many-to-many relation between entities, table gba.EntityRelation needs to be used with the following columns:
 - CrossTableName - Name of table that represents the relation in the database
 - Entity1Id - Id of the first Entity
 - Entity1ReferencingColumnName - Name of the cross table column that references first Entities key column
 - Entity1PropertyName - Name of the property in Entity **2** that represents connected entries from Entity **1**
 - ShowInEntity1Min - If set to true, the list of Entity **2** base objects will also be displayed on Entity **1** base object
 - Entity2Id - Id of the second Entity
 - Entity2ReferencingColumnName - Name of the cross table column that references second Entities key column
 - Entity2PropertyName - Name of the property in Entity **1** that represents connected entries from Entity **2**
 - ShowInEntity2Min - If set to true, the list of Entity **1** base objects will also be displayed on Entity **2** base object
 - ValidFromColumnName - When using soft delete via time span, column representing when is the entry valid from
 - ValidToColumnName - When using soft delete via time span, column representing when is the entry valid to
 - ActiveColumnName- When using soft delete boolean flag, column representing if the entry is valid

> ⚠️ **Warning** ⚠️
>
> Column ActiveColumnName is not tested yet and should be avoided. Current workaround for replacing the column is to set up a calculated ValidFrom and ValidTo columns that are set based on value of Active column