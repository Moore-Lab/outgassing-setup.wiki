There are 4 Python scripts that talk to each instrument in the outgassing setup which can be found in the outgassing-setup repository here: https://github.com/Moore-Lab/outgassing-setup/tree/OutgassingScripts. This tutorial will outline how to use these scripts individually.

Each script uses serial commands in order to read and write to the instruments. Do not change any of the parameters in the line that initializes the serial object. Those are specific to the instrument itself, and the code won't work if the values are different. The commands for each instrument are different, and can usually be found in their operating manuals, or on other online resources. For information on how each works, read here: https://www.notion.so/moorelab/Using-the-Outgassing-Setup-5f41475ed70c426a98231b70cbc2eed1#58f2801583104341b0f45e61dff2e056

- PressureRead.py
    
    This script connects to the Edwards pressure reader that measures the overall pressure of the chamber. The only command it has continuously reads and stores the pressure values.
    
    There are 3 arguments that can be passed via the command line when you go to run this script: `channel_name`, `file_path`, and `sleep_time`. These arguments require no inputs in order to run the script, except on some occasions `file_path` .
    
    - `channel_name`
        
        The location of the port where the instrument is connected. This doesn't ever need to be changed unless the USB plug is moved.
        
    - `file_path`
        
        The name and path to the file that will store the pressure data. The default is the current directory and uses the date in the name, so if multiple runs occur on the same day, the argument should be changed.
        
    - `sleep_time`
        
        The amount of time in between measurements. All instruments need some sort of buffer time before they are able to read new values. If there is some sort of serial error that occurs, a good first step might be to increase `sleep_time`.
        
    
    Example command: `python PressureRead.py --file_path='Pressures_20210806_2.h5`
    
- RGAScan.py
    
    This script connects to the RGA 100 that does a scan of the partial pressures of molecules inside the chamber. This script uses the library `pyrga` that has built-in functions to talk to the RGA using Python: [https://pypi.org/project/pyrga/](https://pypi.org/project/pyrga/).
    
    Before running install `pyrga`:
    
    `pip install pyrga`
    
    There are the 3 arguments that were discussed in the `PressureRead.py` section as well as some properties of the RGA. None of these arguments need any inputs in order for the code to run successfully, except, on some occasions, `file_path`. Information on this can be found above. Most of these arguments can stay the same no matter what, but are there as options in case the RGA settings change. There are 3 arguments that might be changed more often than the rest, which all have to do with the scan itself are `initial_mass`, `final_mass`, and `steps`.
    
    - `initial_mass`
        
        The mass in amu where the RGA will start its scan. The default value is at the minimum: 1 amu.
        
    - `final_mass`
        
        The mass in amu where the RGA stops its scan. The default value is at the maximum: 100 amu. Right now the RGA will scan its maximum mass range.
        
    - `steps`
        
        The steps per amu during the scan, or how long the RGA measures each mass, right now the default is the minimum time: 10.
        
    
    Example command: `python RGAScan.py --file_path='RGAScan_20210809_1.h5 --steps=15`
    
- TEC.py
    
    This script controls the temperature of the heater and stores both the set temperature, and the current temperature. There is one argument that must be input on the command line every time the script runs, and that is `temp`. Other than that, this script is similar to the others, in which most things don't need to ever be changed, except `file_path`, which should be changed if running the script multiple times in a single day. Once you run this script, DO NOT touch the black controller box, otherwise that will override the script and the output power will turn off.
    
    - `temp`
        
        The set temperature of the heater. Whatever temperature the sample needs to be. This has to be specified every time, because there is no default value.
        
    - `output_power`
        
        In the future, there may be an option to change the maximum power that the TEC outputs, but this is not currently in use. Possible values are -511 to 511 which coincide with -100% (cooling) and 100% (heating).
        
    
    Example command: `python TEC.py --file_path = 'TEC_20210809_3.h5' --temp=30`
    
- ThermoprobeRead.py
    
    This script connects to the Amprobe which reads the temperatures from each thermoprobe that is connected to the inside of the chamber. This has the same 3 arguments that `PressureReader.py` has, and therefore requires no command line inputs to run. See the section on PressureReader.py for more information about the arguments.
    
    Example command: `python ThermoprobeReader.py --file_path = 'Thermoprobe_20210809_2.h5`