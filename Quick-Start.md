Include 2 parts:

* Run Log4Net solution
* Request of Code Generation

# Get this repository from Github.
https://github.com/ntierontime/Log4Net

# Enable NuGet package restore.
The generated solution, e.g. Log4Net, is using Nuget to manage Online References. "Enable NuGet package restore" should be enabled in Visual Studio.

Visual Studio will automatically download missing Nuget packages when this solution is being built first time.

Please following list if Nuget packages not restored:
* Nuget is installed, Nuget: https://www.nuget.org/
* "Enable NuGet package restore" with one of following:
![](https://github.com/ntierontime/Documents/blob/master/Images/Enable_NuGet_Package_Restore_A.png)
![](https://github.com/ntierontime/Documents/blob/master/Images/Enable_NuGet_Package_Restore_B.png)

# Build and Deploy database project
Open Log4Net.sln in Visual Studio. Expand "Core" Solution Folder. Find "Log4Net.VS2012DatabaseProject" project.

Right Click or Main Menu -> Build. You will see:

![](https://github.com/ntierontime/Documents/blob/master/Images/BuildAndPublishVS2012DatabaseProject_2Steps.png)

Build the project first. Then Publish. You will see:

![](https://github.com/ntierontime/Documents/blob/master/Images/BuildAndPublishVS2012DatabaseProject_Profile.png)

You may want to change database server, database, script as circled. Default connection string is:

Connection string for Linq to Sql 
```
<connectionStrings>
    <clear/>
    <add name="Log4Net" connectionString="Data Source=Localhost;Initial Catalog=Log4Net;UID=sa;PWD=Qwer~123;" providerName="System.Data.SqlClient"/>
</connectionStrings>
```


Database initialization data will be inserted into database if **SqlCmdVar_LoadSystemInitilizationData** is set to "TRUE".

Database test data will be inserted into database if **SqlCmdVar_DumpTestData** is set to "TRUE".

# Change connection string
You may have to connection string if your database server(Localhost) or database name(Log4Net) are not default value.

You can find connection string in Asp.Net Mvc Web.Config and Wcf Web.Config.

# Run Applications

