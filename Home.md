# Minus-Plus Usage and Requirements

_mpx - Minus-Plus taX_
_Command line accounting and financial reporting for investors_

_mpx_ is a command line accounting application which processes human readable text only journal files into
financial records which can track investment income gains and losses and generate end of financial year
reports and tax statements. Currently the tax reporting is designed for
Australian entities, including individuals, companies, self managed super funds and discretionary trusts. It meets the
basic [Australian requirements](https://www.ato.gov.au/General/Other-languages/In-detail/Information-in-other-languages/Record-keeping-for-small-businesses/).

Whereas many command line accounting packages are aimed at day-to-day record keeping
_mpx_  is focused more on the needs of the investor, since it can track the values of asset portfolios and prepare statements suitable for tax reporting.

## Installation

To install _mpx_ simply clone the git repository and ensure that the _mpx_ shell script is in your command path. The files contained in the repository are held within a
single folder and consist of:

* _mpx_ - a bash shell script which processes command line arguments, invokes the preprocessor and runs the resulting awk script
* _mpx.h_  - a header file which contains macros and definitions used by the preprocessor
* _currency.h_ - a header file which controls settings for different tax jurisdictions
* _p.mpx.awk_: Main code, this and other files prefixed with are input to the gpp preprocessor 
* _p.shared.awk_: Shared utilities
* _p.eofy.awk_: Process end of financial year matters 
* _p.aud_modules.awk_: Handle Australian specific tax and financial issues 
* _p.smsf_modules.awk_: Handle issues specifically related to Australian Self Managed Superannuation Funds
* _p.usd_modules.awk_: A stub, would contain functions suitable for US reporting if extended
* _mpx.awk_ - a fully preprocessed awk script, capable of running without the preprocessor or any of the other files in folder

A minimalist install needs the [gawk](https://www.gnu.org/software/gawk/) programming language (at least version 4.2). If you wish to extend or
modify _mpx_ the general preprocessor [gpp](https://logological.org/gpp) is helpful since _mpx_ employs _gpp_ in many places.


## Running

Once installed the simplest possible usage is
```
mpx journal-file
```
which simply checks that the accounts recorded in the _journal_file_ are correctly balanced, and computes any relevant depreciation,  capital gains, tax adjustments and revaluations. In practice market prices and other information can be provided in a text only data file, here *latest_data.mpxd*, and several journal files can be concatenated together. In this simple invocation processed transactions are simply echoed to the standard output stream; (here output is limited to the first twenty lines.) 
```
mpx -Zf2020 Import/latest_data.mpxd Journals/cw* | head -20
2008 Jan 21,       ROB.CON,          CASH,          0,       10.00, # Contribution
2008 Feb 08,          CASH,     BANK.FEES,          0,       10.00, # Bank Fees
2008 Feb 20,       ROB.CON,           ANZ,          0,       55.50, # Contribution
2008 Feb 20,      KATY.NON,           ANZ,          0,    80320.44, # Contribution
2008 Feb 20,           ANZ,       BHP.ASX,   2076.000,    80370.44, 50.00, # BHP Shares Initial Investment, file:///Users/zcha/CloudStation/Projects/Accounts/CWSF%20Documents/BHP%20Holding%20Statement%202008%20Feb.pdf, file:///Users/zcha/CloudStation/Projects/Accounts/CWSF%20Documents/BHP%20Buy%202008%20Feb.pdf
2008 Feb 29,       ROB.CON,          CASH,          0,      500.00, # Contribution
2008 Mar 03,          CASH,         ADMIN,          0,      374.00, # Simple Fund Subscription
2008 Mar 04,          CASH,        ESAVER,          0,      125.00, # Transfer to Savings
2008 Mar 04,  ROB.TAX-FREE,        ESAVER,          I,     1583.44, # Rob's Rollin
2008 Mar 04,   ROB.TAXABLE,        ESAVER,          I,   146525.18, # Rob's Rollin
2008 Mar 05,           ANZ,          CASH,          0,        5.49, # Transfer to Bank
2008 Mar 06,          CASH,        ESAVER,          0,        6.48, # Transfer to Savings
2008 Mar 12,        ESAVER,    TERM00.CUA,          0,    70000.00, 2008 Jun 12, # Term deposit 3 months
2008 Mar 12,        ESAVER,           ANZ,          0,    50000.00, # Transfer to ANZ Account
2008 Mar 13,           ANZ,     PXUPA.ASX,    150.000,    10982.95, 32.95, # Initial Investment PXUPA, file:///Users/zcha/CloudStation/Projects/Accounts/CWSF%20Documents/PXUPA%20Holding%20Statement%202008%20Mar.pdf, file:///Users/zcha/CloudStation/Projects/Accounts/CWSF%20Documents/PXUPA%20Buy%202008%20Mar.pdf
2008 Mar 13,           ANZ,     BENPA.ASX,    150.000,    13270.45, 32.95, # Initial Investment BENPA, file:///Users/zcha/CloudStation/Projects/Accounts/CWSF%20Documents/BENPA%20Holding%20Statement%202008%20Mar.pdf, file:///Users/zcha/CloudStation/Projects/Accounts/CWSF%20Documents/BENPA%20Buy%202008%20Mar.pdf
2008 Mar 13,           ANZ,     SGBPD.ASX,    110.000,    10537.95, 32.95, # Initial Investment - SGBPD, file:///Users/zcha/CloudStation/Projects/Accounts/CWSF%20Documents/SGBPD%20Holding%20Statement%202008%20Mar.pdf, file:///Users/zcha/CloudStation/Projects/Accounts/CWSF%20Documents/SGBPD%20Buy%202008%20Mar.pdf
2008 Mar 13,           ANZ,     IAGPB.ASX,    150.000,    14732.95, 32.95, # Initial Investment IAGPB, file:///Users/zcha/CloudStation/Projects/Accounts/CWSF%20Documents/IAGPB%20Holding%20Statement%202008%20Mar.pdf, file:///Users/zcha/CloudStation/Projects/Accounts/CWSF%20Documents/IAGPB%20Buy%202008%20Mar.pdf
2008 Mar 13,           ANZ,        ESAVER,          0,      475.00, # Transfer to ESAVER
2008 Mar 18,       ANZ.INT,           ANZ,          0,       50.29, # Interest (ANZ)
```
The above invocation suppresses end of financial year reporting with use of the _-Z_ toggle; by default these reports are printed to the standard error stream. Various types of report can be generated, for example a market gains report for 2017 might be obtained with 
```
mpx -Mf2017 Import/latest_data.mpxd Journals/cw*
CW Superannuation Fund
Market Gains Report for Period Ending 2017 Jun 30

          Asset      Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable
      ______________________________________________________________________________________________________________________________________________________________________
         WHF.ASX   19146.000      68,415.10  2009 Jul 09   2017 Jul 01        4.54      86,922.84      68,479.29      68,479.29      18,443.55    Short Gains       1,874.18 
                                                                                                                                                  Long Gains       16,569.37 
         SHV.ASX    4000.000      23,120.00  2016 Sep 27   2017 Jul 01        4.90      19,600.00      23,147.91      23,147.91      (3,547.91)   Short Losses     (3,547.91)
         MLT.ASX   13585.000      45,097.77  2011 Jun 03   2017 Jul 01        4.51      61,268.35      45,188.01      45,188.01      16,080.34    Long Gains       16,080.34 
         DUI.ASX   17066.000      47,666.57  2009 Feb 11   2017 Jul 01        3.72      63,485.52      47,721.44      47,721.44      15,764.08    Short Gains         184.68 
                                                                                                                                                  Long Gains       15,579.40 
         ARG.ASX    7505.000      44,254.61  2012 Mar 07   2017 Jul 01        7.67      57,563.35      44,309.72      44,309.72      13,253.63    Short Gains          88.50 
                                                                                                                                                  Long Losses         (89.25)
                                                                                                                                                  Long Gains       13,254.38 
         AMH.ASX   77256.000      66,381.27  2011 May 31   2017 Jul 01        0.92      70,689.24      66,440.61      66,440.61       4,248.63    Short Losses        (96.21)
                                                                                                                                                  Long Losses        (129.86)
                                                                                                                                                  Long Gains        4,474.71 
         ALI.ASX   13750.000      27,500.00  2015 Jun 29   2017 Jul 01        1.85      25,437.50      27,500.00      27,500.00      (2,062.50)   Long Losses      (2,062.50)
         AFI.ASX   13797.000      73,794.33  2012 Feb 08   2017 Jul 01        5.81      80,160.57      73,880.11      73,880.11       6,280.46    Short Losses       (961.78)
                                                                                                                                                  Short Gains          31.01 
                                                                                                                                                  Long Losses         (28.14)
                                                                                                                                                  Long Gains        7,239.37 
       AMEYS.990       1.000     484,906.85  2008 May 05   2017 Jul 01  546,492.24     546,492.24     511,650.95     511,650.95      34,841.29    Long Gains       34,841.29 
         UBS_INT  101779.539      98,168.27  2009 Jul 22   2017 Jul 01        0.98      99,825.38      98,168.27      98,168.27       1,657.11    Short Losses     (1,238.31)
                                                                                                                                                  Long Losses         (20.20)
                                                                                                                                                  Long Gains        2,915.63 
      UBS_INCOME  114980.512     107,162.44  2010 Feb 15   2017 Jul 01        0.95     109,047.52      97,695.73      97,695.73      11,351.78    Short Losses         (1.98)
                                                                                                                                                  Short Gains         314.34 
                                                                                                                                                  Long Losses          (3.72)
                                                                                                                                                  Long Gains       11,043.14 
       UBS_FIXED  118830.426     105,003.43  2010 Feb 15   2017 Jul 01        0.88     105,093.59     103,990.99     103,990.99       1,102.61    Short Losses     (1,223.97)
                                                                                                                                                  Short Gains           0.21 
                                                                                                                                                  Long Losses        (201.72)
                                                                                                                                                  Long Gains        2,528.08 
        UBS_CASH   66219.999      69,373.10  2009 Nov 26   2017 Jul 01        1.04      69,160.31      69,373.10      69,373.10        (212.80)   Short Losses         (0.00)
                                                                                                                                                  Short Gains           0.15 
                                                                                                                                                  Long Losses        (213.90)
                                                                                                                                                  Long Gains            0.95 
         UBS_AUS   92450.257     101,805.27  2008 Dec 17   2017 Jul 01        1.09     100,927.97     101,805.27     101,805.27        (877.30)   Short Losses       (759.63)
                                                                                                                                                  Short Gains           4.78 
                                                                                                                                                  Long Losses        (504.59)
                                                                                                                                                  Long Gains          382.14 
      ______________________________________________________________________________________________________________________________________________________________________
          Totals               1,362,649.01                                          1,495,674.37   1,379,351.40   1,379,351.40     116,322.97    Short Losses     (7,829.79)
                                                                                                                                                  Short Gains       2,497.85 
                                                                                                                                                  Long Losses      (3,253.88)
                                                                                                                                                  Long Gains      124,908.79 
        ____________________________________________
	               Market Gains =>    127,406.63 
	              Market Losses =>     11,083.66 
        ____________________________________________

After Application of Deferred Losses
	             Deferred Gains =>    116,322.97 
        ____________________________________________

```
Many more options are available however, which will be discussed in more detail later. A brief listing can be obtained with
```
mpx -i
mpx - Minus-Plus command line accounting and financial reporting
Copyright (C) 2019  Robert Whitehurst

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http:#www.gnu.org/licenses/>.

Usage: mpx [-a: show-account-transactions] [-c: journal-currency] [-e export-format] [-f: financial-year] [-i mpx-information-and-copyright-notice] [-l: log-function] [-p: write-price-file] [-s: stop-time] [-v write-variable-1,write_variable-2,...] [-w: write-state-file] [-x show-extra-detail] [-z preprocess_only] [-ABCDIMOQTZ extra-report-toggles] <data-import-file> <state-file> <journal-file>
```

The above is only a brief introduction, more details will be given below in following sections. But to begin an explanation is given of the format of [the journal file](https://github.com/oycar/minus-plus/wiki/The-Journal-File).


[Next](https://github.com/oycar/minus-plus/wiki/The-Journal-File)
