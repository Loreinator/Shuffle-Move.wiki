##Move Simulations set too high

Open the preferences.txt file at your current save location, and edit the lines for the following entries to these values:

`BOOLEAN AUTO_COMPUTE false`

`INTEGER NUM_FEEDERS 5`

`INTEGER FEEDER_HEIGHT 0`

Then save the file. Your program will now launch and not immediately compute the simulation, nor will it attempt to use more than 5 instances per move.