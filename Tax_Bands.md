# Tax Bands #

An detailed example of a *Tax_Bands* definition for individual Australian tax payers from
the year 2011 onwards is given below in state file syntax. 

```
## Tax offsets are treated as tax bands too
## Income Tax is a Banded Tax
<< Tax_Bands
Tax Income_Tax 2011-Jul-01 0   0
^ ^ ^    6000 0.15
^ ^ ^  37000 0.30
^ ^ ^   80000 0.37
^ ^ ^  180000 0.45
^ ^ 2012-Jul-01 0 0
^ ^ ^   18200 0.19
^ ^ ^   37000 0.325
^ ^ ^   80000 0.37
^ ^ ^  180000 0.45
^ ^ 2013-Jul-01 0  0
^ ^ ^   18200 0.19
^ ^ ^   37000 0.325
^ ^ ^   80000 0.37
^ ^ ^  180000 0.47
^ ^ 2016-Jul-01 0   0
^ ^ ^   18200 0.19
^ ^ ^   37000 0.325
^ ^ ^   80000 0.37
^ ^ ^  180000 0.45
^ ^ 2017-Jul-01 0   0
^ ^ ^   18200 0.19
^ ^ ^   37000 0.325
^ ^ ^   87000 0.37
^ ^ ^  180000 0.45
^ ^ 2018-Jul-01 0   0
^ ^ ^   18200 0.19
^ ^ ^   37000 0.325
^ ^ ^   90000 0.37
^ ^ ^  180000 0.45
>>

## Medicare Levy is really just a modified tax band
##
<< Tax_Bands
Levy Medicare_Levy 2011-Jul-01 0         0
^ ^ ^ 19404  0.10
^ ^ ^ 22828  0.015
^ ^ 2012-Jul-01 0         0
^ ^ ^ 20542  0.10
^ ^ ^ 24167  0.015
^ ^ 2014-Jul-01 0         0
^ ^ ^ 20896  0.10
^ ^ ^ 26120  0.02
^ ^ 2015-Jul-01 0         0
^ ^ ^ 21335  0.10
^ ^ ^ 26668  0.015
^ ^ 2016-Jul-01 0         0
^ ^ ^ 21655  0.10
^ ^ ^ 27068  0.015
^ ^ 2017-Jul-01 0         0
^ ^ ^ 21980  0.10
^ ^ ^ 27475  0.02
^ ^ 2018-Jul-01 0         0
^ ^ ^ 22398  0.10
^ ^ ^ 27997  0.015 >>


## No Carry Offsets cannot be carried forward to another tax year
<< Tax_Bands
No_Carry Low_Income_Offset 2011-Jul-01      0    0
^ ^ ^  6000    0.15
^ ^ ^ 16000    0
^ ^ ^ 30000   -0.04
^ ^ ^ 67500    0
^ ^ 2012-Jul-01      0    0
^ ^ ^ 18200 0.19
^ ^ ^ 20542.1054 -0.015
^ ^ ^ 37000 0
^ ^ ^ 66666.6667 0
>>

## New Middle income offset (planned to run from 2018-2022)

<< Tax_Bands
No_Carry Middle_Income_Offset 2018-Jul-01      0    0
^ ^ ^ 18200       0.19
^ ^ ^ 19542.1053  0
^ ^ ^ 37000       0.075
^ ^ ^ 48000       0
^ ^ ^ 90000      -0.03
^ ^ ^ 126000      0.0
>>
```
