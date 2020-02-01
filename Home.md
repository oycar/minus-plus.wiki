# Minus-Plus Usage and Requirements

_mpx_ - Minus-Plus Accounting
_Command line accounting and financial reporting for investors_

_Minus Plus_ is a command line accounting application which processes _human readable_ text only journal files into
financial records which can track investment income gains and losses and generate end of financial year
reports and tax statements. Currently the tax reporting is designed for
Australian entities, including individuals, companies, self managed super funds and discretionary trusts. It meets the
basic [Australian requirements](https://www.ato.gov.au/General/Other-languages/In-detail/Information-in-other-languages/Record-keeping-for-small-businesses/).
It would be possible to extend _Minus Plus_ with modules that would allow tax statements for other tax jurisdictions to be generated too.

Whereas many command line accounting packages are aimed at day-to-day record keeping
_Minus Plus_  is focused more on the needs of the investor, dealing as it does with capital gains, dividend and other income and expenses, depreciation, foreign income
and tax processing.

## Installation

To install _Minus Plus_ simply clone the git repository and ensure that the _mpx_ shell script is in your command path. The files contained in the repository are held within a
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
modify _mpx_ the general preprocessor [gpp](https://logological.org/gpp) is helpful since _mpx_ employs _gpp_ in many places. Both of these
prerequisites are widely and freely available as public domain sotware.

## Running

Once installed the simplest possible usage is
```
mpx journal-file
```
which simply checks that the accounts recorded in the _journal_file_ are correctly balanced, and computes any relevant depreciation,  capital gains, tax adjustments and revaluations.
In practice market prices and other information is usually provided via a data file, here *latest_data.mpxd*, and several journal files can be concatenated together.
In this simple invocation processed transactions are written to the standard output stream; (here output is limited to the first few lines.) 
```
mpx -Z Journals/*.jrn
2016 Jan 10,      CREDITOR,   SUNDRY.FEES,      800.00,           , # Register company, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/KSH%20Incorporation%20Letter%202016%20Jan.pdf
2016 Jan 17, # Company Certificates, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/KSH%20Incorporation%20Application%202016%20Jan.pdf, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/KSH%20Corporate%20Key%202016%20Jan.pdf, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/KSH%20Company%20Registration%20Certificate%202016%20Jan%2017.pdf
2016 Jan 21,      CREDITOR,   SUNDRY.FEES,     1428.90,           , # Register company, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/KSH%20Incorporation%20Fees%202016%20Jan.pdf
2016 Jan 28, # Public Officer Form, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/KSH%20Public%20Officer%202016%20Jan.pdf
2016 Feb 18,      KATY.KSH,          CASH,      100.00,    100.000, # Louise 100 Shares
2016 Feb 18,       ROB.KSH,          CASH,      100.00,    100.000, # Rob 100 Shares
2016 Feb 19, # KSH Tax File Number, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/KSH%20TFN%20Advice%202016%20Feb.pdf
2016 Jun 21,      CTH.LOAN,          CASH,  5000000.00,           , # Cole Thomas Holding Loan - no maturity set, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/CTH%20Wind%20Up%202017%20May.pdf, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/CTH%20Credit%202016%20Jun.pdf
2016 Jun 21,          CASH,        DEBTOR,        6.83,           , # Transfer Fees
2016 Jun 22,          CASH,           NAB,    42000.00,           , # Bank Transfer from CUA Everyday Business A/C to NAB Trade A/C
2016 Jun 22,          CASH,  TERM_K01.CUA,  1600000.00,           , 2016 Jul 22, # New Term Deposit
2016 Jun 22,          CASH,  TERM_K02.CUA,  1200000.00,           , 2016 Aug 22, # New Term Deposit
2016 Jun 22,          CASH,  TERM_K03.CUA,   800000.00,           , 2016 Sep 22, # New Term Deposit
2016 Jun 22,          CASH,  TERM_K04.CUA,   400000.00,           , 2016 Oct 22, # New Term Deposit
2016 Jun 22,          CASH,  TERM_K05.CUA,   400000.00,           , 2016 Dec 22, # New Term Deposit
2016 Jun 22,          CASH,  TERM_K06.CUA,   400000.00,           , 2017 Apr 22, # New Term Deposit
2016 Jun 30,        DEBTOR,          CASH,        1.76,           , # CUA Interest
2016 Jun 30,        DEBTOR,           NAB,        0.96,           , # NABTRADE
2016 Jun 30,        DEBTOR,   SUNDRY.FEES,        4.11,           , # Write off expense as dividend
2016 Jun 30, # Nab Trade Bank Statement, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/NAB%20Statement%202016%20Jun.pdf
2016 Jul 18, # Chess Sponsorship Accounts, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/Chess%20Sponsorship%202016%20Jul%20NAB%20On.pdf, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/Chess%20Sponsorship%202016%20Jul%20ANZ%20On.pdf
2016 Jul 19,          CASH,           ANZ,    61000.00,           , # Bank Transfer from Everyday Business to ANZ Share Investing
2016 Jul 21,          CASH,      SOFTWARE,      358.05,           , # BGL Simple Ledger
2016 Jul 21,           ANZ,       AUI.ASX,    25387.45,   3450.000, 29.95, # Australian United In, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/AUI%20Holding%20Statement%202016%20Jul.pdf, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/AUI%20Buy%202016%20Jul.pdf
2016 Jul 21, # CUA Statement, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/CUA%20Statement%202016%20Jul.pdf
2016 Jul 22,  TERM_K01.INT,          CASH,     1170.49,           , # Term Deposit Interest
2016 Jul 22,  TERM_K01.INT,          CASH,     1124.59,           , # Term Deposit Interest
2016 Jul 22, FRANKING.STAMPED,      FRANKING,     1124.59,           , Increase Franking Balance
2016 Jul 22,          CASH, TAX.WITHOLDING,     1124.59,           , # Term Deposit Interest - Tax withheld
2016 Jul 22,          CASH,  TERM_K01.CUA,        0.00,           , 2016 Aug 22, # Renew Term Deposit
2016 Jul 27,          CASH,           ANZ,    80000.00,           , # Bank Transfer from Everyday Business to ANZ Share Investing
2016 Jul 27,           ANZ,     WHFPB.ASX,    21036.93,    191.000, 23.11, # Whitefield Ltd Conf, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/WHFPB%20Holding%20Statement%202016%20Jul.pdf, file:///Users/zcha/CloudStation/Projects/Accounts/KSH%20Documents/WHFPB%20Buy%202016%20Jul.pdf
2016 Jul 29,           NAB,          CASH,    10000.00,           , # Bank Transfer from NAB Trade A/C to CUA Everyday Business A/C
2016 Jul 29,       ANZ.INT,           ANZ,        9.11,           , # ANZ
2016 Jul 29,       NAB.INT,           NAB,        3.48,           , # NABTRADE
2016 Jul 29,           NAB,          CASH,    10000.00,           , # Bank Transfer from NAB Trade A/C to CUA Everyday Business A/C
2016 Jul 29, FRANKING.STAMPED,      FRANKING,        4.00,           , Increase Franking Balance
2016 Jul 29,           ANZ, TAX.WITHOLDING,        4.00,           , # ATO
2016 Aug 02,           NAB,          CASH,    10000.00,           , # Bank Transfer from NAB Trade A/C to CUA Everyday Business A/C
2016 Aug 05,        PAYPAL,          CASH,        0.15,           , # Paypal
```
The above invocation suppresses end of financial year reporting with use of the _-Z_ toggle; by default these reports are printed to the standard error stream. Various types of report can be generated, for example a market gains report for 2017 might be obtained with
```
mpx -My2017 Import/latest_data.mpxd Journals/*.jrn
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
More options are available however,
* **-a: account**      Only output transactions involving the named account or class; show running balance.
* **-d: date-format**  Which date format is used in output, several formats are understood automatically in journal files.
* **-i**               Give basic information and list options
* **-l: log-function** Basic logging for debugging; requires gpp to work and rather haphazard in which arguments it accepts.
* **-q**               Turn enforcement of dividend qualification off, (it is on by default)
* **-v: variable**     Record named variables to a _Minus Plus_ state file; particularly useful is **-v Price,Dividend_Date**. If no state file is opened using the **-w** option will print to standard output.
* **-w: state-file**   Write state-information to the named state-file. If no variables specified dump the whole state.
* **-x**               Report extra detail in some financial statements
* **-y: year**         Report financial statements for the specified financial year.
* **-A**               All financial statements
* **-B**               Balance sheet - statement of financial position
* **-C**  Capital gains and losses
* **-D**  Depreciation
* **-I**  Imputation (Franking) report
* **-M**  Market gains and losses
* **-O**  Operating stement, profit and loss
* **-Q**  Qualification of dividends
* **-T**  Taxation, statement of taxable income
* **-Z**  Zero - don't print any reports

If not specified the default report toggles are **-BCOT**.

Reports are written to the the standard error stream, so here are some example commands
```
# Write default reports to all_reports.txt, default output listing to all.txt in
# the named folders; use the specified data file for prices and ex-dividend dates
mpx Data/latest_data.mpxd Journals/*.jrn > Listings/all.txt 2> Reports/all_reports.txt

# Don't enforce dividend qualification rules; just produce a summary of the bank account SETTLEMENT to standard output
mpx -q -aSETTLEMENT -Z Journals/*.jrn

# Save a state file of all journals matched by the shell (the file type could be anything really)
mpx -w State-Files/state_2019.mpxd -Z Import/latest_data.mpxd Journals/journal_201?.jrn > /dev/null

# Use the state file to get specific financial reports for a given year (2016)
mpx -xDCMBy2016 State_Files/state_2019.mpxd

# Concatenate a journal file to an existing state-file and produce a tax statement
mpx -xTy2020 State_Files/state_2019.mpxd Journals/journal_2020.jrn

# Read price data and produce an updated state-file that includes the latest journal too
mpx -wState_Files/latest_state_file.mpxd Import/csv_price_data.csv State_Files/state_2019.mpxd Journal/journal_2020.jrn

# Or read price data and update the data file - need to include the journal file to ensure prices
# of assets newly acquired in the journal file are recorded correctly
mpx -wData/new_data_file.mpxd -vPrice,Dividend_Date Import/csv_price_data.csv State_Files/state_2019.mpxd Journal/journal_2020.jrn
```

The above is only a brief introduction, more details will be given below in following sections. But to begin an explanation is given of the format of [the journal file](https://github.com/oycar/minus-plus/wiki/The-Journal-File).


[Next](https://github.com/oycar/minus-plus/wiki/The-Journal-File)
