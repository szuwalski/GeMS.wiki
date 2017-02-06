Control files house all of the specifications of the simulation controls, operating model, estimation model, and harvest control rule. A template called "Master_CTL.csv" is contained in the uppermost directory of the repository.  No entries may be deleted in this template or GeMS will not run. The control file has several important parts:
* Simulation controls
* Sampling parameters
* Life history, fishery details, and historic fishing mortality for population 1
* A switch for inclusion of a second population
* Life history, fishery details, and historic fishing mortality for population 2, if indicated
* Controls for the age- and length-structured assessment and production models

### Key control file decisions
Life history types?
Two populations or one?
What kind of estimation model?
What kind of harvest control rule?
What kind of data are available for assessment?
How 'good' are the data for assessment?
Do any of these processes change over time?



### Simulation controls
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile.png)

The simulation controls include the number of simulated stocks (Nsim), the total number of years over which the simulation runs (SimYear), and the year in which the management strategy evaluation starts (InitYear). SimYear must always be larger than InitYear and Nsim must always be at least 2. The type of estimation model (production or age- and length-structured) is specified here (AssessmentType) and the existence of a fishery independent survey is also defined (FisheryIndepenDat). Options for plotting are included here as well (LifeHistoryPlots, EstimationPlots, AssessmentData, PlotYieldCurve).

###Sampling parameters
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile1.png)
Data from the operating model are sampled with uncertainty to mimic the measurement error inherent in data collection.  Sampling uncertainty by area for catch (CatchCVn & CatchCVs), CPUE indices (CPUEcvN & CPUEcvS), and survey indices (IndexCVn & IndexCVs) are sampled with log-normal coefficients of variation.  Length sampling for catch and the survey (if present)  is determined in numbers of samples (LenSamplesN & LenSamplesS). The number of length bins into which data are partitioned is user-defined (LengthBinN) and consists of a equally spaced bins in a vector from 1 to 1.05 times the maximum length achieved by the species as defined by the growth parameters (see below).  

###Life history for area 1
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile2.png)
If you do not know the maximum age of your species, an estimate can be calculated from the specified natural mortality (or vice versa; Hoenig, 1984).

###Fishing characteristics for area 1
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile3.png)

###Fishing history for area 1
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile4.png)

###Multiple populations
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile5.png)

###Age-structured assessment options
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile6.png)

###Production model assessment options
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile7.png)
