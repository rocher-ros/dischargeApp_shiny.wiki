## App to measure discharge in streams using a slug injection.

This app is intended to measure discharge using a slug injection of salt, it requires data recorded with a HoBo conductivity logger and the amount of salt diluted. Also, a correction coefficient of the response of conductivity against NaCl.

We often do these measurements in the field, so I adapted an existing code to a Shiny app for Rstudio, which allows an interactive and easy use to calculate discharge just touching few numbers on the screen. The interface looks like this:
![](https://github.com/gmrocher/dischargeApp_shiny/blob/master/Discharge_app_preview.png)


The calculations are based on this publication  _"Moore, R. D. "Slug injection using salt in solution." Streamline Watershed Management Bulletin 8.2 (2005): 1-6."_
If you are interested about the method have a look at it!

Basically, just uploading the .csv file and touching few numbers to select the peak and the background conductivity, it calculates the Discharge and the time of the peak, which we use to estimate the water travel time in streams.


Developed by G. Rocher-Ros (2016), for internal use at Umeå University. Any third party use is under the users' responsibility. For any questions contact gerardrocher (at) gmail (dot) com
