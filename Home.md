# CHaMP/ISEMP BioEnergetics Code


# Using the BioE.R Code #
The CHaMP/ISEMP bioenergetics code is freely available upon request.  For access, contact Matt Nahorniak of South Fork Research at:  matt@southforkresearch.org (541 740-5487).  For complete instructions, consult the file "BioE User Guide" word document.

# Overview #
The Wisconsin Bioenergetics model, as described in [1, 2], has been coded into R, a free open source programming language, for use within the ISEMP (Integrated Status and Monitoring Program) program.  This document is intended as a user’s guide for this R based Bioenergetics program.    

The Bioenergetics model calculates fish growth by solving the energy balance equation:

 	Consumption = Respiration + Egestion + Excretion + Growth

The model inputs initial fish weights and information about the habitat (temperature, prey information), from which it calculates growth over time, based on species specific equations for consumption, respiration, egestion, and excretion.  For a given species, one of three consumption equations will be specified.  Similarly, one of two respiration equations and one of three egestion/ excretion) equation sets are used for a given species.  This implementation of the model does not include weight losses due to reproduction.

The Bioenergetics model can be run in three different simulation modes.  The first mode takes inputs as described above and outputs fish growth.  For the 2nd mode, total fish growth is instead used as an input, and average p-values are calculated.  For the 3rd mode, total consumption is input by the user and average p-values are calculated.

A single species of fish can be modeled with each run of the model.  However, multiple sites can be modeled simultaneously, for as many time steps as the user requires.   “Site” is defined, for this program, as a set of temperature, p-value, and prey inputs over time of the simulation.  All sites simulated simultaneously must be run the same number of time steps (days).  For each site modeled, the user may model more than one fish (as defined be start weight, and, if applicable, end weight or consumption).
	
This document does not serve as a technical description or justification for the science behind the model implemented.  Scientific justifications and descriptions of the model are in [1] and [2].

1.	Bouwes, Nicolaas.  Weber, Nicholas.  Eco Logical Research, Inc.
ISEMP (Integrated Status and Monitoring Program): Lesson Learned Synthesis Report, CHAPTER 8: Growth Potential Models (pages 139 – 152).  

2.	Hanson, Paul C., Johnson Timothy B., Schindler Daniel E., and Kitchell James F.   Fish bioenergetics 3.0 for Windows, Madison, Wisconsin, p.E-6, (1997)


# Files and documents included #

### BioEnergetics Code User's Guide and Documentation ###
* BioE User Guide_2_17_15.docx

### R-Code Files ###
* BioE.R: This is the main program that the user must open and run
* BioE_Functions.R: Most of the functions called by the main program are in this file.

### User Defined Input Files ###
* Input_BioE_Header.csv: See user's guide for details
* Temp_P_Prey_Input.csv: See user's guide for details
* Weights_Consumption_Input.csv: See user's guide for details

### Fish Parameter Lookup Tables ###
* Input_BioELookup_Tables.csv contains bioenergetic constants for many commonly modeled fish.  Users may add or modify this table as needed.  Users should always verify that these values are correct for this being modeled.




