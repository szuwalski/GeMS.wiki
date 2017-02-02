Production models are ubiquitous because they are easy to fit and require few data, but it's often unclear how they perform when assumptions are violated. THESE ARE THE BIG ASSUMPTIONS.

GeMS allows quantitative testing of production models under an array of circumstances.

For example, GeMS can easily answer the question, "How well can a population with cod-like characteristics be managed using a Schaefer model?" Set up control file. Select 'production model'. Be sure of THESE things. Write a short script.
![](https://github.com/szuwalski/General-MSE/blob/master/Cod_1_Production/plots/ProductionFits_Cod_Base_CTL.png)

A production model can fit the data reasonably well, but the catch recommendations returned from applying the selected harvest control rule using FMSY and BMSY estimated from the Schaefer model do not reach those calculated using the true values.  This is due in large part to errors in the estimation of the reference points FMSY and BMSY from the production model.

![](https://github.com/szuwalski/General-MSE/blob/master/Cod_1_Production/plots/ProductionRefPoints_Cod_Base_CTL.png)

Given the poor fits of the Schaefer model to the data, it is natural to ask, "Under what circumstances can a Schaefer model be used to manage a stock without sacrificing yield?" There are many variables that may be adjusted to ask this question, but one of the most important is steepness--a key determinant of stock productivity.  By replicating the analysis above with steepness decreased to XX, we can produce identical plots to those above and compare the performance.

![](https://github.com/szuwalski/General-MSE/blob/master/Cod_1_Production/plots/ProductionFits_Cod_LowProd_CTL.png)

Visually the model fits look very similar, but the estimated total allowable catches are much closer to the 'true' values for the simulated stock with lower productivity (a lower steepness). This stems in large part from a better ability to estimate reference points. 

![](https://github.com/szuwalski/General-MSE/blob/master/Cod_1_Production/plots/ProductionRefPoints_Cod_LowProd_CTL.png)

Unfortunately, very few stocks display steepnesses this low. This suggests limited usefulness for Schaefer models in management. Still, managing with a Schaefer model is able to maintain the stock around a target biomass (at least in a nearly deterministic setting as modeled here), which is an important facet of management.

NEXT QUESTION

![](https://github.com/szuwalski/General-MSE/blob/master/Cod_1_Production/plots/ProductionFits_Cod_Base_CTL.png)

This figure shows this.


Plot results

Compare results

