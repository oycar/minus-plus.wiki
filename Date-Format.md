# Date Format

Dates are specified in _Minus Plus_ using a variety of formats, including the _ISO-8601_ format of _YYYY-MM-DD_ where _YYYY_ is a four
digit year number, __MM__ a two digit month number, and __DD__ a two digit day number. Other formats which can be determined unambiguously can
also be used; some of which are:

* **YYYY-MM-DD**  _(ISO-8601)_, e.g. _2018-06-01_.
* **YYYY-Month-DD** _2018-June-01_
* **YYYY-Mon-DD** _2018-Jun-01_ (a three letter abbreviation for the month which may or may not be capitalized)
* **Mon-DD-YYYY** _Jun-01-2018_
* **DD-Mon-YYYY** _01-Jun-2018_  (_YYYY_ must be greater than 31)
* **DD-MM-YYYY** _01-06-2018_  

Two digit year numbers can be used when unambiguous to mean dates in the third millenium; but not reliably for the _YY-MM-DD_
or _YY-Mon-DD_ formats since if _YY < 32_ then it is impossible to distinguish the year number from the day number.  

* **YY-MM-DD**  _18-06-01_.
* **Mon-DD-YY** _Jun-01-18_

The date format can be separated by spaces or forward slashes _/_ but when spaces are used the date must be enclosed in
double quotes, eg

* **"YYYY Mon DD"** _"2018 Jun 01"_
