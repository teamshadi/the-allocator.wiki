When adding a new account to the allocator, it is possible to link part of an account's information from an external source. 

# Configure
To configure this, enter the URL of your endpoint in the _EADS url_ text-box in the _Back-End_ tab.

# Usage
To use it:
* click on the _Accounts_ tab
* click on _Add account_
* select the checkbox _From EADS_ (or _From [EADS name])
* type in the ID of your account
* If the _EADS list of valid IDs_ is configured, you would see a list of possible IDs matching what you are typing in the _Account ID_ text box
* If the _Account ID_ you entered is valid, _The Allocator_ starts filling the parts of the account information from the EADS
* You'd be left with entering the initial investment of the account, and the strategy to which you wish to assign this account

# Endpoint POST data input
The endpoint for the EADS should accept a _POST_ with data fields:
* _type_: can be one of: _accountsAndBrokersRms, nav, portfolios, securities, accounts_
* _cid_: required if _type=accountsAndBrokersRms_. This is the account ID entered.
* _sec_: required if _type=securities_. It is an array of security IDs for which ISINs need to be retrieved
* _base_: required if _type in (accountsAndBrokersRms,nav,portfolios,securities,accounts)_. Can be one of: Lebanon, Dubai
* _cid(underscore)_: required if _type in (nav,portfolios)_
* _format_: required if _type in (nav,portfolios)_. Can only be "json". This is really only needed if your _nav_ and _portfolios_ endpoints can return their results in a format other than json
* _dd_: required if _type=nav_. This is the date for the NAV of the account is retrieved. _The Allocator_ passes either the previous end-of-month date or the previous end-of-year date. For the current NAV, this field is skipped.
* _prefix_: required if _type=accounts_. This is a prefix to use to list all accounts that start with it.

Here is a table showing which fields are required for which _type_

field \ type   | accountsAndBrokersRms | nav | portfolios | securities | accounts
-------------- | --------------------- | --- | ---------- | ---------- | --------
cid            |        x              |     |            |            |           
sec            |                       |     |            |      x     |            
base           |        x              |  x  |     x      |      x     |     x      
cid(underscore)|                       |  x  |     x      |            |            
format         |                       |  x  |     x      |            |            
dd             |                       |  x  |            |            |            
prefix         |                       |     |            |            |     x       

# End-point json output
It should return json of the following formats depending on the _type_ post above

## If type=accountsAndBrokersRms
* root
    * account ID
        * entity: Name of account holder
        * CLI_OPEN_DATE: Account opening date
        * rm: Name of relationship manager

## If type=nav
* root
    * account ID
        * nav: Value of account NAV in USD. If _dd_ was passed, then this NAV corresponds to that date, otherwise, it should correspond to the current date
        * cash: Only used when _dd_ is skipped, i.e. getting the cash for the current date

## If type=portfolios
* array (key unspecific)
    * OPE_TIT_COD: security unique identifier
    * qty: quantity held
    * avgCost: average cost
    * TIT_NOM: security name
    * aid1: security class
    * CRS_DAT: security price date, format YYYY/MM/DD
    * CRS_TIT: security price
    * acur: currency, e.g. EURO, EUR, USD, LBP
    * CRS_DEV_SYS: currency conversion rate (multiplicative)

## If type=securities
* array (key unspecific)
    * TIT_COD: security unique identifier, should match with the OPE_TIT_COD from type=portfolios
    * TIT_ID: ID to use with the external price data source

## If type=accounts
* root
    * random ID
        * Account ID
