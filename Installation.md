### Installation

**NOTE: Current version only works with ASP.NET Core and MSSQL Server 2016 or newer.**
Other languages and SQL servers will be added in future releases.

 - Right click on the project in Visual Studio, and select "Manage Nuget Packages"
 - Browse for and add Nuget named Be-Generic
 - Prepare be-generic.config.json config file and add it to the root folder of your project
 - Open Program.cs and add a call to AddControllersWithBeGeneric