# Monte Carlo Command Line Options

## Command-line Parameters

__help__ - displays brief description of parameters described below<br/>
__infile__ - the default is infile.txt in the root of the application, accepts relative and absolute paths<br/>
__outpath__ - default is the root of the application, accepts relative and absolute paths<br/>
__outname__ - default is the infile name, this value is appended if there is a parameter sweep<br/>
__paramsweep__ - takes the sweep parameter name and values in the format:<br/>
__`paramsweep=<SweepParameterType>,Start,Stop,Count`__<br/>
__paramsweepdelta__ - takes the sweep parameter name and values in the format:<br/>
__`paramsweepdelta=<SweepParameterType>,Start,Stop,Delta`__<br/>
__paramsweeplist__ - takes the sweep parameter name and values in the format:<br/>
__`paramsweeplist=<SweepParameterType>,number of values,val1,val2,...,valn`__<br/>
__geninfiles__ - generates sample infiles and names them infile_XXX.txt

### Values for SweepParameterType

__mua1__ - absorption coefficient for tissue layer 1<br/>
__mus1__ - scattering coefficient for tissue layer 1<br/>
__n1__ - refractive index for tissue layer 1<br/>
__g1__ - anisotropy for tissue layer 1<br/>
__d1__ - thickness for tissue layer 1

__mua2__ - absorption coefficient for tissue layer 2<br/>
__mus2__ - scattering coefficient for tissue layer 2<br/>
__n2__ - refractive index for tissue layer 2<br/>
__g2__ - anisotropy for tissue layer 2<br/>
__d2__ - thickness for tissue layer 2

__muai__ - absorption coefficient for tissue layer i<br/>
__musi__ - scattering coefficient for tissue layer i<br/>
__ni__ - refractive index for tissue layer i<br/>
__gi__ - anisotropy for tissue layer i<br/>
__di__ - thickness for tissue layer i

__nphot__ - number of photons to launch from the source

## Program Structure

Example:
Create a folder called MonteCarlo with 2 sub-folders “Application” and “Simulation”. In Application place all the files needed to run mc.exe (Same files as the zip file).
In Simulation place any input files, myinfile.txt.

* MonteCarlo (folder)
   * Application (folder)
   * Simulation (folder)
   * Results (folder)

### Possible Inputs for Windows (examples for Linux or Mac given below)

#### Run the simulation from the Results folder specifying one of the txt input files:
```
C:\MonteCarlo\Application\mc infile=C:\MonteCarlo\Simulation\myinfile.txt
```
__Input File:__ C:\MonteCarlo\Simulation\myinfile.txt with OutputName="results" specified in myinfile.txt<br/>
__Output Path:__ C:\MonteCarlo\Results<br/>
__Results Folder Name:__ results

#### Run the simulation specifying one of the txt input files and an output folder
```
C:\MonteCarlo\Application\mc infile=C:\MonteCarlo\Simulation\infile_database.txt outpath=C:\MonteCarlo\NewResults
```

__Input File:__ C:\MonteCarlo\Simulation\infile_database.txt with OutputName="results" specified in infile_database.txt<br/>
__Output Path:__ C:\MonteCarlo\NewResults<br/>
__Results Folder Name:__ results

#### Run the simulation specifying one of the txt input files:
```
C:\MonteCarlo\Application\mc infile=C:\MonteCarlo\Simulation\myinfile.txt paramsweepdelta=mua1,0.01,0.04,0.01
```

__Input File:__ C:\MonteCarlo\Simulation\myinfile.txt with OutputName="results" specified in myinfile.txt<br/>
__Output Path:__ C:\MonteCarlo\Results<br/>
__Results Folder Names:__
* results_mua1_0.01
* results_mua1_0.02
* results_mua1_0.03
* results_mua1_0.04
#### Run the simulation specifying one of the txt input files and an output folder
```
C:\MonteCarlo\Application\mc infile=C:\MonteCarlo\Simulation\infile_database.txt outpath=C:\MonteCarlo\NewResults paramsweepdelta=mua1,0.01,0.04,0.01
```

__Input File:__ C:\MonteCarlo\Simulation\infile_database.txt with OutputName="results" specified in infile_database.txt<br/>
__Output Path:__ C:\MonteCarlo\NewResults<br/>
__Results Folder Names:__
* results_mua1_0.01
* results_mua1_0.02
* results_mua1_0.03
* results_mua1_0.04
#### Run the simulation specifying one of the txt input files and an output folder and an output tag
```
C:\MonteCarlo\Application\mc infile=C:\MonteCarlo\Simulation\infile_database.txt outpath=C:\MonteCarlo\NewResults outname=myResults paramsweepdelta=mua1,0.01,0.04,0.01
```

__Input File:__ C:\MonteCarlo\Simulation\infile_database.txt<br/>
__Output Path:__ C:\MonteCarlo\NewResults<br/>
__Output tag:__ myResults<br/>
__Results Folder Names:__
* myResults_mua1_0.01
* myResults_mua1_0.02
* myResults_mua1_0.03
* myResults_mua1_0.04
#### Run the simulation specifying one of the txt input files and an output folder and a 3D parameter sweep
#### Note: if g and mus are in the parameter sweep, make sure to specify the mus sweep *after* the g sweep
```
C:\MonteCarlo\Application\mc infile=C:\MonteCarlo\Simulation\infile_database.txt outpath=C:\MonteCarlo\NewResults outname=myResults paramsweep=mua1,0.01,0.03,2 paramsweep=g1,0.8,0.9,2 paramsweep=mus1,5.0,6.0,2 
```

__Input File:__ C:\MonteCarlo\Simulation\infile_database.txt<br/>
__Output Path:__ C:\MonteCarlo\NewResults<br/>
__Output tag:__ myResults<br/>
__Results Folder Names:__
* myResults_mua1_0.01_g1_0.80_mus1_5.00
* myResults_mua1_0.01_g1_0.80_mus1_6.00
* myResults_mua1_0.01_g1_0.90_mus1_5.00
* myResults_mua1_0.01_g1_0.90_mus1_6.00
* myResults_mua1_0.03_g1_0.80_mus1_5.00
* myResults_mua1_0.03_g1_0.80_mus1_6.00
* myResults_mua1_0.03_g1_0.90_mus1_5.00
* myResults_mua1_0.03_g1_0.90_mus1_6.00

### Possible Inputs for Linux or Mac 

All of the above commands described for Windows will also work on linux or Mac by replacing
C:\MonteCarlo\Simulation with /home/user/MonteCarlo/Simulation. 

#### Run the simulation from the directory (e.g. /home/user/MonteCarlo/) where the zip file was unzipped:
```
./mc infile=myinfile.txt
```
__Input File:__ /home/user/MonteCarlo/myinfile.txt with OutputName="results" specified in myinfile.txt<br/>
__Output Path:__ /home/user/MonteCarlo/<br/>
__Results Folder Name:__ results


#### Run the simulation from some other directory:
```
/home/user/MonteCarlo/mc infile=/home/user/MonteCarlo/Simulation/myinfile.txt
```
__Input File:__ /home/user/MonteCarlo/Simulation/myinfile.txt with OutputName="results" specified in myinfile.txt<br/>
__Output Path:__ /home/user/MonteCarlo/<br/>
__Results Folder Name:__ results


