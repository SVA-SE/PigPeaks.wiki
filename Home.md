# Welcome to the PigPeaks wiki!

PigPeaks is a framework created to apply syndromic surveillance (SyS) on swine reproduction data, coming from the production management software PigVision. The farm's SyS results are presented on a user-friendly dashboard, where the farmers can easily access.

# How to use PigPeaks?

First, go to the root and open the script _Definitions.r_, and make sure you agree with the assumptions made, if not change them. 

Then, open the csv file named _Table_Indicators_CSV.csv_ which contains all the indicators available on PigVision for monitoring reproduction swine farms. There, choose which indicators you consider useful to monitor on your farm by setting TRUE on the column "indicators to keep", and FALSE on the ones that you do not want to monitor. Also, users can modify the labels in the column "indicators labels" if desired. All other columns are not subject to be changed.

Next, open the script _Settings.r_ and fill in the information on "database connection settings". On the remaining script, accept the default arguments or change the ones you consider needed. 

To successfully start using PigPeaks, you have to run the scripts inside "R" folder in the following order:

## _1-extract data from database.r_

This script, as the name says, extracts the farm's production data from PigVision. This assumes that the computer used has access to the PigVision program.

## _2-create raw data arrays.r_

With the data already extracted, this script "2" groups the data into matrices, where each row is a day, and each column is a different sow. Also creates 2 data frames with every date (by day and by week) from 'start.date' (chosen in Settings.r script).

## _3-tabulate indicators.r_

This script organizes the data into indicators. Only the indicators that you choose on the csv file are presented.
