### GeMS user guide

GeMS is a general management strategy evaluation framework designed to allow the quick comparison of management strategies under different population dynamics scenarios. A management strategy evaluation consists of 3 components:
* Operating model: The operating model for GeMS is a two-area, age- and length-structured population dynamics model with capacity for time-varying parameters in all population and management processes.  
* Estimation model:  Currently, two estimation models exist (with plans to add more): a surplus production model (coded in R) and an age- and length-structured model (coded in AD model Builder) with the capacity to allow growth, natural mortality, and selectivity to vary over time.  
* Harvest control rule (HCR): Currently available HCRs are a fixed exploitation rate, a fixed catch, and a sloped control rule based on proxies of target biomasses and fishing mortalities.

GeMS requires only a control file to begin a management strategy evaluation.  This wiki will walk the user through installing GeMS, setting up the control files, running the simulations, plotting the results, and comparing management strategies.

GeMS is an open source program developed using the R programming language and AD Model Builder. We provide details about the source code here so that interested users can contribute to development.

Simulation studies are a critical component of providing robust management advice, but simulations also are only as good as the assumptions and data on which they're based.  The impact of key assumptions within management strategies and simulations on the results of any management strategy evaluation must be clearly understood before making judgments of the performance of a management strategy.
