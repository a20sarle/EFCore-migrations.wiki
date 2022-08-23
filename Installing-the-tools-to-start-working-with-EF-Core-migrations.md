# Install using Visual Studio Interface
> Go to: Tools > NuGet Package Manager > Manage NuGet Packages for Solution > Search
> ![image](https://user-images.githubusercontent.com/81631818/185895943-2d5744bb-c8e5-4ddc-98b2-d3971faf7a39.png)

# Install using Studio Package Manager Console
> Go to: Tools > NuGet Package Manager > Package Manager Console > run the commands below <br>
> `Install-Package Microsoft.EntityframeworkCore.Tools` <br>
> `Install-Package Microsoft.EntityframeworkCore.SqlServer` <br>
> More information: https://docs.microsoft.com/en-us/ef/core/cli/powershell

# Install using .NET Core CLI
> Go to: Tools > NuGet Package Manager > Package Manager Console > run the commands below <br>
> `dotnet tool install --global dotnet-ef` <br>
> `dotnet add package Microsoft.EntityFrameworkCore.SqlServer`
> More information: https://docs.microsoft.com/en-us/ef/core/cli/powershell