##Introduction
This code is all about profiling Timepix data.

##Scripts

* `profile-dataset.py`: Profiles Timepix frame information from IEAP (CTU Prague) ROOT files, producing a JSON file.
* `display-profile.py`: Creates an HTML page displaying dataset information from the JSON files produced by `profile-dataset.py`.
* `condense-time-info.py`: Condenses Timepix frame information from a Mafalda ROOT file into a binary format to aid profiling the data quickly.
* `profile-time-info.py`: Profile Timepix frame information from a dataset profile binary file (_work in progress_).
* `plot-run-time-all.py`: Plots the number of frames in each day of each month for one detector's dataset.
* `make-all-page.py`: Creates an HTML page displaying the monthly plots from the whole dataset scan.
* `plot-run-time-day.py`: Plots the number of pixes per second for every frame found in a specified day for a specified number of frames in the dataset profile binary file. The script creates a profile plot for each hour within the day in a sub-directory of the specified output directory.
* `make-day-page.py`: Creates an HTML page displaying the hourly plots for a given day with the output of `plot-run-time-day.py`.

##Tools

###Profiling Timepix data

###Condensing Timepix data

##Profile plots

###Day profile plots - by day

```bash
$ python plot-run-time-day.py $INPUT_PATH $OUTPUT_PATH $DAY_STRING $NUM_FRAMES $START_FRAME
```

* `$INPUT_PATH`: path to the dataset profile binary file (should end in `.bin`).
* `$OUTPUT_PATH`: the location for the output (including the log file).
* `$DAY_STRING`: string representing the day to profile, in the format `"%Y-%m-%d"` (see the Python [time](https://docs.python.org/2/library/time.html) object for format details).
* `$NUM_FRAMES`: the number of frames to profile (integer).
* `$START_FRAME`: the starting frame (the script will skip to this frame before starting the profile).

```bash
$ python make-day-page.py $INPUT_PATH $OUTPUT_PATH
```

* `$INPUT_PATH`: path to the dataset profile binary file (should end in `.bin`).
* `$OUTPUT_PATH`: the location for the output (including the log file).