# 2. Combining data from multiple sources in VStar

With the availability of data from a number of surveys in addition to the [AAVSO International Database](https://www.aavso.org/aavso-international-database-aid), VStar's wealth of observation source plug-ins provide a way to load light curves for a variable from many sources at once.  The recipes in this section show how to combine data for analysis.

* [Period and epoch determination](#period-and-epoch-determination)

[Back to table of contents](https://github.com/AAVSO/VStar/wiki/VStar-Recipes)


***
## Period and epoch determination
In order to refine the period for a variable helps to have it over a wide time span, but often this mean multiple sources and filters.  In some cases the lightcurve is given in flux and VStar converts it to magnitude with an arbitrary zero point.  This lightcurve shows observations for ASAS J112550-5935.6 with ASAS-3 data in V band starting in 2000 and TESS data for sectors 10 and 11 in 2019.
![Light curve initial](https://github.com/AAVSO/VStar/blob/master/doc/wiki/images/recipe_2.001.png)
Looking at the mean magnitudes (Tool-Descriptive Statistics by Series) we see the the V band series has a mean of 9.064.  We want to shift the magnitude of the TESS observations so they, too have a mean of 9.064.  The two TESS sectors have to be shifted separately since they have different means.  

For each TESS sector, load the observations separately (Add to current? not checked).  Find the mean.  For example 2.833 for sector 10.  Use Tool->Magnitude Baseline Shifter to bring this in line with 9.064 - shift by 6.231.  Switch to the Observations tab and save the shifted TESS sector 10 to a file.  Repeat for sector 11.

Now the observations for ASAS-3 and the two TESS sectors can be combined using the Add to Current? option.  For the TESS observations just saved, specify Download or Simple as the source.

Using Analysis->AoV with Period Range to look for a period based on the TESS series generates this phase plot:
![Shifted phase plot - first attempt](https://github.com/AAVSO/VStar/blob/master/doc/wiki/images/recipe_2.002.png)

[Back to top](https://github.com/AAVSO/VStar/wiki/Combining-data-recipes)

