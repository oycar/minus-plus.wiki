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
More details are given in the [wiki]((https://github.com/oycar/minus-plus/wiki/The-Journal-File)


More options are available however,
* **-a: account**      Only output transactions involving the named account or class; show running balance.
* **-c: currency**     The journal currency, AUD by default
* **-d: date-format**  Which date format is used in output, several formats are understood automatically in journal files.
* **-i**               Give basic information and list options
* **-l: log-function** Basic logging for debugging; requires gpp to work and rather haphazard in which arguments it accepts.
* **-n**               Turn enforcement of strict account names off, (it is on by default)
* **-q**               Turn enforcement of dividend qualification off, (it is on by default)
* **-v: variable**     Record named variables to a _Minus Plus_ state file; particularly useful is **-v Price,Dividend_Date**. If no state file is opened using the **-w** option will print to standard output.
* **-w: state-file**   Write state-information to the named state-file. If no variables specified dump the whole state.
* **-x**               Report extra detail in some financial statements
* **-y: year**         Report financial statements for the specified financial year.
* **-z**               Preprocess only
* **-A**               All financial statements
* **-B**               Balance sheet - statement of financial position
* **-C**               Capital gains and losses
* **-D**               Depreciation
* **-I**               Imputation (Franking) report
* **-M**               Market gains and losses
* **-O**               Operating statement, profit and loss
* **-Q**               Qualification of dividends
* **-T**               Taxation, statement of taxable income
* **-Z**               Zero - don't print any reports


If not specified the default report toggles are **-BCOT**, i.e. the balance sheet,
statement of  capital and forex gains, the operating statement and the tax statement.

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
