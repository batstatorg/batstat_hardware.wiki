# BatStat

## The wish:
We want to build a hardware platform that allows for easy measurements of different LiPo batteries to have data like the data on https://lygte-info.dk more easily available.

The idea is the hardware should be affordable and easy to get, so that anyone with a desire to benchmark their collection of batteries can do so, and submit their results to a common database.

## The plan
This is still up in the air.  
A few point ideas:

* Everything should be done over git / wiki / some other collaborative platform
* Hardware features:
  - Chemistries
  - Capacities
    - charge/discharge rates
  - Should it even charge?
  - ESR measurements?
  - Protection
  - Ambient temperature/Rh
  - Cell temperature
  - LOG to SD
  - UI?
* Software:
  - Data format
    - JSON, CSV, HDF5, Other?
    - Author
    - Date
    - Charge/discharge curves
    - Temp/RH/other sensors
  - Some sort of website with a battery comparator
    - Allow to add n batteries
    - List comparison (ESR, Capacity, ...)
    - Graph comparison (charge/discharge curve)
    - Hover over markers?
    - Zoom?

## Data handling:
The hope is that multiple people will have these testers, allowing them to test batteries they have access to.  
The hardware should then generate suitable log files that can be submitted as a PR to a main batstatorg repo. Maintainers of this repo should look at and merge/not merge the submitted files, depending on the quality.  
Do the submitted files seem reasonable? Is this the magical 100Ah 18650 from megaburn inc. ?

## ??? 
    
