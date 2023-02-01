### Defining Validation

Currently, there are two methods of data validation. 

First is database metadata, which is read and then cached. This enables the code base to validate all data before it sends it to the database. Metadata read from the database is the following:
 - Data type
 - Max string length
 - Nullability of properties

Second method of validation can be set by creating a new entry in gba.ColumnMetadata table, using the following columns:
 - TableName - Name of the table which is part of validation (required)
 - ColumnName - Name of the column which is part of validation (required)
 - AllowedValues - If value is set, only values (separated by a comma sign) will be accepted. Used to limit values of enums
 - Regex - If set, C# regex pattern will have to be matched. Used to limit entry of emails and similar regex bound data

One last "validation" is column IsReadOnly in gba.Properties that sets a property to be read-only. This will not trigger a validation error, but will ignore the value of the property when saving the entity.