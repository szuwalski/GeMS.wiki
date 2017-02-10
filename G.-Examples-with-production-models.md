Production models are ubiquitous because they are easy to fit and have low data requirements, but they also contain assumptions that are not necessarily biologically consistent. For example, mortality and reproduction are pooled, all individuals are considered identical in the population (e.g. there is no reproductive difference between a 1 kg and a 20 kg fish), and parameters do not vary over time.  GeMS allows quantitative testing of production models under an array of circumstances that can be designed to understand how badly violations of these assumptions influence management outcomes.

For example, GeMS can easily answer the question, "How well can a population with cod-like characteristics be managed using a Schaefer model?" More specifically, "What are the relative errors in references points and recommended catches resulting from calculating these quantities from the output of a surplus production model?"  The first step in answering this question is setting up the control file with the characteristics desired in the simulation (see "Cod_Base_CTL") and  designating 'production model' as the assessment type. Following the example presented in "A simple example", the following fits to the data can be generated.

![](https://github.com/szuwalski/General-MSE/blob/master/Cod_1_Production/plots/ProductionFits_Cod_Base_CTL.png)

A production model can fit these data reasonably well, but catch recommendations returned from applying the selected harvest control rule (i.e. using FMSY and BMSY estimated from the Schaefer model) do not reach those calculated using the true values.  This is due in large part to errors in the estimation of the reference points FMSY and BMSY from the production model.

![](https://github.com/szuwalski/General-MSE/blob/master/Cod_1_Production/plots/ProductionRefPoints_Cod_Base_CTL.png)

Given the poor fits of the Schaefer model to the data, it is natural to ask, "Under what circumstances can a Schaefer model be used to manage a stock without sacrificing yield?" There are many variables that may be adjusted to ask this question, but one of the most important is steepness--a key determinant of stock productivity.  By replicating the analysis above with steepness decreased to 0.45, we can produce identical plots to those above and compare the performance.

![](https://github.com/szuwalski/General-MSE/blob/master/Cod_1_Production/plots/ProductionFits_Cod_LowProd_CTL.png)

Visually the model fits look very similar, but the estimated total allowable catches are much closer to the 'true' values for the simulated stock with lower productivity (a lower steepness). This stems from a better ability to estimate reference points. 

![](https://github.com/szuwalski/General-MSE/blob/master/Cod_1_Production/plots/ProductionRefPoints_Cod_LowProd_CTL.png)

Unfortunately, very few stocks display steepnesses this low. This suggests limited usefulness for Schaefer models in management. Still, managing with a Schaefer model is able to maintain the stock around a target biomass (at least in a nearly deterministic setting as modeled here), which is an important facet of management.  Several other examples are available in the repository that outline ways to explore the effects of:
 * Changes in selectivity on management performance (Cod_2_Selectivity), 
 * Exchange of individuals between two populations (Cod_3_Movement), and
 * Implementation of a marine protected area (Cod_4_MPA).

A large variety of questions can be asked of the performance of production models, but even more can be asked using an age-structured stock assessment.


