@echo off
:: Script: Ops 201 Class 08 Ops Challenge Solution
:: Author: Hyon KIl with the aid of cc
:: Date of lates revision: feb 23rd 
:: Purpose: Backups everything from the user's desktop to an external E drive

:: Main

robocopy C:\Users\j.thompson\Desktop E: \MIR
shutdown -s -t 30



:: End