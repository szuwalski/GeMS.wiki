to come
(mishmash progress notes, look away!)

Questions to ask:
Does the model fit my data? (How do I answer this?)
Did the model converge? (Check the gradients.)
Why doesn't my production model fit the data? (Check the starting values/modifiers for K and r.)
Do I have any parameters that are time-varying and therefore a vector? (Make sure the vector length equals SimYear.)

Error messages often pop up in the harvest control rule if the model is improperly specified.
(SpBio<BMSY) NAs are not something or other.
This is usually because a parameter is incorrectly specified (e.g. t0n is 2, so there are age classes with length <0 or a parameter specified as a vector is too short).

Error in plot comparisons when underlying operating model is different.

Future additions:
 Different selectivity forms.
 Economics.
 User inputted harvest control rule.
 Tagging/Growth data.
 