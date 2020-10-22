These instructions describe how to clone the source code on windows and build it

## Prerequisites
* We assume you have Git installed locally (https://git-scm.com/) or any application like SourceTree (https://www.sourcetreeapp.com) for visualizing Git repositories.
* Create a GitHub account if you would like to contribute to the project, click Sign up at the top of this page.
* The solution **Vts.MonteCarlo.sln** contains 3 .NET Core 2.1 projects so you will need Visual Studio 2017 or 2019 and all the latest updates and service packs. If .NET Core 2.1 is still not recognized install the [.NET Core 2.1 SDK](https://www.microsoft.com/download/dotnet-core/2.1)
* The solution requires the .NET Core Runtime 2.1 if you do not have a version of Visual Studio including this runtime or to build without Visual Studio, download the following:
  * [.NET Core Runtime 2.1](https://dotnet.microsoft.com/download/dotnet-core/2.1)
  * [Microsoft Build Tools 2017](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=15)
    **OR** [Microsoft Build Tools 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48159)

## Additional Resources
Proud to use:<br/>
<a href="http://www.jetbrains.com/resharper/features/index.html?linklogos">![ReSharper](http://www.jetbrains.com/resharper/features/rs/rs1/rs125x37_white.gif)</a>

## Getting the Source Code

Clone the source code from GitHub:
* Create a new folder on your machine. Or if you are using an existing folder make sure there is no folder named Vts.MonteCarlo within that folder (This is the name it will use for the Monte Carlo repository). 
* Right-click on the folder and select **Git Bash Here**

![GitBash](/VirtualPhotonics/Vts.MonteCarlo/wiki/images/getting-started-bash.png)

* Type ```git clone https://github.com/VirtualPhotonics/Vts.MonteCarlo.git```

![GitBash](/VirtualPhotonics/Vts.MonteCarlo/wiki/images/getting-started-MCCL-bash-clone.png)

* Once the files are cloned, open the solution file in Visual Studio <clone_root>/Vts.MonteCarlo/Vts.MonteCarlo.sln

### Build and test from the command line

* Install PowerShell (https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows?view=powershell-7)

The Monte Carlo command-line (MCCL) application and the post processor application are .NET Core and can also be built using dotnet build:

```
dotnet build .\Vts.MonteCarlo.CommandLineApplication\Vts.MonteCarlo.Application.csproj -c Debug
dotnet build .\Vts.MonteCarlo.CommandLineApplication\Vts.MonteCarlo.Application.csproj -c Release
dotnet build .\Vts.MonteCarlo.PostProcessor\Vts.MonteCarlo.PostProcessor.Application.csproj -c Debug
dotnet build .\Vts.MonteCarlo.PostProcessor\Vts.MonteCarlo.PostProcessor.Application.csproj -c Release
```

The unit tests can be run using dotnet build and dotnet test on the test projects:

**MCCL Tests**

```
dotnet build .\Vts.MonteCarlo.CommandLineApplication.Test\Vts.MonteCarlo.Application.Test.csproj -c Debug
dotnet build .\Vts.MonteCarlo.CommandLineApplication.Test\Vts.MonteCarlo.Application.Test.csproj -c Release
dotnet test .\Vts.MonteCarlo.CommandLineApplication.Test\Vts.MonteCarlo.Application.Test.csproj -c Debug
dotnet test .\Vts.MonteCarlo.CommandLineApplication.Test\Vts.MonteCarlo.Application.Test.csproj -c Release
```

**MCPP Tests**

```
dotnet build .\Vts.MonteCarlo.PostProcessor.Test\Vts.MonteCarlo.PostProcessor.Application.Test.csproj -c Debug
dotnet build .\Vts.MonteCarlo.PostProcessor.Test\Vts.MonteCarlo.PostProcessor.Application.Test.csproj -c Release
dotnet test .\Vts.MonteCarlo.PostProcessor.Test\Vts.MonteCarlo.PostProcessor.Application.Test.csproj -c Debug
dotnet test .\Vts.MonteCarlo.PostProcessor.Test\Vts.MonteCarlo.PostProcessor.Application.Test.csproj -c Release
```
The MCCL command-line application can be accessed here:

`..\Vts.MonteCarlo\Vts.MonteCarlo.CommandLineApplication\bin\Release\netcoreapp2.1`

and can be executed using:

`dotnet mc.dll help`

This will bring up the help for the MCCL with of help topics and sample usage.