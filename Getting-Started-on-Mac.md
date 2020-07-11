These instructions describe how to clone the source code on OSX and build it

## Prerequisites
* To install git in MacOS Catalina, macOS Big Sur, and MacOS Mojave, bring up a terminal window
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew doctor
brew install git
```
* To install in MacOS High Sierra, Sierra, El Capitan, and earlier, bring up a terminal window
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew doctor
brew install git
```

* An installation of dotnet core 3.1 runtime for MacOS (https://dotnet.microsoft.com/download/dotnet-core/3.1)
* An installation of powershell, on OSX the commands are:
```
brew cask install powershell
pwsh
```
More instructions to install powershell can be found [here](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-macos?view=powershell-6)

## Getting the source code
Clone the source code from GitHub using the command:
```
git clone https://github.com/VirtualPhotonics/vts.git
```
This will create a directory named "VTS-master" in "Downloads" folder (Exact location depends on your download settings). 

## Building the Code    
* Using powershell:
```
cd Downloads/VTS-master
ls
pwsh
./BuildTestReleaseMCCL.ps1 x.xx.x
exit
```
The x.xx.x is any version number. Use correct version number. The BuildTestRelease.ps1 script builds the software, creates three MCCL zip files for linux, Mac and Windows, and runs unit tests, some with MATLAB.  If you don't have MATLAB installed, please ignore those error messages.

To execute any application, e.g. Monte Carlo CommandLine (MCCL):
```
cd src/Vts.MonteCarlo.CommandLineApplication/bin/Debug/netcoreapp2.1
```
To generate sample infiles for MCCL
```
dotnet mc.dll geninfiles
```
To run MCCL with sample infile
```
dotnet mc.dll infile=infile_one_layer_all_detectors.txt

```