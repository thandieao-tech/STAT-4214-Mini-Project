# Project Descpription:
The data for this question, found in the file butterfly.csv, consist of a time series of population
counts for subpopulations of an alpine butterfly, Parnassius smintheus (Roland and Matter 2016,
doi: 10.5061/dryad.tp324). Roland and colleagues have monitored the size of P. smintheus
populations in 21 alpine meadows in, Alberta, Canada since 1995. They used mark-release-recapture
methods to estimate population sizes (Nt) in each year (t) from 1995 to 2015, based on numbers
of adults observed in August of each year. In addition to the count data, Roland et al. provide 90
potential weather covariates. Examples of weather covariate names and definitions are:
• janextmax: extreme maximum temperature in January
• janextmin: extreme minimum temperature in January
• janmeanmax: mean maximum temperature in January
• janmeanmin: mean minimum temperature in January
• janmean: mean temperature in January
• jansnow: amount of snow on the ground on January 15th
• jansnowfall: amount of snow that has fallen since December 15th

Other predictors are similar, with the initial 3 letters indicating months. Weather variables are
for the interval from August of year t to August of year t + 1. Therefore, each line of data includes
weather variables for August through December of the same year, and January through July of the
following year (not the calendar year). For example, if the year is listed as 1995, the population
estimate is for August 1, 1995, but the weather data are for August 1995 through July 1996 (i.e.,
they occur after the population measure). The data in butterfly.csv is cleaned and includes
data through 2014 for the 11 meadows for which complete time series data are available with only
predictors the that are complete. An additional file (butterfly pred.csv) contains the meadow
ID and population estimate for all 11 meadows in 2015.
The goal of this analysis is to build a model that uses weather to predict population size across
years, and to identify weather variables that may be important for further exploration in this system
(i.e. you will conduct analyses geared towards exploration and prediction). You must build and com-
pare at least 4 models, one of which must represent a specific hypothesis based on your knowledge
about butterflies (at whatever level this is). The models must be compared both using within sample
and out of sample metrics. For the latter, you will need to leave out a complete time series of one
of the meadows before you build and compare your models. Finally, predict the population sizes for
2015 for all the meadows using your models and compare using out of sample metrics. Additionally, in the conclusion, discuss the applicabilit
