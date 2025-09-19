# SSPI Imputed Data
All `sspi_imputed_data` documents must be identified at the `IndicatorCode`, `CountryCode`, `Year` level.

## Contents and Format
**Required fields:**
* `IndicatorCode`: The six letter all caps string IndicatorCode to which the document corresponds.
* `CountryCode`: Recorded as the three letter all caps [ISO-3166-1 alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) country code.  Use the country lookup utility functions to convert any other formats to the standard format. 
* `Year`: Store year variables as integers, not strings.
* `Unit` field which stores a string identifying the units in which `Value` is measured.
	* If the data are sourced from another published index, record the units as `"Index"`.
	* If the document `Value` is the average or aggregate of several intermediates, report the unit as `"Aggregate"`.
* `Imputed`: Must be true for all imputed documents.
* `ImputationMethod`: A string providing a short description of the means by which the imputed data was produced. Examples include `"ForwardExtrapolation"`, `"BackwardExtrapolation"`, `"LinearInterpolation"`, etc.

## Loading Data
All data must be loaded into `sspi_imputed_data` through `/impute` routes defined in `impute_bp`. These routes may load data from `sspi_clean_api_data` or `sspi_incomplete_indicator_data`.

*N.B.* The intersection of data in `sspi_indicator_data` and `sspi_imputed_data` must be empty. Otherwise, scoring the dynamic data will fail!
