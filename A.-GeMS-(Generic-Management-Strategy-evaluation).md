## GeMS user guide
### What can GeMS do?
GeMS is a generic management strategy evaluation framework designed to allow the quick comparison of management strategies under different population dynamics scenarios. Example questions that can be answered with GeMS include:
* What is the value of improved assessment methods or data for assessment?
* How would implementing an MPA or changing gear types impact maximum sustainable yield?
* How does the performance of a management strategy using a production model change (in terms of long term yield) under scenarios in which climate change influences somatic growth?
* How does movement between two populations impact the performance of age-structured assessment methods?
* How would changes in species interactions (via range shifts, for example) influence the potential yield of a given species?

### How does GeMS work?
GeMS uses a simulation framework to answer these questions, which consists of 3 components:
* Operating model: The operating model for GeMS is a two-area, age- and length-structured population dynamics model with capacity for time-varying parameters in all population and management processes.  
* Estimation model:  Currently, two estimation models exist (with plans to add more): a surplus production model (coded in R) and an age- and length-structured model (coded in AD model Builder) with the capacity to allow growth, natural mortality, and selectivity to vary over time.  
* Harvest control rule (HCR): Currently available HCRs are a fixed exploitation rate, a fixed catch, and a sloped control rule based on proxies of target biomasses and fishing mortalities. The capacity for a user defined control rule will be added.

GeMS requires only a control file to begin a management strategy evaluation. Control files can draw information from existing assessments or be purely hypothetical. This wiki will walk the user through installing GeMS, setting up the control files, running the simulations, plotting the results, and comparing management strategies. GeMS is an open source program developed using the [R programming language](https://www.r-project.org/) and [AD Model Builder](http://www.admb-project.org/). We provide details about the source code here so that interested users can contribute to development. Simulation studies are a critical component of providing robust management advice, but simulations also are only as good as the assumptions and data on which they're based.  The impact of key assumptions within management strategies and simulations on the results of any management strategy evaluation must be clearly understood before making judgments of the performance of a management strategy. This wiki is meant to be only a quick introduction to GeMS; for a more complete description see the publication describing its release and the accompanying vignette.

### What can't GeMS do?

GeMS is not a replacement for a stock assessment. As GeMS is generalized, it will likely not be able to capture all of the idiosyncrasies of existing assessments. However, users can modify the forked code to resemble their assessments if desired.
