Data runs are automated using the script `OutgassingMaster.py` which depends on 4 additional scripts that are in charge of connecting to each individual instrument:

`TempRead.py` measures the temperatures from the Omega thermoprobe.

`PressureRead.py` measures the pressures from the Edwards pressure reader.

`TEC.py` changes the temperature of the TEC heater and records the set temperatures.

`RGAScan.py` runs the RGA scans, which measures the partial pressures of dilute gases in the vacuum chamber.

More information about these scripts is outlined here: https://github.com/Moore-Lab/outgassing-setup/wiki/Individual-Instrument-Script-Tutorial


`OutgassingMaster.py` runs all measurements simultaneously. After every RGA scan the temperatures and pressures are all recorded. The measurements from each script are saved in one h5 file.

The script only requires the set temperatures for the heater and the time interval between changing each temperature, where `--delay_time` allows you to set the amount of time the pump is on before turning on the TEC and beginning measurements, which are all provided via the command line:

`python .\OutgassingMaster.py --initial_temp 30 --final_temp 60 --temp_increment 10 --time_interval 12 --delay_time 12`

The temperatures should be in C and the time interval in hours.

There is an optional argument that can be added if the script is run when the chamber has remained closed. Adding 'close_chamber` to the command will start the TEC heater right away instead of waiting 12 hours (default) to start heating.

`python OutgassingMaster.py --initial_temp 30 --final_temp 60 --temp_increment 10 --time_interval 12 --close_chamber`

If you want to do a linear temperature run instead of a step ramp up you can run this command:
` python .\OutgassingMaster.py --initial_temp 30 --final_temp 60 --temp_increment 0.5 --time_interval 0.8`
