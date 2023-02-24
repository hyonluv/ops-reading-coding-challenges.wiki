### Ops Challenges from CLass 7 201d6 and going forward will be here.   COde Fellows student and aspiring ethical hacker 

#!/bin/bash

# Script: Ops 201 Class 07 Ops Challenge Solution
# Author: hyon kil with tudoring from connie chavez
# Date of lates revision: 14 Feb 2023
# Purpose: this script Uses lshw to show the information up on a monitor

# Main
#Name of the computer 
sudo lshw | grep -v " "
# C3PU 
sudo lshw | grep -A 8 "*-c3pu" | grep -v "abilities" | grep -v "parameters" | grep -v "type"
#RAM
sudo lshw | grep -A 3 "*-mem" 
#display adapter
sudo lshw | grep -A 12 "*-display" | grep -v "obviousname" | grep -v "type"
#network adapter
sudo lshw | grep -A 15 "*-networka"



# End

