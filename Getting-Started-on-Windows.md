These instructions describe how to clone the source code on windows and build it

## Prerequisites
* We assume you have Git installed locally (https://git-scm.com/) or any application like SourceTree (https://www.sourcetreeapp.com) for visualizing Git repositories.
* Create a GitHub account if you would like to contribute to the project, click Sign up at the top of this page.
* The main solution **Vts.sln** contains a .NET Standard 2.0 project so you will need Visual Studio 2017 and all the latest updates and service packs. If .NET Standard 2.0 is still not recognized install the [.NET Core 2.1 SDK](https://www.microsoft.com/download/dotnet-core/2.1)
* The solution requires the .NET Core Runtime 2.1 if you do not have a version of Visual Studio including this runtime or to build without Visual Studio, download the following:
  * [.NET Core Runtime 2.1](https://dotnet.microsoft.com/download/dotnet-core/2.1)
  * [Microsoft Build Tools 2017](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=15)
    **OR** [Microsoft Build Tools 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48159)

## Additional Resources
Proud to use:<br/>
<a href="http://www.jetbrains.com/resharper/features/index.html?linklogos">![ReSharper](http://www.jetbrains.com/resharper/features/rs/rs1/rs125x37_white.gif)</a>

## Getting the Source Code

Clone the source code from GitHub:
* Create a new folder on your machine. Or if you are using an existing folder make sure there is no folder named Vts within that folder (This is the name it will use for the Vts repository). 
* Right-click on the folder and select **Git Bash Here**

![GitBash](/VirtualPhotonics/Vts.MonteCarlo/wiki/images/getting-started-bash.png)

* Type ```git clone https://github.com/VirtualPhotonics/VTS.git```

![GitBash](/VirtualPhotonics/Vts.MonteCarlo/wiki/images/getting-started-bash-clone.png)

* Once the files are cloned, open the solution file in Visual Studio <clone_root>/Vts/src/Vts.sln
* For intructions on building the software in Visual Studio go to [Compile and run the VTS](/VirtualPhotonics/VTS/wiki/Compile-and-run-the-VTS)
* It is possible to build the solution [without Visual Studio](/VirtualPhotonics/VTS/wiki/Without-Visual-Studio)

Clone branch code from GitHub:

* Type ```git clone -b branchName --single-branch https://github.com/VirtualPhotonics/VTS.git```
* This will clone only the branch.  Periodically the master trunk is merged into each of our branches, however, note that updates to the master trunk will not appear in the branch until this merge occurs.

Build the Monte Carlo Command Line (MCCL) and the VTS Matlab packages:

* Install powershell (https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows?view=powershell-7)
* Navigate to the Windows PowerShell app and Run as Administrator.  Within PowerShell navigate to the vts folder.  Run command ```./BuildTestRelease.ps1```.  This will build the source code and run unit tests.  The unit tests use MATLAB, if this are not installed on your computer, the batch file will continue (some warning windows might appear).  Four zip files will be created in the root of the ../vts/release/ folder, three MCCL zip files and one VTS MATLAB file: 1) MC_vxx_Linux_x64.zip, 2) MC_vxx_Mac_x64.zip, 3) MC_vxx_Win_x64.zip and 4) VTS_MATLAB_vxx.zip. These are the same zip files that we distribute in the downloads section. For instructions on how to use the software click [MCCL](/VirtualPhotonics/Vts.MonteCarlo/wiki/MCCL-Getting-Started-on-Windows) and [MATLAB](/VirtualPhotonics/VTS/wiki/VTS-MATLAB).