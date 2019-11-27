1. Sometimes there is more than one data row for a single timestamp in the same station, and the data values diverge wildly. For example, for 11:00 and 11:30 on March 23rd, 2004 in WSU Prosser. In this example, one row appears to have null data that can be excluded while the other row for the same timestamp appears to have more realistic data.

2. In many cases, the Wind Gust speed is a large number that exceeds known wind speeds ever recorded on Earth, whereas it might make more sense to have an N/A or null value in the field rather than a number to indicate erroneous or unknown values. One example is at WSU Mt Vernon on May 3, 2009 from 00:15 through 06:30.

3. For temperature values, sometimes a field appropriately has N/A values but when you switch over to metric, there are spurious numeric values for the same station and timepoint. For example, at WSU Prosser at 11:00 and 11:30 on March 23rd, 2004,  -17.8 is used for the Celsius temperatures when the N/A is used for Fahrenheit temperatures for the same timepoints. Similarly for atmospheric pressure, in English units there is an NA but in Metric it is 0. I think having NA for both would be appropriate.

4. This is more of a subjective design choice, but I think the ISO standard for midnight timestamps is to use 00:00 instead of 24:00, and I know in many programming languages, the 00:00 format is preferred over 24:00. For example the timestamp December 31st, 2005 24:00 gives an error, but the equivalent January 1st, 2006 00:00 works fine.


***

Errors

Missing timestamps
When a handful are manually checked, the timestamps with missing data are indeed missing, so there will probably
be no point in trying to re-download the data.

Timestamps with duplicate, conflicting data
I think a good strategy would be to pick the one that has the least difference in terms of air temperature
when compared with the timepoint immediately before and after, and discard. Sometimes, the values are way off, so it is important to
remove these spurious points. For example, the 330101 station_id, some fields have extreme values
that appear to be placeholders for missing data. (e.g. Wind Gust being 44703.6 m/s)


330101, 2001-04-01

2017-02-06 22:21:55,765 - DEBUG - station_id: 330101, timestamp: 2004-09-17 14:45:00



Data that appears as N/A on the webpage in Fahrenheit units for some reason gets converted to numbers in metric. N/A's
in Fahrenheit seem to get converted to -17.8 C

Data rows that has a large wind gust also seem to have many N/A and ridiculous values in other columns, at least in
station_id 330101. It's not a perfect correlation. How about others? Maybe we need to download in Fahrenheit and
convert by multiplying?

Temp - Fahrenheit to Celsius: (Degs Fah -32)*(5/9) = Degs Celsius

Speed - miles per hour to meters per second:

Pressure - inches Hg to hPA:

Depth - inches to mm:

According to Wikipedia, the figure of 486 km/h (302 mph; 135 m/s) during the 1999 Bridge Creek–Moore tornado in Oklahoma
on 3 May 1999 is often quoted as the highest-recorded surface wind speed.

So we can mark rows with wind gust > 135 m/s as erroneous

For wind speed and direction, there are 0.0 values which do make sense (i.e. no wind), but they seem to correlated with
NA values in other columns on the same row, so maybe 0.0 is actually supposed to be NA. I see in WSU Puyallup for
February 7, 2017, values such as N@0.0, so perhaps true zero values always have a direction

WSU Mt Vernon on Nov 4, 1993, the entire day appears to have null data. Relative humidity, total prec in
, and Solar Rad W/m^2 have 0 values throughout the day, but they should be null. Maybe for these variables, they should
be set to null if all other variables are set to null

Leaf wetness sometimes suddenly drops from over 40 to 0 in 15 minutes. Sometimes 0 is null? Even after bulk data repair,
for some columns, there will need to be further data profiling and processing to ensure accuracy. 2 in soil temp F
sometimes drops to 32 and stays there for a long stretch, indicating that these might be null values in reality.
