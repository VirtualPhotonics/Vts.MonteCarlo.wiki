## Homogeneous tissue, R(rho), Fluence(rho,z)
### Sample Input

* Please refer to the "Getting Started" pages to generate sample infiles using the command line argument "geninfiles"
* One of the infiles generated is [infile_one_layer_ROfRho_FluenceOfRhoAndZ.txt](/VirtualPhotonics/Vts.MonteCarlo/wiki/MCCL-Sample-Input-ROfRho-FluenceOfRhoAndZ)
* Edit the file and specify the number of photons to be launched to be 10,000: "N": 10000,
* Run the file according to the instructions on the "Getting Started" pages for your particular system (Linux, Windows, Mac)

### Sample Output

* This is the output to my Linux screen:
![MCCL Execution](/VirtualPhotonics/Vts.MonteCarlo/wiki/images/MCCL-Sample-Input-And-Output_sample_output.png)

* To plot results, again follow instructions on the "Getting Started" to edit load_results_script.m and modify "datanames" to be "one_layer_ROfRho_FluenceOfRhoAndZ": 
datanames = { 'one_layer_ROfRho_FluenceOfRhoAndZ ' };
* Open MATLAB or Octave and run load_results_script.m.  These are the plots displayed:

![MCCL ROfRhoPlot](/VirtualPhotonics/Vts.MonteCarlo/wiki/images/MCCL-Sample-Input-And-Output_ROfRho.png)

![MCCL FluenceOfRhoAndZPlot](/VirtualPhotonics/Vts.MonteCarlo/wiki/images/MCCL-Sample-Input-And-Output_FluenceOfRhoAndZ.png)

### Comments about the plots

* Notice on the ROfRho plot that the plot rises at the last rho bin.  This is because the photons that exit the tissue beyond the last rho bin will get tallied to the last rho bin.  We do that so that when the tallies in all bins are un-normalized by the area of the respective circular ring and summed, total diffuse reflectance results.
* Similarly for the FluenceOfRhoAndZ, the last rho and z bins capture the tallies beyond those bins and so the edge of the fluence plot looks brighter.