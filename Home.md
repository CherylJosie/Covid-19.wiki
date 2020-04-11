Welcome to the Covid-19 wiki! This spreadsheet processes, graphs, and models the Johns Hopkins Covid-19 world time series. Importing updated data is simple and many revealing graphs are generated.

All three raw series are summed to a world total and plotted together for a sanity check on the integrity of the import:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-08-raw-world-.png)

The .ods spreadsheet auto-fills unexpectedly decreasing time series data in confirmed, deaths, recovered with a copy of the previous value (i.e. decreasing value is assumed to be either erroneous or missing entry).

An additional feature of auto-filling is that no manual adjustment of the plot data range is required after importing the latest data. The imported data is auto-filled with a copy of the last/greatest date or datum through to the end of the initialized/plotted cell (chart data) range. All plots still look OK after import, and only minor adjustments of the plot axes formatting may be optionally preferred to zoom in on the dates or ranges of interest.

A daily differentiation series is plotted to detect short-term trends in active cases/day, new cases/day, and deaths/day:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-08-processed-world-.png)

The world plots include a Gaussian model that is visually fit by the user to the deaths data. The deaths/day/100K is calculated from the Wikipedia estimate of [World population](https://en.wikipedia.org/wiki/World_population):

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-08-deaths-per-100k-world.png)

The database can be filtered and plotted by nation:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-08-raw-italy-.png)

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-08-processed-italy-.png)

The nation plots include a Gaussian model that is visually fit by the user to the deaths data. The deaths/day/100K is calculated from the Wikipedia estimate of national population on [each nation's respective Wikipedia page](https://en.wikipedia.org/wiki/Italy):

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-08-deaths-per-100k-italy.png)

Two nations can be compared side-by-side:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-07-deaths-per-100k-spain-us.png)

The two nations can be separated by a time shift for clarity. The model peak still reports the actual timing:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-08-deaths-per-100k-spain-us-shift.png)

The time shifts are controlled by a set of variables called 'offset':

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/Screenshot%20from%202020-04-10%2021-16-18.png)

Additionally, the world Gaussian model can also be offset in time from its associated data for clarity:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/Screenshot%20from%202020-04-10%2021-16-45.png)

Either of the two nation traces can be suppressed by blanking its selector field in the cell variables 'trace':

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/Screenshot%20from%202020-04-10%2020-55-45.png)

Processed metrics of nations can also be compared side-by-side.

New cases metric is apparently an indicator of trends in the spread of the virus (determined by experimentation). When new cases level off or start to fall, the deaths are near peak, per my experience with using this spreadsheet:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-07-new-per-100k-spain-us.png)

The proximity between nearest neighbors can also be plotted for nations/compared between nations.

The active cases are modeled as a square grid fitted across the entire geographical area, based on the population density estimate on Wikipedia. When the distance between active cases levels off or starts to fall, the deaths are near peak, per my experience with using this spreadsheet:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-07-km-per-actuve-spain-us.png)

More examples of these two metrics that are indicative/predictive of a coming peak in deaths/day/100K:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/Screenshot%20from%202020-04-10%2021-09-39.png)

The modeled/actual deaths can be compared against the Imperial College of London Covid-19 Response Team worst-case model for the UK and the US, found here:

[Impact of non-pharmaceutical interventions (NPIs) to reduce COVID-19 mortality and healthcare demand](https://www.imperial.ac.uk/media/imperial-college/medicine/sph/ide/gida-fellowships/Imperial-College-COVID19-NPI-modelling-16-03-2020.pdf)

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-07-deaths-per-100k-italy-us-imperial.png)

Two separate metrics are included for the death rate: %deaths/resolved cases, and %deaths/confirmed cases:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-08-percent-world.png)

If the resolved cases data is not trusted, the %deaths/resolved cases trace can be suppressed:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/2020-04-08-percent-world-2.png)

The resolved cases data and associated traces are suppressed by setting the cell variable 'recovered data good' =FALSE.

The suppressed recovered data affects all charts that use that data:

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/Screenshot%20from%202020-04-10%2021-20-35.png)

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/Screenshot%20from%202020-04-10%2021-21-01.png)

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/Screenshot%20from%202020-04-10%2021-20-51.png)

![](https://github.com/CherylJosie/Covid-19/blob/master/plots/Screenshot%20from%202020-04-10%2021-20-24.png)
