# Experiment config files
* **Format**: Each config file is a JSON, which has particularly formatting requirements. You can learn more and validate your JSON drafts [here](https://jsonformatter.curiousconcept.com/). 
* **Creation**: You can manually create your own config files, but we advise using the notebook titled "Create_Expt_Config" and simply fill in the prompts to ensure that everything is correctly formatted. A JSON is a set of key-value pairs and the keys need to be exactly right or the workflow execution notebooks won't work because they won't be able to pull the information stored with those keys. 
* **Storage**: Experiment config files should all be stored in one directory, and the path to that directory should be correct in the top part of every workflow execution notebook, that way you'll be able to select the correct experiment whenever you run the notebook. 


# Hardware-Labware config files

## Labware config
All should be in arbitrary Jubilee motor units. Find this manually on the machine. They shouldn't need to be updated until you start using a new reservoir. And if that's the case you could create a labware library and then define the media_reservoir variable as one of the objects in your library.

#X and Y should get the machine to the center of the reservoir. 
media_reservoir = { 'x' : 75, 'y' : 241,} #You could just point to the middle of position 0. 

#Tool positions
media_syringe = 2 #What jubilee tool position did you define this as?
duckweed_syringe = 3
inoculation_loop = 4

#Volume calculations
dispenses_per_syringe_fill = 20
dispense_mL = 1.5 #In mL
vol_conversion = 3.9 #One mL is 3.9 units. 
dispense_offset = dispense_mL * vol_conversion

#Z-positions for different actions
z_dict = {"zero": 0, #Note that zeros
          "aspirate" : -46.5, #Measure this for yourself and your labware/toolheads.
          "dispense" : -21.5
         }

 "inoculation_loop_z_dict" : {"collect": -34.7,  # what height fully immerses the inoculation loop in the reservoir?
                          "move" : -7, # what height clears all labware to move between reservoir/well plates?
                          "transfer" : -32  # what height fully immerses the innoculation loop in the well plate?
                          }