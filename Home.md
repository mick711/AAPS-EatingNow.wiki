Welcome to the AAPS-EatingNow wiki!

AIMI V19
This version included the AIMI V18 with a small evolution about the DIA.

ISF dynamic, from TDD

iTime to define a safer windows to run AIMI_UAM with a value upper end 900

TIR adjustment for TDD

DIA change for every SMB or Bolus, regarding the size of each one

target management

circadian model apply on ISF, peak time, and DIA

golden number to define the size of the SMB during the iTime duration.

AIMI will look TIR above 180 during the last two hours and up of 30 % the profile during the next hour if it's still the case

AIMI will look the TIR below 75 one hour before and reduce the profile during the next hour

AIMI will make a calculation to propose one basal value for the day, it's recommanded to wait three days before to change

In this version if you set iTime to 900 or something between 400 and 900, AIMI will totaly replace oref1, after the first manual bolus.

Dia in the profile can be set upper end 9 value.

A new function is working, after the manual bolus > iTime_starting_bolus, AIMI will force the basal 500% during the next 20 minutes.

Then in my last test, we found easier to start with a bigger bolus and let the Basal 500% diffuse a continue insulin during 20 minutes. Some user, like me, send an other manual bolus at the end of the meal and get a second basal 500% during 20 minutes. This actions make the curve flat most of the time or stabilise the post meal time on a line during the next two hours. No change about the settings in this version.