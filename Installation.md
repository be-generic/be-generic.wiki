### Installation

**NOTE: Current version only works with ASP.NET Core, C# and MSSQL Server 2016 or newer.**
Other languages and SQL servers will be added in future releases.

- Fork this repository (to keep the code maintained and bugs fixed)
- Open the solution in Visual Studio (2019 or newer)
- Open appsettings.config file and set the following:
  - connectionString - this should be set to connection string value for MSSQL server (currently the only one supported)
  - JWT key and issuer - used to secure user authentication tokens
  - AppSettings: 
    - UploadStoragePath: path to where files are uploaded **(folder has to exist to activate uploading files)**
    - UploadAccessUrl: url path which will be used by Front-End to access uploaded files
    - ClientUrl: url path to Front-End which will be included into links sent by mailer
  - EmailSettings:
    - Host: host of the email server
    - Port: port of the email server
    - Username: username used to access email account
    - Password: password used to access email account
    - Sender: email address that will be depicted as the email sender
- Perform a Schema compare with Be-Generic database project and your SQL Database and deploy following tables:
  - Everything from gba schema (this schema is separated so you can limit access to schema to read-only for application SQL user)
  - dbo.Accounts, dbo.Roles, dbo.ResetPassword (this remained in dbo schema because you can view/edit them via application)