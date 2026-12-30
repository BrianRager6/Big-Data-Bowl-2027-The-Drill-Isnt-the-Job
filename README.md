# The Drill Isn’t the Job

*The Combine’s Drop Drill Matches an NFL Pass Set for Half a Second*

Our NFL Big Data Bowl 2027 project. We compared the drop drill offensive linemen run at the NFL Combine with the pass sets they make in regular-season NFL games.

![Every drop drill rep next to NFL pass sets](the-drill-isnt-the-job/images/drop_vs_nfl.png)

## What We Found

1. **The drill matches the first half second of an NFL pass set, then falls behind.** After a second and a half, the typical NFL lineman is 0.7 yards deeper and moving about twice as fast.
2. **A lineman’s drill numbers mostly don’t match his own NFL pass sets.**
3. **Balance matters a little, and the drill data can’t show it.** The Combine tracking doesn’t record which way a lineman is facing.

Read the full essay in our [Official Writeup](the-drill-isnt-the-job/Official%20Writeup.md), or see the code with its results in our [Kaggle notebook](https://www.kaggle.com/code/brianrager/the-drill-isn-t-the-job).

## What’s in Here

| File | What It Is |
| --- | --- |
| [Official Writeup](the-drill-isnt-the-job/Official%20Writeup.md) | The full writeup |
| [code/big_data_bowl_code.qmd](the-drill-isnt-the-job/code/big_data_bowl_code.qmd) | The R code, for RStudio |
| [code/The_Drill_Isnt_the_Job.ipynb](the-drill-isnt-the-job/code/The_Drill_Isnt_the_Job.ipynb) | The same analysis, set up to run on Kaggle |
| [images](the-drill-isnt-the-job/images) | The chart and the two GIFs |

## How to Run the Code in RStudio

1. Download the data from the [competition page](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027).
2. Make a folder named `data` inside the `the-drill-isnt-the-job/code` folder and put the CSV files in it.
3. Install the R packages: `install.packages(c("tidyverse", "glmmTMB", "gganimate", "gifski"))`
4. Open `the-drill-isnt-the-job/code/big_data_bowl_code.qmd` and run the chunks from top to bottom.

The data isn’t in this repository because the contest rules don’t allow sharing it.
