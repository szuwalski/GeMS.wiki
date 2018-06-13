
The control file houses all of the user input for GeMS; a template control file called "Master_CTL.csv" is contained in the root directory of this repository.  No entries may be deleted in this template or GeMS will not run. The control file has several important parts:
* Simulation controls
* Sampling parameters
* Life history, fishery details, and historic fishing mortality for population 1
* A switch for inclusion of a second population
* Life history, fishery details, and historic fishing mortality for population 2, if indicated
* Controls for the age- and length-structured assessment and production models

Parameters associated with life history, fishery details, historic fishing mortality, and sampling parameters may be entered as a single value or as a vector.  Entering values for, say, natural mortality as a vector allows the user to model changing mortality over time and evaluate the performance of different assessments and HCRs under these changes. The value of improved surveys could also be assessed by making the coefficient of variations (CVs) smaller on the fishery independent indices of abundance (for example).  When entering values as a vector, take care to ensure that the length of the vector is the same as the total number of years in the simulation (`SimYear`). 

### Simulation controls
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile.png)

The simulation controls include the number of simulated stocks (`Nsim`), the total number of years over which the simulation runs (`SimYear`), and the year in which the management strategy evaluation starts (`InitYear`). `SimYear` must always be larger than `InitYear` and `Nsim` must always be at least 2. The type of estimation model (production or age- and length-structured) is specified here (`AssessmentType`) and the existence of a fishery independent survey is also defined (`FisheryIndepenDat`). The year in which the data for assessment begins can be changed from the initial year of the simulation by changing (`start_assessment`). Options for plotting are included here as well (`LifeHistoryPlots`, `EstimationPlots`, `AssessmentData`, `PlotYieldCurve`). If these options are selected, an array of plots will be output to `plots/` in the working directory.

### Sampling parameters 
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile1.png)

Data from the operating model are sampled with uncertainty to mimic the measurement error inherent in data collection.  Sampling uncertainty by area for catch (`CatchCVn` & `CatchCVs`), CPUE indices (`CPUEcvN` & `CPUEcvS`), and fishery independent indices (`IndexCVn` & `IndexCVs`) are sampled with bias-corrected log-normal CV.  Length sampling for catch and the survey (if present) is determined in numbers of samples (`LenSamplesN` & `LenSamplesS`) which are then sampled from the true distribution of lengths. The number of length bins into which data are partitioned is user-defined (`LengthBinN`) and consists of equally-spaced bins in a vector from 1 to 105% of the maximum length achieved by the species as defined by the growth parameters (see below).  

### Life history for area 1
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile2.png)

Life history parameters determine the internal dynamics of the simulated populations. A full description of the equations underpinning the population dynamics can be found HERE. Natural mortality (`NatMn`) is input as an instantaneous rate.  Length-at-age is calculated by a modified Von Bertalanffy curve and accepts parameters determining the growth rate (`VonKn`), the maximum length (`LinfN`), and the age at which length equals 0 (`t0n`). A logistic curve is specified for maturity in which the age at 50% maturity (`mat50n`) and the age at 95% maturity (`mat95n`) are specified.  Weight at age is a traditional power function of length with parameters alpha (`alphaN`) and beta (`betaN`). The proportion of individuals at age moving from one population to the next (if there are two populations) is an increasing logistic function with the age at which 50% of individuals move (`Move50n`) and the age at which 95% of individuals move (`Move95n`) are specified. This curve can be scaled down from a maximum value of 1 by specifying `MaxMovingN` to a value from 0 to 1 (values outside of this range are not allowed.  Recruitment is specified as a Beverton-Holt curve parameterized in terms of steepness (`steepnessN`) and unfished recruitment (`RzeroN`). Recruitment variability can be specified as random bias-corrected log-normal error from the recruitment curve (`sigmaRn`).  

### Fishing characteristics for area 1
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile3.png)

Fishery selectivity is specified as an increasing logistic function of length in which the length at 50% and 95% probability of capture are input by the user (`sel50n` and `sel95n`, respectively). Survey selectivity is also specified as an increasing logistic function of length in which the length at 50% and 95% probability of capture are (`surv50n` and `surv95n`, respectively). Other forms of selectivity and changes in catchability will be built into later versions.

### Fishing history for area 1
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile4.png)

The fishing history for the simulated population is specified as a vector of instantaneous fishing mortalities (`HistoricalFn`).  For simulations in which a larger variety of historical Fs are desired, lognormal error can be added to the Historical Fs by increasing the specified standard deviation (`PastFsdN`). Harvest control rules currently available include FMSY, constant catch, constant F, or a sloped control rule and are specified by changing `HarvestControlN`. If constant catch is selected, the amount of the constant catch must be entered at `ConstantCatchN`. If constant F is selected, the desired fishing mortality must be input in `ConstantFn`. If a sloped control rule is selected, the slope of the descending limb (`HCalphaN`) and the proportion of the target biomass at which no fishing occurs (`HCbetaN`) must be specified.

### Multiple populations
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile5.png)

If a second population is to be modeled (for example, in movement or MPA studies), the `TwoPop` flag must be set to 1 and the sections describing the life history, fishing history, sampling characteristics, and fishery characteristics must be filled in for the second population.

### Age-structured assessment options
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile6.png)

Most of the age-structured assessment options determine what parameters are estimated and how.  Penalty terms and smoothness terms are used to ensure the estimated parameters like fishing mortality and recruitment deviations do not wander into unrealistic space.  Input values for determining whether natural mortality (`EstM`) or growth parameters (`EstGrowthK`, `EstLinf`) are estimated should be negative when not estimating them and be positive and in the 'phase' of estimation when estimating. If natural mortality, selectivity, or growth parameters are to be estimated as time-varying in the assessment, they must be positive and represent the 'phase' in which they are estimated. Otherwise they should be negative.  If any of these three time-varying processes are estimated, calculation of proxy reference points (B35%) are done on the basis of an average of a specified number of years at the end of the estimated population dynamics (`ProjectTimeVary`). Finally, a .PIN file is written that designates the starting points for parameters in the estimation process. `InitValSig` gets the standard deviation for a normal error term `(~N(1,InitValSig))` multiplied by the true parameter value.

### Production model assessment options
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/CTLfile7.png)

The production model requires starting values for the optimizer and the estimation process can be sensitive to these values. An initial value for the carrying capacity (K) is specified as the unfished biomass (calculated internally in GeMS) times some constant (`InitBzeroMod`). An initial value for the intrinsic growth rate (r) is specified as some small value between 0 and 0.5 (`InitGrowthRate`). If the available data begin after the fishery began, it may be necessary to estimate the initial stock size--`estInit` is a switch that estimates the initial stock size when it equals 1. `InitBioProd' is the initial value of the estimated parameter that adjusts `K` to produce the initial stock size. `InitBioProd` must be between 0 and 1.