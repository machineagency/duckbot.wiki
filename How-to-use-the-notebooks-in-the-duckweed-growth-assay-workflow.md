# Notebook 1 - Plate set up

### Pre-requisites to use this script
1. Precise plate and well positions for your machine defined in Plate_positions.py in the 'utils' subdirectory. 
2. All the parameters defined in the cell 'User paramters'. 
3. Sufficient 24-well plates, sterile media and duckweed plants available. 
4. Jubilee machine set up with Media-dispensing syringe tool (50 mL), Duckweed transfer syringe tool and lab automation bedplate. 

Duckweed transfer:
Place a container filled with fronds of the relevant duckweed type and the machine will attempt to move individual fronds into the relevant wells. After each attempt at filling all wells a camera will take pictures of each well to confirm success and then unsuccessful wells will be reattempted


# Notebook 2 - Image plates

This notebook will guide you through collecting images of duckweed at a single time point of a growth assay experiment. You will run this notebook every time you want to collect image data and the resulting image files will be saved into the folder you predefined. 

## Ensure the following before running anything in this notebook:

The machine is switched on, connected to the computer and all axes have been homed.

The camera tool is accessible and in position 1 on the Jubilee

Once those steps are complete run the cells in this notebook in order

# Notebook 3 - Data analysis
### How to use this notebook
 - Enter the details requested in part 1
 - In part 2 each cell will execute a different analysis. Feel free to use and modify based on your own needs.
 
 ##### Assumptions made by this notebook
  - Experimental data are a timeseries of images of duckweed growing in 24 plat wells. Image files are stored in the same directory according to the format "exptname_plate_wellID_yyyymmdd.jpg.
  - Experiment metadata are stored in a .json file, with information on which samples and media are in which wells. 