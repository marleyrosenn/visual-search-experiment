# Response time in conjunction vs. single-feature visual search

This repo contains a psychology experiment with simulated data and an analysis. My experiment is executed in PsychoPy and measures the time it takes someone to find a target object in two different types of visual search tasks (single-feature and conjunction).

## What's in this repo

- `task/` — contains all the files necessary to run the task including the task itself, the python script for it, the conditions file that assigns the image for each trial to its corresponding search type, and the folder with the images themselves. When the experiment is run, a - `data/` — subfolder is automatically generated here.
- `data/` — contains a singular file with the data of 50 simulated participants that I used for my analysis.
- `analysis/` — contains an APA-style report in multiple formats (.qmd and pdf) of my experiment run with simulated data. It also contains the images necessary to produce this report.

## Running the task

To run the task, download PsychoPy, then download the "task" folder located in this repo. Open the file titled "rosen_task.psyexp" in PsychoPy and run it by clicking the green play button in the top panel. After running the task, your data will appear in the "data" subfolder.

## A note on the data

I completed this project as a final project for PSY-110: Coding for Psychology at Tufts University with Dr. Heather Urry. The goal was to design and create a simple one-factor, two-level, psychology experiment in PsychoPy, simulate the results, and analyze them. It's important to note this task hasn't yet been run on real subjects. 
