This section will cover the setup of a versatile yet fairly basic alarm system on your _RaspberryMatic_. Out of the box, the _RaspberryMatic_ installation comes without any logic for the alarm system allowing you to setup a system that behaves exactly as required for your own unique situation. In this how-to, we will document how to setup a common scenario using a basic template that can be expanded upon as per your own needs.

## Overview

The Alarm system in this example will be based on 3 different modi (excuse the star-trek references):

1. **shields-down**  
  Alarm is off
2. **shields-up**  
  The alarm is protecting the outside of your building only. Use this when people are still inside the building. For example when you go bed,  but still want to be able to move around your house to go to the toilet, or the fridge, etc..
  Use this to arm the door/window sensors etc
3. **max-shields**  
  The alarm is protecting your entire building. Use this when there is no-one at home. Any movement inside the building will also trigger the alarm.
  Use this to in addition to the door/window sensors also arm the movement/presence detectors etc..

The basic idea behind this setup is to create a couple of system variables, and some automation rules to manipulate or act upon these.

## Alarm Modi

### System Variable

The very first thing we will have to do is to create a system variable to store the current state of the alarm.

Go to _settings --> system variables_ and create a new variable as per below screenshot:  
<img src="images/guides/alarm/alarmmodi_sysvar.png" width="250px" align="left">  


Name: **alarm_status**  
Type: **Value list**  
Values: **shields-down; shields-up; max-shields**  
