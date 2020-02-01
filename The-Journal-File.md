# Transaction Records #

The main input file is the _journal_ consisting of lines of text where each line describes a transaction; for example a simple transaction is

```
2018-Jun-01           CBA     BANK.FEES          10.00 # CBA Fees
```

Thus each transaction consists of a single line of text fields separated by white space characters.  The first field records the date in one of the several supported [formats](https://github.com/oycar/minus-plus/wiki/Date-Format).
The most unambiguous formats use a month name or abbreviation _2018-Jun-01_; ISO 8601 (_2018-06-01_) and other styles work too though.
Normally the next two fields record a credit account (from which money is paid out) and a debit account; which receives the payment. The next field is the amount transacted
(which in the above example is _$10.00_), with a final optional comment indicated by a _#_ symbol. So the above transaction records that _$10_ was
paid in bank fees from an account with the short name **CBA**  on June 1st, 2018. The comment indicated by the _#_ character will be interpreted as a single field despite containing white space characters.
Each transaction must be recorded in chronological order, although multiple transactions can occur on the same date. _Minus Plus_ does not routinely care
about the exact time of day each transaction occurs, so treats them all as occurring at noon.

In keeping accounts names are important. Now _Minus Plus_ creates accounts on the fly when they are first encountered; any unique name will do.
So for example
```
2017-May-05 POCKET.MONEY MY.PIGGY.BANK 1.50 # Pay $1.50 from my pocket money to my piggy bank
```
is ok. (But to use it you have to turn off strict name checking with  *mpx -n*.)

But _Minus Plus_ cannot prepare accounts without knowing whether an account is asset or a liability, income or expense, taxable
or not and so on. To accomplish this a hierarchical naming system is used. When an account is encountered for the first time the
full hierarchical name is given, allowing _Minus Plus_ to determine whether an account is:

* **ASSET** - An asset account
* **EQUITY** - An equity account
* **EXPENSE** - An expense account
* **INCOME** - An income account
* **LIABILITY** - A liability account

Returning to the above example  we could write
```
 2017-May-05 INCOME:POCKET.MONEY ASSET:MY.PIGGY.BANK 1.50 # Pay $1.50 from pocket money to my piggy bank
```
So now _Minus Plus_ knows that **POCKET.MONEY** is income; and **MY.PIGGY.BANK** is an asset.
Furthermore since money flows from left to right we would have the **POCKET.MONEY** balance is -$1.50
and the **MY.PIGGY.BANK** balance is $1.50. Since all accounts are paired in each transaction provided
only the above classes are used the following form of the accounting equation will always be true;
```
ASSET + LIABILITY + INCOME + EXPENSE + EQUITY = 0
```

_Minus Plus_ will not enforce the ordering of accounts within a transaction but usually
assets and expenses are positive, and income, liability and equity are negative in _Minus Plus_, so
the most common transactions will be of the general form
```
DATE INCOME    ASSET     X  # Receive Income X in ASSET (Increase balance of ASSET)
DATE ASSET     EXPENSE   X  # Pay Expense X from ASSET  (Decrease balance of ASSET)
DATE LIABILITY ASSET     X  # Incur extra Liability by increasing balance of ASSET
DATE LIABILITY EXPENSE   X  # Incur extra Liability by paying an Expense X
DATE INCOME    LIABILITY X  # Reduce Liability by receiving Income X
```

We saw above that a full name is separated into two portions by a colon _:_, the first
part is the _class-name_; the second part is  the _leaf-name_. Either (or both) can be broken
down into  meaningful components using dots (periods or full-stops) to divide them. Once a name
is defined it can be referred to subsequently using the _leaf-name_ alone; but this means that the
_leaf-name_ must be unique. So a subsequent transaction from the **MY.PIGGY.BANK** might be written
```
 2017-May-12 POCKET.MONEY MY.PIGGY.BANK 1.50 # Pay $1.50 more pocket money to my piggy bank
```
This is in fact the same as the very first example - but now _Minus Plus_ knows some facts
about the accounts and can keep tabs accurately.

# Types of Accounts #


To keep detailed accounts accounts need class names more descriptive than simply **ASSET**, **EXPENSE** and so on.
Some useful ones to consider immediately are

* **ASSET.CURRENT** - A current asset, typically one that is liquid or will be liquid within one year.
* **ASSET.TERM**    - An asset with a fixed term, (e.g. a term deposit). If the term is less than one
year this will be treated as current
* **ASSET.CAPITAL** - A capital asset, which by definition is subject to capital gains tax, e.g. shares, units in trusts and so on.
* **ASSET.FIXED** - A fixed asset, which can be depreciated
* **ASSET.CURRENCY** - a current asset in a specified currency - used for foreign exchange transactions

* **LIABILITY.CURRENT** - A current liability (eg an on call loan)
* **LIABILITY.TERM** - A fixed term liability (which could be current if due within one year)

* **INCOME.EXEMPT** - income exempt of tax
* **INCOME.DIVIDEND** - A dividend payment; subject to dividend qualification rules
* **INCOME.DISTRIBUTION** - identifying income as a trust distribution
* **INCOME.FOREIGN** - foreign sourced income

* **EXPENSE.NON-DEDUCTIBLE** - a non deductible expense
* **EXPENSE.DIVIDEND** - A dividend paid by a company


The above names have significance in how accounts are drawn up and tax computed; other components can be used
in order to make accounts easier to read or collect similar terms together, but they would not impact the
calculation of taxes or other financial statements apart from formatting.

For example a class of current account might be those used to identify bank accounts; the following
would all be valid for the purpose, differing only in presentation of final accounts.
```
# CLASS.NAME:LEAF.NAME
#_________________
ASSET.CURRENT:CASH
ASSET.CURRENT.BANK:CBA
ASSET.CURRENT.BANK.CUA:SAVINGS.CUA
```


# Comment Records #

As to the journal file itself other information can be provided apart from transactions.
If a line starts with one or more _#_ characters the whole line is a comment;

```
2010-Aug-31       ESA.INT        ESAVER      62.41 # eSaver Interest
##
## September
##
2010-Sep-01       CASH     FARM.EXPENSE     64.90 # Agency fees
```

And similarly one or more _#_ characters later on the line indicate that the rest of the line is a comment.

# State Files #


Transactions and comments are the bulk of a journal file but other data are needed to complete a set of
accounts, examples of such data would be security prices, ex-dividend dates, exchange rates, tax rates
and so on. A useful way to communicate these data to _Minus Plus_ is to employ the same format
that can be used to record a set of processed accounts to a data file. Such data files are called
_state files_ since they record the state of the accounts at each time.  

Consider as a toy example the following minimalistic journal file
```
## This is a toy example
<< Journal_Title "Toy Example" >>

## Fund Type
<< Journal_Type IND >>


## Before actual transactions start we need to use START_JOURNAL
## It needs to include a start date within the first financial year of the journal
2016-Jul-01 START_JOURNAL
2017-May-05 INCOME:POCKET.MONEY ASSET:MY.PIGGY.BANK 1.50 # Pay $1.50 from pocket money to my piggy bank
2017-May-12 POCKET.MONEY MY.PIGGY.BANK 1.50 # Pay $1.50 more pocket money to my piggy bank
```

Some options for using mpx with  this are
```
# Process the toy example producing a transaction listing, an operating statement and a balance of accounts
$ mpx -OB Journals/toy-example.jrn
...
# Produce a state-file with the -w option
$ mpx -w State-Files/toy-state.mpxd Journals/toy-example.jrn

# Use the state-file to produce an operating statement and a balance of accounts
$ mpx -OB State-Files/toy-state.mpxd
```

So state files save a recording of the accounts and can be used to obtain financial
reports without reprocessing the whole set of journals, they can  also be used to
store extra data such as security prices, exchange rates and so on. Finally
subsequent journals covering a later period can be appended to the state file
allowing long and complex journals to be processed incrementally;
```
# Append a new journal file to an existing state file
$ mpx -OB State-Files/toy-state.mpxd Journals/new-toy-example.jrn
...
```

# State Record Syntax #

The state file is just a text file and can be examined (and edited) in any text editor.
It consists of a list of *state records* each one of which is made up of one or more lines of text enclosed by matching pairs
of doubled angle brackets, such as
```
<< Journal_Title "KSH Pty Ltd" >>
```
This is a simple example, it defines the scalar variable *Journal_Title* to be *KSH Pty Ltd*.
The double quotes allow enclosed white spaces to be part of the title. State records can
record either scalar or array (vector) variables. The following _Minus Plus_
formatted block demonstrates their format and usage.

```
## State-Records
## A scalar a, a = 0.3
<< a 0.3 >>

## A vector
## A[1] = 0.3
## A[2] = 0.4
## A[3]["key"] = "chess"
<< A
 1 0.3
 2 0.4
 3 key chess >>

## Alternative format for vector
## B["key"] = "value"
<< B key value >>

## A vector
## A[0][1] = 1.0
## A[0][2] = 0.9
## A[3][4] = 0.2
## The ^ symbol is a short hand indicating the previous line's key is repeated
<< A
0 1 1.0
^ 2 0.9
3 4 0.2 >>
```

If a key or value can be interpreted as a date it will be, otherwise its
literal value will be used. This implies that date formats must
be distinguishable from pure numbers, so formats like
*YYYYMMDD* are not suitable.

```
## Interpret the first key as a date if possible
<< A
2019-Mar-17 1 3.2
   ^        2 4.8
   ^        3 0.8 >>
```

A value can be adjusted by adding or subtracting the given value field;
so *+=* adds the specified value to the stored value, *-=* subtracts the
specified value.

```
## Adjusting a value
## A[4][2] += 0.3
## Before A[4][2] = 0.1
## After  A[4][2] = 0.4
<< A +=
4 2 0.3 >>

## Adjust an entire column of an array
## B[1][...] -= 0.2
<< B -=
1  12  0.2
^  14  0.2
^  77  0.2 >>
```

Finally an array can be cleared to empty by simply specifying the name alone,
and similarly a scalar set to be *NIL* by specifying its name alone.
```
## Clear array A
<< A >>

## Set scalar a to be NIL
<< a >>
```

A useful role for
_state records_ is to define quantities such as asset prices, exchange rates, ex-dividend dates or other relevant properties
such as tax rates, levies, tax offsets and so on. In fact some variables are useful enough to be routinely defined at the beginning of the journal file,
or, alternatively in a [header file](https://github.com/oycar/minus-plus/wiki/_example_header.jrn) that prepends the journal file.

Some variables which can be defined in  the header of a journal file are given below

```
## KSH Journal
##
## Documents are stored in the following folder - link with [file-name]
<< Document_Protocol file:// >>
<< Document_Root "/Users/me/CloudStation/Projects/Accounts/KSH Documents/" >>
<< Journal_Title "KSH Pty Ltd" >>
<< Journal_Currency AUD >>
<< Journal_Type PTY >>
##
```
Make sure the enclosing '<<' and '>>' angle brackets are separated from other
text fields by white space characters.

An important variable is the _Journal Type_, because this greatly effects the tax treatment of the accounts.
Possible values are

* **PTY**   Private Company
* **SMSF**  Self Managed Superannuation Fund
* **TRUST** Trust
* **IND**   Individual

Documents are useful to record transactions, and a _Minus Plus_ provides shorthands for standardized document
file names; if these are placed in the folder specified by **Document_Root** a hyperlink using the
protocol specified by **Document_Protocol** will be appended to the comments on the output
listing. Note that if a variable value contains white space then enclose it in double quotes _"Variable Name with White Space"_.


More complex entries specifying time varying quantities (such as tax bands, rates and levies) can  be provided.
This is done using the *Tax_Bands* array variable;
the income tax rate, the available tax offsets and  the medicare levy for individual Australian taxpayers
from 2011 until 2019. The *Tax Bands* array has basic structure

* **Tax_Bands[Tax_Type][Type_Name][Date][Lower Threshold] = Fractional Rate**

Taxes levies and offsets processed by _Minus Plus_

* **Tax_Bands[Tax]** Usually only *Income Tax*
* **Tax_Bands[Levy]** Supplementary levies, eg in Australia *Medicare Levy*
* **Tax_Bands[Refundable]** Refundable tax offsets
* **Tax_Bands[Carry]** Tax offsets which can be carried forward
* **Tax_Bands[No_Carry]** Tax offsets which cannot be carried forward

An example of a *Tax_Bands* definition for individual Australian tax payers from
the year 2011 onwards.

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

# Control Records #

Control records are just a modified transaction which are used to
check the balance of an account, or the number of units held, or to
set the price of a security, or to perform share splits, share merges or
change share codes.

So their syntax is as follows
```
## Check an account balance
2008-03-21 CHECK BALANCE ESAVER 29378.10 # Check that the balance of the eSaver account is $29378.10

## Set a security price
2008-06-30 SET PRICE BENPA.ASX 88.00 # Set the price of an asset

## Set a value to cost
2008-06-30 SET VALUE AMEYS.990  0    # Set the value of a capital asset to cost 484906.8500 - if you need to set it to zero set the price instead

## Check units held
2008-09-01 CHECK UNITS ABC.ASX 1000  # Check that 1000 units of asset ABC.ASX are held at the specified date 2013-10-22  SPLIT MLT.AX ASSET.CAPITAL.SHARES:MLT.ASX 5

## Share Split
2013-10-22  SPLIT MLT.AX ASSET.CAPITAL.SHARES:MLT.ASX 5  # Split the shares MLT.AX to a new security MLT.ASX by a factor of 5

## The above SPLIT could be accomplished by using a share MERGE - the two actions are inverses of each other
2013-10-22  MERGE MLT.AX ASSET.CAPITAL.SHARES:MLT.ASX 0.2  # Split the shares MLT.AX to a new security MLT.ASX by a factor of 1/0.2

## Change a security code/name
2019-11-28 CHANGE BST.ASX ASSET.CAPITAL.SHARES:ECP.ASX # Change the name of security BST.ASX to the new security ECP.ASX
```

# Import Records #

Whilst all data could be defined using state records some would be
very inconvenient to provide as a control or state record, in particular security price data, historical ex-dividend dates  and exchange rates.
For example a single pair of security prices using control actions would look like

```
## Missing Prices
2019-Jan-03 SET PRICE AB_RRF 1.9344
2019-Jan-03 SET PRICE AB_ILF 1.0242
```

So yet one more option exists for importing data, which is based on tabulated data typical of that
available from online brokers and other sources of information.
For example suppose security prices for a particular asset, e.g. __ASSET.CAPITAL.TRUSTS:AYF.ASX__
have been obtained from an online broker in a text only format. Each row of data
contains the date as the first field, (column), and the closing price as the fifth column
since the data are in *OHLCV* (open-high-low-closing-volume) format. Then the
security prices on each day for *AYF.ASX* can be imported after setting the following variables

```
## This asset is AYF
<< Asset_Prefix  ASSET.CAPITAL.TRUSTS >>
<< Asset_Symbol  AYF.ASX >>

## Import Prices
<< Import_Array_Name   Price  >>

## The fields
## These are the those needed for the Price import from the CBA (2019 format)
<<   Key_Field  1  >>
<<  Value_Field  5  >>
```

The data themselves are surrounded by _%%_ delimiters
and can then be passed directly to _Minus Plus_ for import.

```
## Provided price data is surrounded by %% symbols
## Any date format readable by Minus Plus is ok
## The above declarations mean that in
## each row of data the first column is a date and the array key, and
## the fifth column is not a date and is the array value, with
## the array having name Price so that reading the first row
## would set Price[2019 Oct 28] => 6.20, with other fields being ignored
%%
28/10/2019 6.18 6.2 6.18 6.2 0.02 0.32 11409
25/10/2019 6.18 6.18 6.18 6.18 0.08 1.31 3419
%%
```

Data imported will be merged with any already available data values
and can be recorded either in a *state file* which records the
whole state of the accounts; eg
```
$ mpx -w new_state_file.mpxd Import/import_price_data.txt  State/state_files.mpxd Journal/journal_files.jrn
```

or a special purpose *state file* recording only the imported data can be generated, so if
entries were imported into the price array *Price* and the ex-dividend date array *Dividend_Date* then
the option *-v Price, Dividend_Date* would restrict data recorded to a state-file to those variables only.
So if only price data were imported these could be combined with existing price data and recorded as

```
$ mpx -w latest_prices.mpxd -v Price Import/import_price_data.txt  State/state_files.mpxd Journal/journal_files.jrn
```

# Predefined Accounts #

Furthermore some accounts are predefined within _Minus Plus_
These are

* **EXPENSE.DEPRECIATION:DEPRECIATION** The depreciation account
* **INCOME.APPRECIATION:APPRECIATION.SOLD** Appreciation on disposal of a depreciating asset
* **EXPENSE.DEPRECIATION:DEPRECIATION.SOLD** Depreciation on disposal of a depreciating asset
* **INCOME.FOREX:FOREX.GAINS** Foreign Exchange gains
* **EXPENSE.FOREX:FOREX.LOSSES** Foreign Exchange losses
* **LIABILITY.TAX:TAX** Income tax owed.

* **LIABILITY.TAX:TAX.GST** An internal account for recording GST owed
* **LIABILITY.DEFERRED:DEFERRED.TAX** deferred tax
* **ASSET.CURRENT.TAX:TAX.WITHOLDING** Withholding tac paid.
* **ASSET.CURRENT.TAX:TAX.PAYG** Tax installments paid.

* **INCOME.GAINS.REALIZED:GAINS**       Realized capital gains
* **EXPENSE.LOSSES.REALIZED:LOSSES**    Realized capital losses
* **EXPENSE.UNREALIZED:MARKET.CHANGES** Unrealized market changes

* **INCOME.GAINS.LONG.SUM:INCOME.LONG** Distributed long capital gains - typically from a managed fund


# Linked Accounts #

From the above example if a dividend is to be received from a company the account describing
it must begin with class **INCOME.DIVIDEND**. Furthermore it needs to be linked to its underlying
asset so that dividend qualification for can be carried out correctly. So if we have
company account **ASSET.CAPITAL.SHARES:BHP.ASX** then a dividend paid out by the company should
be credited to account **INCOME.DIVIDEND:DIV.BHP.ASX** (although their could be extra name
components at the end of the class name.) Thus

```
## DATE                         CREDIT ACCOUNT               DEBIT ACCOUNT      AMOUNT      FRANKING CREDIT EX-DIVIDEND DATE  STATEMENT   COMMENTS
##___________________________________________________________________________________________________________________________________________________________________________________________________
2008-Mar-18            INCOME.DIVIDEND:DIV.BHP.ASX                 CASH         663.02          284.15         2008-Feb-25       [D]     # BHP 356th Dividend
##
```

Linked accounts to
* **ASSET.CAPITAL:LEAF.NAME**

are

* **INCOME.DISTRIBUTION** _DIST.LEAF.NAME_
* **INCOME.DIVIDEND**     _DIV.LEAF.NAME_
* **INCOME.FOREIGN**      _FOR.LEAF.NAME_   These are not foreign exchange gains but rather income distributed or earned from a foreign source
* **INCOME.GAINS.NET**    _GAINS.LEAF.NAME_

The last _GAINS_ linkage is used explicitly only for distributed net capital gains from a managed fund or trust.

# Putting it Together #

A few more details are needed before we can generate the first set of accounts. _Minus Plus_ will concatenate
any _state_ or _journal_ files to produce the accounts. These files should not overlap, that is try and
process the same transaction twice; and _state_ files cannot occur after _journal_ files because a _state_
file is always a complete record of the accounts up to when it was written. If no _state_ file is present the first
journal file must include, before any transactions are processed, the _control_record_ and an indication of the
initial financial year

```
## Set the financial year to that starting on 2007 Jul 01 and start processing the transactions - this
## Should be the financial year present. A date apart from Jul 01 can be used, but the that becomes
## the start of the financial year  

2007-Jul-01 START_JOURNAL
```

The _example.jrn_ file gives a short example of a journal file; it begins like this:

```
##
## A SMSF can receive concessional (taxable) or non-concessional (tax-free) contributions
## which need to be assigned to a specific member. So  INCOME.CONTRIBUTION.TAXABLE:WILKINS.CON
## is a taxable contribution to Wilkins; INCOME.CONTRIBUTION.TAX-FREE:EMMA.NON is a
## tax-free contribution to Emma.


##
## DATE                  CREDIT ACCOUNT                                  DEBIT ACCOUNT            AMOUNT      COMMENTS
##__________________________________________________________________________________________________________________________________________
2008-Jan-21 INCOME.CONTRIBUTION.TAXABLE:WILKINS.CON              ASSET.CURRENT.BANK:CASH          10.00 # Contribution
2008-Feb-08                                    CASH            EXPENSE.GENERAL:BANK.FEES          10.00 # Bank Fees
2008-Feb-20                             WILKINS.CON               ASSET.CURRENT.BANK:ANZ          55.50 # Contribution
2008-Feb-20 INCOME.CONTRIBUTION.TAX-FREE:EMMA.NON                                    ANZ       80320.44 # Contribution
```

The entries are lengthy because at the beginning almost every account is new. Later things become more concise;
```
2008-May-09                            EMMA.WORK                                 CASH       14183.06 # Employer Contribution
2008-May-10                                 CASH                               ESAVER       14200.00 # Transfer to ESAVER
2008-May-12                          WILKINS.NON                               ESAVER       37500.00 # Contribution
2008-May-12                          WILKINS.CON                               ESAVER       12500.00 # Contribution
2008-May-12                                 CASH                               ESAVER          23.88 # Transfer to ESAVER
2008-May-12                                 CASH                               ESAVER      318539.01 # Transfer to ESAVER
```

The _example.jrn_ journal file along with the example header *_example_header.jrn* and the example data file _latest_data.mpxd_
can be used to produce some simple accounts.
With the appropriate entries commented out in the header we obtain we can run _Minus Plus_ using the _mpx_ on  the command line.
The simplest option using all files is
```
mpx Import/latest_data.mpxd Journals/*.jrn
```
which will write the transaction list to the standard output, and financial statements and any errors or logging information
to the standard output. We can therefore catch these streams in output files if we wish
```
mpx Import/latest_data.mpxd Journals/*.jrn 2> reports.txt > listing.txt

```
Financial reports go the _reports.txt_ and the transactions to _listing.txt_

Control can be held over which financial reports are produced; they are made at the end of each financial year and the
flags
* **mpx -A** All Reports
* **mpx -B** Statement of financial position (Balance Sheet)
* **mpx -C** Capital Gains Report  
* **mpx -D** Depreciation Report  
* **mpx -I** Imputation (Franking Credits) Report
* **mpx -M** Market Gains (and Deferred Gains) Report
* **mpx -O** Operating Statement (Profit and Loss)
* **mpx -Q** Dividend Qualification Report
* **mpx -T** Statement of Taxable Position
* **mpx -Z** No Reports

Furthermore extra detail can be obtained in many cases by using the _mpx -x_ flag;
this _mpx -xBMOT_ would yield four reports, with extra detail where possible.


## Some Example Reports

The provided example is quite simple but it does yield an example of foreign exchange
gains and losses; (reported as part of the realized gains with the *-C* option).

```
What The Dickens Super Fund
Capital Gains Report for Period Ending 2008 Jun 30
        ____________________________________________
	   Accounting Capital Gains =>        267.05
	  Accounting Capital Losses =>          0.00
        ____________________________________________
	      Net Accounting Gains  =>        267.05

	Adjusted Gains

	        Long Adjusted Gains =>          0.00
	       Short Adjusted Gains =>        267.05

	       Long Adjusted Losses =>          0.00
	      Short Adjusted Losses =>          0.00


	Capital Gains Before Application of Losses or Discounts

	        Total Capital Gains =>        267.05
        ____________________________________________

After Application of Long Losses
	                 Long Gains =>          0.00
	                Long Losses =>          0.00
        ____________________________________________

After Application of Short Losses
	                Short Gains =>        267.05
	               Short Losses =>          0.00
        ____________________________________________
	        Net Adjusted Gains  =>        267.05
	              Taxable Gains =>        267.05
        ____________________________________________


What The Dickens Super Fund
Realized Capital Gains Report for Period Ending 2008 Jun 30
          Asset      Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable
      ______________________________________________________________________________________________________________________________________________________________________
       IAGPB.ASX     150.000      14,700.00  2008 Mar 13   2008 Jun 16      100.00      15,000.00      14,732.95      14,732.95         267.05    Short Gains         267.05
      ______________________________________________________________________________________________________________________________________________________________________
          Totals                  14,700.00                                             15,000.00      14,732.95      14,732.95         267.05    Short Gains         267.05

What The Dickens Super Fund
Realized Foreign Exchange Gains Report for Period Ending 2008 Jun 30
          Asset      Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable
      ______________________________________________________________________________________________________________________________________________________________________
             USD     500.000         536.60  2008 May 02   2008 Jun 02        1.05         525.10         536.60         536.60         (11.50)   Short Losses        (11.50)
         GBP.CBA    7236.000      15,346.77  2008 May 02   2008 May 06        2.09      15,112.78      15,346.77      15,346.77        (233.98)   Short Losses       (233.98)
      ______________________________________________________________________________________________________________________________________________________________________
          Totals                  15,883.36                                             15,637.88      15,883.36      15,883.36        (245.48)   Short Losses       (245.48)
```

Although computed with the capital gains foreign exchange gains and losses are allocated to the revenue account for tax purposes:
```
Expenses
General Expenses
               GENERAL
	               BANK.FEES                10.00                       0.00
	                   ADMIN               374.00                       0.00
        _________________________________________________________________________
	                 General               384.00
                 FOREX
	            FOREX.LOSSES               245.48                       0.00
        _________________________________________________________________________
	                   Forex               245.48
        _________________________________________________________________________
	        Total Expenses                 629.48                       0.00
        _________________________________________________________________________


        _________________________________________________________________________
	 Total of All Expenses                 629.48                       0.00
        _________________________________________________________________________

```

Here are some more complex reports from other journals

**A Dividend Qualification Report** showing one non fully qualified payment
(To be qualified a dividend must relate to shares held at risk for at least 45 days
before or after the ex-dividend date.) When multiple parcels of shares are held
they need to be considered in a last-in-first-out basis. Franking credits may not
be claimed on unqualified shares in Australia.

```
Detailed Dividend Qualification Report
For the period starting 2017 Jul 01 and ending 2018 Jun 30

   Dividends
       Asset   Ex-Div Date Eligible Units   Payment Date      Qualified    % Qualified       Payment
      _______________________________________________________________________________________________
      WLE.ASX  2018 Apr 12    31667.000      2018 Apr 27      31667.000       100.00          791.68
      WLE.ASX  2017 Nov 23    31667.000      2017 Dec 06      31667.000       100.00          633.34
    WHFPB.ASX  2018 May 23      191.000      2018 Jun 12        191.000       100.00          668.50
    WHFPB.ASX  2017 Nov 24      191.000      2017 Dec 12        191.000       100.00          668.50
      WHF.ASX  2018 May 23     6710.000      2018 Jun 12       6710.000       100.00          603.90
      WHF.ASX  2017 Nov 24     6710.000      2017 Dec 12       6710.000       100.00          587.12
      WAA.ASX  2018 Apr 12    58500.000      2018 Apr 27      58500.000       100.00        1,667.25
      WAA.ASX  2017 Oct 17    42500.000      2017 Oct 27      42500.000       100.00        1,168.75
      TLS.ASX  2018 Feb 28     8000.000      2018 Mar 29       8000.000       100.00          880.00
      TGG.ASX  2017 Sep 07    40000.000      2017 Sep 22      40000.000       100.00        1,800.00
      MQG.ASX  2017 Nov 07      154.000      2017 Dec 13        154.000       100.00          315.70
      MQG.ASX  2017 May 16      154.000      2017 Jul 03        154.000       100.00          431.20
      MLT.ASX  2018 Feb 14    14121.000      2018 Mar 01      14121.000       100.00        1,242.65
      MLT.ASX  2017 Aug 10    10700.000      2017 Sep 05      10700.000       100.00        1,070.00
      FSI.ASX  2018 Feb 26    28000.000      2018 Mar 13      28000.000       100.00        1,050.00
      FSI.ASX  2017 Aug 17    28000.000      2017 Sep 13      28000.000       100.00        1,050.00
      DUI.ASX  2018 Feb 22    17828.000      2018 Mar 14      17828.000       100.00        1,158.82
      DUI.ASX  2017 Aug 30    14600.000      2017 Sep 22      14600.000       100.00        1,168.00
      CTH.UNL  2017 Oct 19        1.000      2017 Nov 07          1.000       100.00      440,468.83
      CIN.ASX  2018 Feb 28     2000.000      2018 Mar 20       2000.000       100.00        1,020.00
      CIN.ASX  2017 Aug 31     2000.000      2017 Sep 25       2000.000       100.00        1,360.00
      CDM.ASX  2018 Apr 09    85158.000      2018 Apr 23      85158.000       100.00        3,406.32
      CDM.ASX  2017 Sep 08    40244.000      2017 Sep 18      40244.000       100.00        1,609.76
      CBA.ASX  2018 Feb 14      605.000      2018 Mar 28        605.000       100.00        1,210.00
      CAM.ASX  2018 Apr 03    70000.000      2018 Apr 27      70000.000       100.00          875.00
      CAM.ASX  2018 Jan 03    70000.000      2018 Jan 25      70000.000       100.00          875.00
      CAM.ASX  2017 Oct 03    50000.000      2017 Oct 27      50000.000       100.00          625.00
      CAM.ASX  2017 Jul 06    50000.000      2017 Jul 28      50000.000       100.00          625.00
      BST.ASX  2018 Mar 08    57673.000      2018 Mar 23      57673.000       100.00          720.91
      BST.ASX  2017 Sep 05    87673.000      2017 Sep 23      77673.000        88.59        1,315.10
      BHP.ASX  2018 Mar 08     4700.000      2018 Mar 27       4700.000       100.00        3,317.51
      BHP.ASX  2017 Sep 07     4700.000      2017 Sep 26       4700.000       100.00        2,488.61
      AUI.ASX  2018 Feb 22     7844.000      2018 Mar 14       7844.000       100.00        1,255.04
      AUI.ASX  2017 Aug 30     3450.000      2017 Sep 23       3450.000       100.00          638.25
      ARG.ASX  2018 Feb 16     5650.000      2018 Mar 09       5650.000       100.00          875.75
      ARG.ASX  2017 Aug 25     5650.000      2017 Sep 15       5650.000       100.00          904.00
      AMH.ASX  2017 Aug 07    47500.000      2017 Aug 24      47500.000       100.00        1,662.50
      ALI.ASX  2018 Mar 02    22632.000      2018 Mar 23      22632.000       100.00          282.90
      ALI.ASX  2017 Sep 08    22632.000      2017 Sep 29      22632.000       100.00          565.80
      AFI.ASX  2018 Feb 08    11533.000      2018 Feb 23      11533.000       100.00        1,153.30
      AFI.ASX  2017 Aug 08     4400.000      2017 Aug 30       4400.000       100.00          616.00
      _______________________________________________________________________________________________
      Qualified Dividends    484,675.99                                        99.97      484,825.99
```

**A detailed capital gains report** Gains and losses are classified as _LONG_ (made on assets held more
than the _CGT_Threshold_, normally one year) and _SHORT_, (made on assets held less than this period).
Taxable gains and losses are adjusted for capital returns, deferred gains etc.

```
No Name Pty Ltd
Capital Gains Report for Period Ending 2019 Jun 30
        ____________________________________________
	   Accounting Capital Gains =>     20,083.16
	  Accounting Capital Losses =>      8,552.52
        ____________________________________________
	      Net Accounting Gains  =>     11,530.64

	Adjusted Gains

	        Long Adjusted Gains =>     18,970.10
	       Short Adjusted Gains =>      1,113.06

	       Long Adjusted Losses =>      4,867.47
	      Short Adjusted Losses =>      3,685.05


	Capital Gains Before Application of Losses or Discounts

	        Total Capital Gains =>     20,083.16
        ____________________________________________

After Application of Long Losses
	                 Long Gains =>     14,102.63
	                Long Losses =>          0.00
        ____________________________________________

After Application of Short Losses
	                Short Gains =>          0.00
	               Short Losses =>      2,571.99
        ____________________________________________
	        Net Adjusted Gains  =>     11,530.64
	     Losses Brought Forward =>     18,631.09
	      Total Adjusted Losses =>      7,100.45
        ____________________________________________


	     Losses Carried Forward =>      7,100.45

No Name Pty Ltd
Realized Capital Gains Report for Period Ending 2019 Jun 30
          Asset     Parcel   Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         AYF.ASX       0    2000.000      11,900.00  2018 Sep 05   2019 May 08        5.80      11,600.00      11,737.09      11,737.09        (137.09)   Short Losses       (137.09)        5.9500
                       1    2257.000      13,338.87  2018 Oct 11   2019 May 08        5.80      13,090.60      13,121.23      13,121.23         (30.63)   Short Losses        (30.63)        5.9100
                       2    1743.000      10,301.13  2018 Oct 12   2019 May 08        5.80      10,109.40      10,163.00      10,163.00         (53.60)   Short Losses        (53.60)        5.9100
                       3    2000.000      11,760.00  2018 Oct 17   2019 May 08        5.80      11,600.00      11,597.09      11,597.09           2.91    Short Gains           2.91         5.8800
                       4     410.000       2,398.50  2018 Oct 26   2019 May 08        5.80       2,378.00       2,378.91       2,378.91          (0.91)   Short Losses         (0.91)        5.8500
                       5    2407.000      14,129.09  2018 Nov 05   2019 May 08        5.80      13,960.60      13,906.98      13,906.98          53.62    Short Gains          53.62         5.8700
                       6    1385.000       8,116.10  2018 Nov 12   2019 May 08        5.80       8,033.00       7,982.55       7,982.55          50.45    Short Gains          50.45         5.8600
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           12202.000      71,943.69  2018 Sep 05   2019 May 08        5.80      70,771.60      70,886.86      70,886.86        (115.26)   Short Losses       (222.24)
                                                                                                                                                          Short Gains         106.98

          Asset     Parcel   Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         WLE.ASX       0   31667.000      34,833.70  2017 Nov 10   2019 May 20        1.13      35,740.77      34,833.70      34,833.70         907.07    Long Gains          907.07         1.1000
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           31667.000      34,833.70  2017 Nov 10   2019 May 20        1.13      35,740.77      34,833.70      34,833.70         907.07    Long Gains          907.07

          Asset     Parcel   Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
       WHFPB.ASX       0     191.000      21,013.82  2016 Jul 27   2018 Dec 03      100.00      19,100.00      21,036.93      21,036.93      (1,936.93)   Long Losses      (1,936.93)      110.0200
      ______________________________________________________________________________________________________________________________________________________________________________________________
                             191.000      21,013.82  2016 Jul 27   2018 Dec 03      100.00      19,100.00      21,036.93      21,036.93      (1,936.93)   Long Losses      (1,936.93)

          Asset     Parcel   Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         TLS.ASX       0    8000.000      28,320.00  2017 Nov 02   2018 Oct 24        3.12      24,970.05      28,351.15      28,351.15      (3,381.10)   Short Losses     (3,381.10)        3.5400
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            8000.000      88,423.65  2017 Nov 02   2018 Oct 24        3.12      24,970.05      28,351.15      28,351.15      (3,381.10)   Short Losses     (3,381.10)

          Asset     Parcel   Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         MQG.ASX       0      98.000       7,575.89  2016 Aug 10   2019 May 08      124.03      12,154.94       7,523.64       7,523.64       4,631.30    Long Gains        4,631.30        77.3050
                       2       2.000         331.10  2018 Dec 18   2019 May 08      124.03         248.06         329.77         329.77         (81.71)   Short Losses        (81.71)      165.5500
      ______________________________________________________________________________________________________________________________________________________________________________________________
                             100.000      12,236.07  2016 Aug 10   2019 May 08      124.03      12,403.00       7,853.42       7,853.42       4,549.58    Short Losses        (81.71)
                                                                                                                                                          Long Gains        4,631.30

          Asset     Parcel   Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         FSI.ASX       0   14948.000      23,723.10  2016 Sep 29   2019 May 08        1.73      25,785.30      23,749.19      23,749.19       2,036.11    Long Gains        2,036.11         1.5870
                       1      52.000          82.68  2016 Sep 30   2019 May 08        1.73          89.70          82.78          82.78           6.92    Long Gains            6.92         1.5900
                       2    3000.000       4,605.00  2016 Oct 27   2019 May 08        1.73       5,175.00       4,624.95       4,624.95         550.05    Long Gains          550.05         1.5350
                       3   10000.000      16,000.00  2017 Mar 24   2019 May 08        1.73      17,250.00      16,019.95      16,019.95       1,230.05    Long Gains        1,230.05         1.6000
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           28000.000      44,410.78  2016 Sep 29   2019 May 08        1.73      48,300.00      44,476.87      44,476.87       3,823.13    Long Gains        3,823.13

          Asset     Parcel   Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         CIN.ASX       0     609.000      19,661.33  2017 Aug 10   2018 Oct 25       31.15      18,971.94      19,681.13      19,681.13        (709.19)   Long Losses        (709.19)       32.2846
      ______________________________________________________________________________________________________________________________________________________________________________________________
                             609.000     125,180.81  2017 Aug 10   2018 Oct 25       31.15      18,971.94      19,681.13      19,681.13        (709.19)   Long Losses        (709.19)

          Asset     Parcel   Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         CDM.ASX       0    9302.000      11,720.52  2017 Aug 10   2018 Oct 31        1.07       9,979.70      11,733.41      11,733.41      (1,753.71)   Long Losses      (1,753.71)        1.2600
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            9302.000     129,763.95  2017 Aug 10   2018 Oct 31        1.07       9,979.70      11,733.41      11,733.41      (1,753.71)   Long Losses      (1,753.71)

          Asset     Parcel   Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
        CAMG.ASX       0    8334.000       8,000.64  2017 Dec 14   2018 Oct 25        1.00       8,314.05       8,000.64       8,000.64         313.41    Short Gains         313.41         0.9600
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            8334.000       8,000.64  2017 Dec 14   2018 Oct 25        1.00       8,314.05       8,000.64       8,000.64         313.41    Short Gains         313.41

          Asset     Parcel   Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         BST.ASX       1    8923.000       8,709.41  2016 Oct 04   2018 Oct 23        0.93       8,253.78       8,721.41       8,721.41        (467.64)   Long Losses        (467.64)        0.9761
                       2    7000.000       6,440.00  2016 Oct 31   2018 Oct 23        0.93       6,475.00       6,459.95       6,459.95          15.05    Long Gains           15.05         0.9200
                       3    6189.000       5,260.65  2017 Mar 14   2018 Oct 23        0.93       5,724.83       5,280.60       5,280.60         444.23    Long Gains          444.23         0.8500
                       4    5561.000       4,726.85  2017 Mar 15   2018 Oct 23        0.93       5,143.93       4,726.85       4,726.85         417.08    Long Gains          417.08         0.8500
                       5   10000.000       8,700.00  2017 May 19   2018 Oct 23        0.93       9,250.00       8,719.95       8,719.95         530.05    Long Gains          530.05         0.8700
                       6   10000.000       8,650.00  2017 Aug 04   2018 Oct 23        0.93       9,250.00       8,669.95       8,669.95         580.05    Long Gains          580.05         0.8650
                       7   10000.000       8,800.00  2017 Sep 01   2018 Oct 23        0.93       9,250.00       8,819.95       8,819.95         430.05    Long Gains          430.05         0.8800
                       8   10869.000       9,999.48  2018 Oct 25   2019 May 08        0.95      10,325.55      10,019.43      10,019.43         306.12    Short Gains         306.12         0.9200
                       9    4775.000       4,345.25  2018 Oct 31   2019 May 08        0.95       4,536.25       4,365.20       4,365.20         171.05    Short Gains         171.05         0.9100
                      10    4310.000       3,879.00  2018 Nov 01   2019 May 08        0.95       4,094.50       3,879.00       3,879.00         215.50    Short Gains         215.50         0.9000
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           77627.000      98,792.53  2016 Oct 04   2019 May 08        0.95      72,303.83      69,662.29      69,662.29       2,641.54    Short Gains         692.67
                                                                                                                                                          Long Losses        (467.64)
                                                                                                                                                          Long Gains        2,416.50

          Asset     Parcel   Units           Cost        From           To         Price         Proceeds       Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         BHP.ASX       1     700.000      15,582.00  2017 Jun 21   2018 Oct 24       32.58      22,804.05      15,611.95      15,611.95       7,192.10    Long Gains        7,192.10        22.2600
      ______________________________________________________________________________________________________________________________________________________________________________________________
                             700.000     126,842.17  2016 Sep 30   2018 Oct 24       32.58      22,804.05      15,611.95      15,611.95       7,192.10    Long Gains        7,192.10

      ______________________________________________________________________________________________________________________________________________________________________________________________
      ______________________________________________________________________________________________________________________________________________________________________________________________
          Totals                         761,441.81                                            343,658.99     332,128.35     332,128.35      11,530.64    Short Losses     (3,685.05)
                                                                                                                                                          Short Gains       1,113.06
                                                                                                                                                          Long Losses      (4,867.47)
                                                                                                                                                          Long Gains       18,970.10

```                                                                                                                                                          
**A Detailed Market Gains Report** for 2014. This report is useful in planning asset disposals using the manual method to minimize (or maximize for that matter) tax liability, since
parcels can be selected according  to their gain, loss and whether they qualify as _LONG_ or _SHORT_ gains and losses.
```
What The Dickens Superannuation Fund
Market Gains Report for Period Ending 2010 Jun 30

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         HHY.ASX       0    2810.000       2,795.95  2008 Nov 17   2010 Jul 01        1.16       3,264.07       2,882.60       2,882.60         381.46    Long Gains          381.46         0.9950
                       1    1190.000       1,184.05  2008 Nov 18   2010 Jul 01        1.16       1,382.29       1,207.75       1,207.75         174.55    Long Gains          174.55         0.9950
                       2    3980.000       3,920.30  2008 Nov 27   2010 Jul 01        1.16       4,623.13       4,025.13       4,025.13         598.00    Long Gains          598.00         0.9850
                       3    4020.000       3,959.70  2008 Nov 28   2010 Jul 01        1.16       4,669.59       4,039.75       4,039.75         629.84    Long Gains          629.84         0.9850
                       4    6432.000       6,335.52  2009 Jan 28   2010 Jul 01        1.16       7,471.35       6,494.30       6,494.30         977.05    Long Gains          977.05         0.9850
                       5    5860.000       8,031.85  2010 Apr 27   2010 Jul 01        1.16       6,806.92       8,148.54       8,148.54      (1,341.62)   Short Losses     (1,341.62)        1.3706
                       6     539.000         681.98  2010 May 10   2010 Jul 01        1.16         626.10         692.71         692.71         (66.62)   Short Losses        (66.62)        1.2653
                       7    5000.000       5,807.95  2010 May 28   2010 Jul 01        1.16       5,807.95       5,907.51       5,907.51         (99.56)   Short Losses        (99.56)        1.1616
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           29831.000      32,717.30  2008 Nov 17   2010 Jul 01        1.16      34,651.39      33,398.28      33,398.28       1,253.11    Short Losses     (1,507.79)
                                                                                                                                                          Long Gains        2,760.91

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         CPA.ASX       1    6450.000       5,929.20  2009 Oct 30   2010 Jul 01        0.92       5,950.12       5,870.85       5,870.85          79.27    Short Gains          79.27         0.9193
                       2   13186.000      12,164.07  2009 Dec 10   2010 Jul 01        0.92      12,164.07      12,044.78      12,044.78         119.29    Short Gains         119.29         0.9225
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           19636.000      18,093.27  2009 Oct 13   2010 Jul 01        0.92      18,114.19      17,915.62      17,915.62         198.56    Short Gains         198.56

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         AYT.ASX       1      57.000          71.53  2008 Nov 24   2010 Jul 01        1.55          88.18          68.88          68.88          19.30    Long Gains           19.30         1.2550
                       2    5000.000       6,225.00  2008 Dec 15   2010 Jul 01        1.55       7,735.01       6,007.60       6,007.60       1,727.42    Long Gains        1,727.42         1.2450
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            5057.000       6,296.53  2008 Nov 24   2010 Jul 01        1.55       7,823.19       6,076.48       6,076.48       1,746.71    Long Gains        1,746.71

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         AYF.ASX       1     461.000       3,157.85  2008 Nov 17   2010 Jul 01        6.50       2,995.98       3,040.57       3,040.57         (44.59)   Long Losses         (44.59)        6.8500
                       2     470.000       3,149.00  2008 Nov 18   2010 Jul 01        6.50       3,054.47       3,028.83       3,028.83          25.64    Long Gains           25.64         6.7000
                       3    1000.000       6,050.00  2008 Dec 01   2010 Jul 01        6.50       6,498.88       5,761.96       5,761.96         736.92    Long Gains          736.92         6.0500
                       4     720.000       3,960.00  2008 Dec 29   2010 Jul 01        6.50       4,679.19       3,759.58       3,759.58         919.61    Long Gains          919.61         5.5000
                       5     370.000       2,035.00  2008 Dec 30   2010 Jul 01        6.50       2,404.59       1,916.23       1,916.23         488.35    Long Gains          488.35         5.5000
                       6    2542.000      15,000.00  2009 Aug 20   2010 Jul 01        6.50      16,520.15      14,567.32      14,567.32       1,952.83    Short Gains       1,952.83         5.9009
                       7     107.000         695.38  2010 Apr 16   2010 Jul 01        6.50         695.38         677.17         677.17          18.21    Short Gains          18.21         6.4989
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            5670.000      34,047.23  2008 Nov 04   2010 Jul 01        6.50      36,848.64      32,751.67      32,751.67       4,096.97    Short Gains       1,971.04
                                                                                                                                                          Long Losses         (44.59)
                                                                                                                                                          Long Gains        2,170.52

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         WHF.ASX       1     700.000       1,808.93  2009 Jul 09   2010 Jul 01        2.98       2,082.50       1,808.93       1,808.93         273.57    Short Gains         273.57         2.5842
                       2    2000.000       6,172.95  2010 May 28   2010 Jul 01        2.98       5,950.00       6,172.95       6,172.95        (222.95)   Short Losses       (222.95)        3.0865
                       3      20.000          59.50  2010 May 31   2010 Jul 01        2.98          59.50          59.50          59.50           0.00    Zero Gains            0.00         2.9750
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            2720.000       8,041.38  2009 Jul 09   2010 Jul 01        2.98       8,092.00       8,041.38       8,041.38          50.62    Short Losses       (222.95)
                                                                                                                                                          Short Gains         273.57

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         WFL.ASX       0   21700.000       8,061.95  2010 Apr 22   2010 Jul 01        0.37       8,061.95       8,061.95       8,061.95           0.00    Zero Gains            0.00         0.3715
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           21700.000       8,061.95  2010 Apr 22   2010 Jul 01        0.37       8,061.95       8,061.95       8,061.95           0.00

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         WAX.ASX       0    8250.000       5,931.70  2010 Feb 03   2010 Jul 01        0.72       5,931.70       5,931.70       5,931.70           0.00    Zero Gains            0.00         0.7190
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            8250.000       5,931.70  2010 Feb 03   2010 Jul 01        0.72       5,931.70       5,931.70       5,931.70           0.00

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         WAM.ASX       1    6000.000       5,070.00  2009 Feb 16   2010 Jul 01        1.26       7,590.00       5,086.57       5,086.57       2,503.43    Long Gains        2,503.43         0.8450
                       3    2434.000       3,124.13  2010 Apr 27   2010 Jul 01        1.26       3,079.01       3,124.13       3,124.13         (45.12)   Short Losses        (45.12)        1.2835
                       4    3866.000       4,890.49  2010 Apr 29   2010 Jul 01        1.26       4,890.49       4,890.49       4,890.49           0.00    Zero Gains            0.00         1.2650
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           12300.000      13,084.62  2009 Feb 16   2010 Jul 01        1.26      15,559.50      13,101.19      13,101.19       2,458.31    Short Losses        (45.12)
                                                                                                                                                          Long Gains        2,503.43

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         WAA.ASX       0    6015.000       6,012.38  2010 May 28   2010 Jul 01        1.00       6,012.38       6,012.38       6,012.38           0.00    Zero Gains            0.00         0.9996
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            6015.000       6,012.38  2010 May 28   2010 Jul 01        1.00       6,012.38       6,012.38       6,012.38           0.00

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         TLS.ASX       0    1900.000       6,093.95  2009 Oct 13   2010 Jul 01        3.05       5,788.30       6,093.95       6,093.95        (305.65)   Short Losses       (305.65)        3.2073
                       1    1820.000       6,033.45  2009 Oct 29   2010 Jul 01        3.05       5,544.58       6,033.45       6,033.45        (488.87)   Short Losses       (488.87)        3.3151
                       2    1850.000       6,100.95  2010 Feb 16   2010 Jul 01        3.05       5,635.98       6,100.95       6,100.95        (464.97)   Short Losses       (464.97)        3.2978
                       3    2000.000       6,092.95  2010 Mar 11   2010 Jul 01        3.05       6,092.95       6,092.95       6,092.95           0.00    Zero Gains            0.00         3.0465
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            7570.000      24,321.30  2009 Oct 13   2010 Jul 01        3.05      23,061.82      24,321.30      24,321.30      (1,259.48)   Short Losses     (1,259.48)

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         NAB.ASX       1     232.000       6,102.07  2010 May 06   2010 Jul 01       26.30       6,102.07       6,102.07       6,102.07           0.00    Zero Gains            0.00        26.3020
      ______________________________________________________________________________________________________________________________________________________________________________________________
                             232.000       6,102.07  2009 Nov 09   2010 Jul 01       26.30       6,102.07       6,102.07       6,102.07           0.00

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         DUI.ASX       4    1745.000       3,490.00  2009 Apr 30   2010 Jul 01        3.02       5,275.05       3,490.00       3,490.00       1,785.05    Long Gains        1,785.05         2.0000
                       5    1000.000       3,022.95  2010 May 28   2010 Jul 01        3.02       3,022.95       3,022.95       3,022.95           0.00    Zero Gains            0.00         3.0229
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            2745.000       6,512.95  2009 Feb 11   2010 Jul 01        3.02       8,298.00       6,512.95       6,512.95       1,785.05    Long Gains        1,785.05

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         CTX.ASX       0     666.000       6,393.60  2009 Mar 24   2010 Jul 01        8.94       5,954.04       6,424.30       6,424.30        (470.26)   Long Losses        (470.26)        9.6000
                       1     584.000       6,053.99  2009 Nov 17   2010 Jul 01        8.94       5,220.96       6,053.99       6,053.99        (833.03)   Short Losses       (833.03)       10.3664
                       2    1100.000       9,834.00  2010 Feb 16   2010 Jul 01        8.94       9,834.00       9,884.00       9,884.00         (50.00)   Short Losses        (50.00)        8.9400
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            2350.000      22,281.59  2009 Mar 24   2010 Jul 01        8.94      21,009.00      22,362.29      22,362.29      (1,353.29)   Short Losses       (883.03)
                                                                                                                                                          Long Losses        (470.26)

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         BSL.ASX       1     900.000       2,079.00  2009 May 01   2010 Jul 01        2.46       2,210.53       2,089.63       2,089.63         120.90    Long Gains          120.90         2.3100
                       2    2600.000       4,030.00  2009 May 28   2010 Jul 01        2.46       6,385.97       4,030.00       4,030.00       2,355.97    Long Gains        2,355.97         1.5500
                       4     259.000         714.22  2010 Jan 28   2010 Jul 01        2.46         636.14         714.22         714.22         (78.08)   Short Losses        (78.08)        2.7576
                       5    2041.000       5,012.99  2010 May 05   2010 Jul 01        2.46       5,012.99       5,012.99       5,012.99           0.00    Zero Gains            0.00         2.4561
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            5800.000      11,836.21  2009 May 01   2010 Jul 01        2.46      14,245.64      11,846.84      11,846.84       2,398.79    Short Losses        (78.08)
                                                                                                                                                          Long Gains        2,476.88

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         BLD.ASX       1    1034.000       5,813.01  2010 Jan 21   2010 Jul 01        5.48       5,666.27       5,813.01       5,813.01        (146.74)   Short Losses       (146.74)        5.6219
                       2    1100.000       6,027.95  2010 May 28   2010 Jul 01        5.48       6,027.95       6,027.95       6,027.95           0.00    Zero Gains            0.00         5.4800
      ______________________________________________________________________________________________________________________________________________________________________________________________
                            2134.000      11,840.96  2009 Oct 19   2010 Jul 01        5.48      11,694.22      11,840.96      11,840.96        (146.74)   Short Losses       (146.74)

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         BHP.ASX       5     144.000       5,571.36  2008 Feb 20   2010 Jul 01       37.50       5,399.29       5,574.83       5,574.83        (175.54)   Long Losses        (175.54)       38.6900
                       7     256.000       7,621.12  2008 Oct 06   2010 Jul 01       37.50       9,598.74       7,651.82       7,651.82       1,946.92    Long Gains        1,946.92        29.7700
      ______________________________________________________________________________________________________________________________________________________________________________________________
                             400.000      13,192.48  2008 Feb 20   2010 Jul 01       37.50      14,998.03      13,226.65      13,226.65       1,771.39    Long Losses        (175.54)
                                                                                                                                                          Long Gains        1,946.92

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
        FARM.990       0       1.000     484,906.85  2008 May 05   2010 Jul 01  561,000.00     561,000.00     511,650.95     511,650.95      49,349.05    Long Gains       49,349.05   484,906.8500
      ______________________________________________________________________________________________________________________________________________________________________________________________
                               1.000     484,906.85  2008 May 05   2010 Jul 01  561,000.00     561,000.00     511,650.95     511,650.95      49,349.05    Long Gains       49,349.05

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
      UBS_INCOME       0   23513.604      21,000.00  2010 Feb 15   2010 Jul 01        0.90      21,152.84      20,532.49      20,532.49         620.35    Short Gains         620.35         0.8931
                       1    1104.484       1,000.00  2010 Mar 26   2010 Jul 01        0.90         993.59         978.04         978.04          15.55    Short Gains          15.55         0.9054
                       2     414.491         369.27  2010 Apr 01   2010 Jul 01        0.90         372.88         361.03         361.03          11.85    Short Gains          11.85         0.8909
                       3    1111.605       1,000.00  2010 May 06   2010 Jul 01        0.90       1,000.00         977.90         977.90          22.10    Short Gains          22.10         0.8996
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           26144.184      23,369.27  2010 Feb 15   2010 Jul 01        0.90      23,519.31      22,849.46      22,849.46         669.85    Short Gains         669.85

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
       UBS_FIXED       0   25167.785      21,000.00  2010 Feb 15   2010 Jul 01        0.84      21,176.18      20,728.35      20,728.35         447.83    Short Gains         447.83         0.8344
                       1    1187.085       1,000.00  2010 Mar 26   2010 Jul 01        0.84         998.81         987.19         987.19          11.63    Short Gains          11.63         0.8424
                       2     316.349         263.55  2010 Apr 01   2010 Jul 01        0.84         266.18         260.14         260.14           6.04    Short Gains           6.04         0.8331
                       3    1188.495       1,000.00  2010 May 06   2010 Jul 01        0.84       1,000.00         987.17         987.17          12.83    Short Gains          12.83         0.8414
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           27859.714      23,263.55  2010 Feb 15   2010 Jul 01        0.84      23,441.17      22,962.84      22,962.84         478.33    Short Gains         478.33

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
        UBS_CASH       1    3801.647       4,001.99  2009 Nov 26   2010 Jul 01        1.05       3,995.89       4,001.99       4,001.99          (6.10)   Short Losses         (6.10)        1.0527
                       2    2849.544       3,000.00  2010 Jan 21   2010 Jul 01        1.05       2,995.14       3,000.00       3,000.00          (4.86)   Short Losses         (4.86)        1.0528
                       3   13313.047      14,000.00  2010 Feb 04   2010 Jul 01        1.05      13,993.28      14,000.00      14,000.00          (6.72)   Short Losses         (6.72)        1.0516
                       4      58.876          61.89  2010 Mar 01   2010 Jul 01        1.05          61.88          61.89          61.89          (0.01)   Short Losses         (0.01)        1.0512
                       5     948.857       1,000.00  2010 Mar 26   2010 Jul 01        1.05         997.34       1,000.00       1,000.00          (2.66)   Short Losses         (2.66)        1.0539
                       6      59.844          62.92  2010 Apr 01   2010 Jul 01        1.05          62.90          62.92          62.92          (0.02)   Short Losses         (0.02)        1.0514
                       7      70.038          73.61  2010 Apr 28   2010 Jul 01        1.05          73.62          73.61          73.61           0.01    Short Gains           0.01         1.0510
                       8     950.661       1,000.00  2010 May 06   2010 Jul 01        1.05         999.24       1,000.00       1,000.00          (0.76)   Short Losses         (0.76)        1.0519
                       9      83.922          88.21  2010 Jun 01   2010 Jul 01        1.05          88.21          88.21          88.21           0.00    Zero Gains            0.00         1.0511
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           22136.436      23,288.62  2009 Nov 26   2010 Jul 01        1.05      23,267.50      23,288.62      23,288.62         (21.13)   Short Losses        (21.13)
                                                                                                                                                          Short Gains           0.01

          Asset     Parcel   Units           Cost        From         Latest       Price           Value        Reduced       Adjusted      Accounting      Type            Taxable         Per Unit
         UBS_AUS       0   21770.682      24,000.00  2008 Dec 17   2010 Jul 01        1.04      22,750.36      24,000.00      24,000.00      (1,249.64)   Long Losses      (1,249.64)        1.1024
                       1    2223.046       2,400.00  2009 Mar 16   2010 Jul 01        1.04       2,323.08       2,400.00       2,400.00         (76.92)   Long Losses         (76.92)        1.0796
                       2    2299.952       2,400.00  2009 May 25   2010 Jul 01        1.04       2,403.45       2,400.00       2,400.00           3.45    Long Gains            3.45         1.0435
                       3     953.107       1,000.00  2010 Mar 26   2010 Jul 01        1.04         996.00       1,000.00       1,000.00          (4.00)   Short Losses         (4.00)        1.0492
                       4     395.146         408.70  2010 Apr 01   2010 Jul 01        1.04         412.93         408.70         408.70           4.23    Short Gains           4.23         1.0343
                       5     956.938       1,000.00  2010 May 06   2010 Jul 01        1.04       1,000.00       1,000.00       1,000.00           0.00    Zero Gains            0.00         1.0450
      ______________________________________________________________________________________________________________________________________________________________________________________________
                           28598.871      31,208.70  2008 Dec 17   2010 Jul 01        1.04      29,885.81      31,208.70      31,208.70      (1,322.89)   Short Losses         (4.00)
                                                                                                                                                          Short Gains           4.23
                                                                                                                                                          Long Losses      (1,326.56)
                                                                                                                                                          Long Gains            3.45

      ______________________________________________________________________________________________________________________________________________________________________________________________
      ______________________________________________________________________________________________________________________________________________________________________________________________
          Totals                         814,410.92                                            901,617.51     839,464.29     839,464.29      62,153.23    Short Losses     (4,168.33)
                                                                                                                                                          Short Gains       3,595.59
                                                                                                                                                          Long Losses      (2,016.94)
                                                                                                                                                          Long Gains       64,742.92
        ____________________________________________
	               Market Gains =>     68,338.51
	              Market Losses =>      6,185.28
        ____________________________________________

After Application of Deferred Losses
	             Deferred Gains =>     62,153.23
        ____________________________________________


```

**A Depreciation Report** (not detailed) [Depreciation](https://github.com/oycar/minus-plus/wiki/More-Minus-Plus-Examples.md). is calculated automatically when depreciating *ASSET.FIXED* accounts are used.
```
No Name Pty Ltd
Depreciation Schedule for the Period [2017 Jul 01, 2018 Jul 01]

           Asset      Method      From          To           Opening        Closing       Second Element  Adjusted    Depreciation
      ____________________________________________________________________________________________________________________________
      WESTROW.TV  Dim. Value [2017 Jul 01, 2018 Jul 01]      1,637.00       1,310.05           0.00       1,310.05         326.95
   WESTROW.TABLE  Dim. Value [2017 Jul 01, 2018 Jul 01]      2,540.00       2,159.52           0.00       2,159.52         380.48
  WESTROW.STOOLS  Dim. Value [2017 Jul 01, 2018 Jul 01]      1,640.00       1,394.34           0.00       1,394.34         245.66
    WESTROW.SOFA  Dim. Value [2017 Jul 01, 2018 Jul 01]      2,985.35       2,538.16           0.00       2,538.16         447.19
    WESTROW.OVEN  Dim. Value [2017 Jul 01, 2018 Jul 01]      2,216.00       1,847.17           0.00       1,847.17         368.83
   WESTROW.LIFTS  Dim. Value [2017 Jul 01, 2018 Jul 01]     10,394.00       9,702.02           0.00       9,702.02         691.98
     WESTROW.HOB  Dim. Value [2017 Jul 01, 2018 Jul 01]      2,007.00       1,672.96           0.00       1,672.96         334.04
  WESTROW.FRIDGE  Dim. Value [2017 Jul 01, 2018 Jul 01]      1,409.00       1,174.49           0.00       1,174.49         234.51
    WESTROW.FANS  Dim. Value [2017 Jul 01, 2018 Jul 01]      1,082.00         937.93           0.00         937.93         144.07
    WESTROW.DISH  Dim. Value [2017 Jul 01, 2018 Jul 01]      2,100.00       1,680.58           0.00       1,680.58         419.42
  WESTROW.CARPET  Dim. Value [2017 Jul 01, 2018 Jul 01]      3,491.00       2,793.76           0.00       2,793.76         697.24
 WESTROW.CAPITAL  Dim. Value [2017 Jul 01, 2018 Jul 01]    305,204.00     289,964.70           0.00     289,964.70      15,239.30
     WESTROW.BED  Dim. Value [2017 Jul 01, 2018 Jul 01]      1,081.50         919.50           0.00         919.50         162.00
  WESTROW.AIRCON  Dim. Value [2017 Jul 01, 2018 Jul 01]      8,291.00       7,187.05           0.00       7,187.05       1,103.95
        KSH.POOL  Pool Value [2017 Jul 01, 2018 Jul 01]     15,597.77      12,695.84           0.00      12,574.95       2,901.93

 Depreciation from Sales                                                                                                    20.89
      ____________________________________________________________________________________________________________________________
     Period Depreciation                                                                                                23,718.46
```


# The Transaction Listing #

The other useful output from _Minus Plus_ is the transaction listing produced when a journal file is processed. This is broadly similar to the input journal
but several transactions have been expanded,
```
2008 Jan 21    WILKINS.CON          CASH        10.00              # Contribution
2008 Feb 08           CASH     BANK.FEES        10.00              # Bank Fees
2008 Feb 20    WILKINS.CON           ANZ        55.50              # Contribution
2008 Feb 20       EMMA.NON           ANZ     80320.44              # Contribution
2008 Feb 20            ANZ       BHP.ASX     80370.44    2076.000  50.00  # BHP Shares Initial Investment [[BHP Holding Statement 2008 Feb]] [[BHP Buy 2008 Feb]]
2008 Feb 29    WILKINS.CON          CASH       500.00              # Contribution
2008 Mar 03           CASH         ADMIN       374.00              # Simple Fund Subscription
2008 Mar 04           CASH        ESAVER       125.00              # Transfer to Savings
2008 Mar 04  WILKINS.TAX-FREE        ESAVER      1583.44              # WILKINS Roll in
2008 Mar 04  WILKINS.TAXABLE        ESAVER    146525.18              # WILKINS Roll in
2008 Mar 05            ANZ          CASH         5.49              # Transfer to Bank
2008 Mar 06           CASH        ESAVER         6.48              # Transfer to Savings
2008 Mar 12         ESAVER    TERM00.CUA     70000.00              2008 Jun 12  # Term deposit 3 months
2008 Mar 12         ESAVER           ANZ     50000.00              # Transfer to ANZ Account
2008 Mar 13            ANZ     PXUPA.ASX     10982.95     150.000  32.95  # Initial Investment PXUPA [[PXUPA Holding Statement 2008 Mar]] [[PXUPA Buy 2008 Mar]]
2008 Mar 13            ANZ     BENPA.ASX     13270.45     150.000  32.95  # Initial Investment BENPA [[BENPA Holding Statement 2008 Mar]] [[BENPA Buy 2008 Mar]]
2008 Mar 13            ANZ     SGBPD.ASX     10537.95     110.000  32.95  # Initial Investment SGBPD [[SGBPD Holding Statement 2008 Mar]] [[SGBPD Buy 2008 Mar]]
2008 Mar 13            ANZ     IAGPB.ASX     14732.95     150.000  32.95  # Initial Investment IAGPB [[IAGPB Holding Statement 2008 Mar]] [[IAGPB Buy 2008 Mar]]
2008 Mar 13            ANZ        ESAVER       475.00              # Transfer to ESAVER
2008 Mar 18        ANZ.INT           ANZ        50.29              # Interest (ANZ)
2008 Mar 18    DIV.BHP.ASX          CASH       663.02              284.15  2008 Feb 25  # BHP 356th Dividend [[BHP Dividend 2008 Mar]]
2008 Mar 19           CASH        ESAVER       663.00              # Transfer to ESAVER
2008 Mar 21  # CUA Bank Statements [[CUA Statement 2008 Mar]]
2008 Mar 28            ANZ          CASH        50.00              # Transfer to CUA
2008 Mar 29           CASH        ESAVER        50.00              # Transfer to ESAVER
2008 Apr 01        ESA.INT        ESAVER       337.05              # eSaver Interest
2008 Apr 04      EMMA.WORK          CASH      7895.06              # Employer Contribution
2008 Apr 05           CASH        ESAVER      7895.01              # Transfer to ESAVER
2008 Apr 09    WILKINS.NON           ANZ      8382.00              # Contributions (WILKINS.
2008 Apr 09            ANZ       BHP.ASX      8432.00     200.000  50.00  # BHP in specie transfer (200 units) [[BHP Holding Statement 2008 Apr]] [[BHP Buy 2008 Apr]]
2008 Apr 09         ESAVER           ANZ        50.00              # Transfer to ANZ Account
2008 Apr 12    WILKINS.NON        ESAVER     14000.00              # Contribution
2008 Apr 18        ANZ.INT           ANZ         0.01              # Interest (ANZ)
2008 Apr 23    WILKINS.SPC        ESAVER      3000.00              # Spouse contribution
2008 May 01        ESA.INT        ESAVER       268.98              # Interest (ESaver)
2008 May 01         ESAVER          CASH     48100.00              # Transfer to Cash
2008 May 01  DIV.BENPA.ASX          CASH       460.74              197.46  2008 Apr 14  # BENPA Interim Dividend [[BENPA Dividend 2008 May]]
2008 May 02           CASH       GBP.CBA     20000.00    9430.000  # Explicit Conversion, 1.0000 AUD translates to 0.4715 GBP
2008 May 02           CASH           USD       536.60     500.000  # Market Conversion
2008 May 06        GBP.CBA      BHP.FTSE     15112.78       4.000  75.19  # BHP Shares (London Market) [[BHP Holding Statement 2008 May]] [[BHP Buy 2008 May]]
2008 May 06           CASH      FARM.990     48500.00       1.000  # Down payment on Farm
2008 May 09      EMMA.WORK          CASH     14183.06              # Employer Contribution
2008 May 10           CASH        ESAVER     14200.00              # Transfer to ESAVER
2008 May 12    WILKINS.NON        ESAVER     37500.00              # Contribution
2008 May 12    WILKINS.CON        ESAVER     12500.00              # Contribution
2008 May 12           CASH        ESAVER        23.88              # Transfer to ESAVER
2008 May 12           CASH        ESAVER    318539.01              # Transfer to ESAVER
2008 May 12  EMMA.TAX-FREE          CASH      5000.00              # Emma's Rollin
2008 May 12   EMMA.TAXABLE          CASH    313539.01              # Emma's Rollin
2008 May 20  DIV.SGBPD.ASX          CASH       171.06              73.31  2008 May 04  # Dividends (SGBPD) [[SGBPD Dividend 2008 May]]
2008 May 21           CASH        ESAVER       190.00              # Transfer to ESAVER
2008 May 31        ESA.INT        ESAVER      1557.40              # Interest (ESaver)
2008 Jun 02            USD          CASH       525.10    -500.000  # Market Conversion - AUD will be credited to the debit account
2008 Jun 06      EMMA.WORK          CASH     14022.36              # Employer Contribution
2008 Jun 07           CASH        ESAVER     14023.00              # Transfer to ESAVER
2008 Jun 12     TERM00.INT        ESAVER      1314.47              # Interest (CUA Term Deposit)
2008 Jun 12     TERM00.CUA        ESAVER     70000.00              # Close term deposit
2008 Jun 16  DIV.IAGPB.ASX          CASH       339.18              145.36  2008 May 28  # IAGPB Dividend [[IAGPB Dividend 2008 Jun]]
2008 Jun 16      IAGPB.ASX          CASH     15000.00    -150.000  # Disposal of 150 units in IAGPB.ASX - No Brokerage [[IAGPB Sell 2008 Jun]] [[IAGPB Holding Statement 2008 Jun]]
2008 Jun 16           CASH        ESAVER     15339.00              # Transfer to ESAVER
2008 Jun 26         ESAVER          CASH    436550.00              # Transfer from ESAVER
2008 Jun 26           CASH      FARM.990    436401.85           I  2008 May 06  # Farm Final Installment
2008 Jun 26           CASH      FARM.990         5.00           I  2008 May 06  # Bank Charges for Bank Cheque
2008 Jun 27         ESAVER          CASH       600.00              # Transfer from ESAVER
2008 Jun 29         ESAVER          CASH     26100.00              # Transfer to Cash
2008 Jun 30  FOR.PXUPA.ASX          CASH       726.63              # PXUPA distribution [[PXUPA Distribution 2008 Jun]]
2008 Jun 30       CASH.INT          CASH         3.44              # Cash A/C Interest
2008 Jun 30      EMMA.WORK          CASH     12576.00              # Employer Contribution
2008 Jun 30      EMMA.WORK          CASH      1607.06              # Employer Contribution
2008 Jun 30        ESA.INT        ESAVER      2252.98              # Interest (ESaver)
```
Above is the listing for the _Example_ folder; the document have not been located (because the document folder doesn't exist!), and this is indicated
by them being shown surrounded by double square brackets. If the files were found they are presented as a URI instead; as in this clip from another listing:
```
2019 May 02        WFT.DUE    SETTLE.CBA     30000.00              # Interim 2019 Distribution from WFT [[WFT Distribution 2019 May]]
2019 May 03   TERM_K14.INT           CBA      1718.36              # Term Deposit Interest
2019 May 08        AYF.ASX       AYF.DUE      1176.63              # Return of Capital file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/AYF%20Annual%20Tax%20Statement%202019%20Jun.pdf
2019 May 08        AYF.ASX     DISPOSALS     70771.60  -12202.000  # Sell to CWSF (off-market) file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/AYF%20Sell%202019%20May.pdf file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/AYF%20Holding%20Statement%202019%20May.pdf
2019 May 08        MQG.ASX     DISPOSALS     12154.94     -98.000  # Sell 98 units FIFO file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/MQG%20Sell%202019%20May.pdf file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/MQG%20Holding%20Statement%202019%20May.pdf
2019 May 08        MQG.ASX     DISPOSALS       248.06      -2.000  2018 Dec 18  # Sell 2 specified units file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/MQG%20Sell%202019%20May.pdf file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/MQG%20Holding%20Statement%202019%20May.pdf
2019 May 08        BST.ASX     DISPOSALS     18956.30  -19954.000  # Sell BST file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/BST%20Sell%202019%20May.pdf file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/BST%20Holding%20Statement%202019%20May.pdf
2019 May 08        FSI.ASX     DISPOSALS     48300.00  -28000.000  # Sell FSI file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/FSI%20Sell%202019%20May.pdf file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/FSI%20Holding%20Statement%202019%20May.pdf
2019 May 08      DISPOSALS       CIN.ASX     60960.00    2000.000  # Buy Carlton form KSH file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/CIN%20Holding%20Statement%202019%20May.pdf file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/CIN%20Buy%202019%20May.pdf
2019 May 08      DISPOSALS       CIW.ASX     20208.15   44907.000  # Buy Clime Investments for KSH file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/CIW%20Holding%20Statement%202019%20May.pdf file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/CIW%20Buy%202019%20May.pdf
2019 May 08      DISPOSALS       TGG.ASX     67770.00   54000.000  # Buy Templeton Global Growth for KSH file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/TGG%20Holding%20Statement%202019%20May.pdf file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/TGG%20Buy%202019%20May.pdf
2019 May 08      DISPOSALS       CAM.ASX     74316.88   84451.000  # Buy Clime Capital for KSH file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/CAM%20Holding%20Statement%202019%20May.pdf file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/CAM%20Buy%202019%20May.pdf
2019 May 08      DISPOSALS       TLS.ASX     32900.00   10000.000  # Buy Telstra for KSH file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/TLS%20Holding%20Statement%202019%20May.pdf file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/TLS%20Buy%202019%20May.pdf
2019 May 08      DISPOSALS       MLT.ASX    113724.80   25385.000  # Buy Milton for KSH file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/MLT%20Holding%20Statement%202019%20May.pdf file:///Users/me/CloudStation/Projects/Accounts/KSH%20Documents/MLT%20Buy%202019%20May.pdf
2019 May 09     SETTLE.CBA     DISPOSALS    147000.00              # Settle Up
2019 May 09        EREWARD     DISPOSALS     72448.93              # Settle up
2019 May 09   TERM_K13.INT  TERM_K13.CBA      1867.74              # term deposit
```
The documents can be stored on a remote server if a suitable _Document_Protocol_ is defined, e.g.
```
<< Document_Protocol https:// >>
```

[Next](https://github.com/oycar/minus-plus/wiki/More-Minus-Plus-Examples)
