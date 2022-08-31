
# Notebook 0 - Creat Expt Config

### What does it do?
Creates a JSON file defining the key details of your experimental design. This JSON file is then read by the other scripts in the workflow. You can create this JSON file by hand but the formatting has to be exactly right so we'd recommend using the set up notebook. 

### How to use it
Unlike the other notebooks this one requires you to actually edit the code in the cell marked "ACTION REQUIRED". Otherwise you just click through the cells, running each one. 

### Other notes

# Notebook 1 - Plate set up

### What does it do?
* Produce an online screen visulation of your plate set up so that you can confirm this is what you want before proceeding. 
* Guide you through media dispensing, providing prompts to place the appropriate media in position 0 on the machine before automatically dispensing the defined amount into the defined cells. 

### How to use it

#### Before running the script
* Define the absolute positions of all the wells for every plate position. Assuming that you are working with 24 well plates all you need to do is define the position of the first well in position 0 on the machine and update this in the relevant config file (variable 'plate_start_position' in duckbot/ConfigFiles/PlatePositionsConfig.py). You will also want to check that the offsets between plates and between wells are also correct. 
* Define the machine parameters in duckbot/ConfigFiles/HardwareLabwareConfigs)

"media_reservoir" and  "duckweed_reservoir_loc" = A spot at the center of the media reservoir you will be using to dispense media from (this is where the syringe will move to in order to aspirate, and the reservoir the duckweed will be transferred from. 
 "tool_positions" = The index of each tool (You can check this using Duet Web Controller). 
 "dispense_calcs"  = Volumes to use for media dispensing 
 "media_dispensing_z_dict"  and  "inoculation_loop_z_dict" : Z-positions for different tasks, again you can verify these by manually controlling the machine via Duet Web Controller. 

#### As you run the script

Media dispensing: Place a container filled with the appropriate sterile media in bedplate position 0 (also labelled R) on the machine when prompted by the notebook. If desired you will need to manually swap out syringes or syringeheads to avoid cross-contamination between media swaps. 

Duckweed transfer: Place a container filled with fronds of the relevant duckweed type and the machine will attempt to move individual fronds into the relevant wells. After each attempt at filling all wells a camera will take pictures of each well to confirm success and then unsuccessful wells will be reattempted


# Notebook 2 - Image plates



### What does it do?
This notebook will guide you through collecting images of duckweed at a single time point of a growth assay experiment. You will run this notebook every time you want to collect image data and the resulting image files will be saved into the folder defined in the notebook. 

Note that by default **image data will be saved to duckbot/test_data/YOUR_EXPT_NAME**. If you want to change this then just search for 'test_data' in the notebook to find the relevant cell and edit this. 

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