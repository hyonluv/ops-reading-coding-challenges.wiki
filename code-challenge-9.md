# i had to call it a night i have a docs appt.  
Get-EventLog -hyonl System -After$February 14, 2023 11:26:16 PM[Environment]::("C:\Users<hyonl>\Desktop")("Desktop")Join-Path-("C:\Users<hyonl>\Desktop")"last_24.txt"("C:\Users<username>\Desktop")


# Script: Ops 201 Class 09 Ops Challenge Solution
# Author: hyon kil assisted by Connie chavez
# Date of lates revision: 16 Feb 2023
# Purpose: 
# Output all events from the System event log that occurred
# in the last 24 hours to a file on your desktop named last_24.txt

$Begin = Get-Date -Date '2/15/2023'
Get-EventLog -LogName System -After $Begin > ".\desktop\last_24.txt"


# Output all "error" type events from the System event log to a file
# on your desktop named errors.txt


Get-EventLog -LogName System -EntryType Error > ".\desktop\errors.txt"


# Print to the screen all events with ID of 16 from the System event log.


Get-EventLog -LogName System -InstanceId 16


# Print to the screen the most recent 20 entries from the System event log

Get-EventLog -LogName System -Newest 20


# Print to the screen all sources of the 500 most recent entries in the
# System event log. Ensure that the full lines are displayed
# (erase all of the _ and show the entire text).

Get-EventLog -LogName System -Newest 500 | Format-Table -Wrap
Footer
© 2023 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Docs](https://docs.github.com/)