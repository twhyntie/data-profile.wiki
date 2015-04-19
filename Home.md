Welcome to the data-profile wiki!

##Scripts

* `plot-run-time-day.py`: Plots the number of pixes per second for every frame found in a specified day for a specified number of frames in the dataset profile binary file. The script creates a profile plot for each hour within the day in a sub-directory of the specified output directory.

##Tools

##Profile plots

###Day profile plots - by day

```bash
python plot-run-time-day.py $INPUT_PATH $OUTPUT_PATH $DAY_STRING $NUM_FRAMES $START_FRAME
```

* `$INPUT_PATH`: path to the dataset profile binary file (should end in `.bin`).
* `$OUTPUT_PATH`:
* `$DAY_STRING`: string representing the day to profile, in the format `"%Y-%m-%d"` (see the Python [time](https://docs.python.org/2/library/time.html) object for format details).
* `$NUM_FRAMES`: the number of frames to profile (integer).
* `$START_FRAME`: the starting frame (the script will skip to this frame before starting the profile).


