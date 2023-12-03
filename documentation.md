
#### SSPI Metadata
##### Contents and Format
SSPI Metadata contains all metadata information used in the SSPI.  All documents have an `DocumentType` field, which identifies what the document contains, and a `Metadata` field, which holds the information..  For example, a document containing a list of all IndicatorCodes (useful for programmatically generating drop down menus and such) is given in the code below.

```js
{
	"DocumentType": "IndicatorCodes",
	"Metadata": [
		"BIODIV",
		"REDLST",
		"NITROG",
		...
	]
}
```

The `DocumentType` field contains a string, and `Metadata` field can contain a dictionary (a.k.a. object/document), list, string, integer, or float.

One advantage of MongoDB is its flexibility for storing objects like our metadata, which come in many different shapes and sizes.
##### Loading and Updating Metadata
The `sspi_metadata` database is loaded directly from the sheets at [Fall 2023 - SSPI Indicator Information](https://docs.google.com/spreadsheets/d/1nL0BwtKFvb7SXjPyMlbYCWyGtzQrRXRl_gM05-9ghGI/edit?usp=sharing).  To update the data, download the "IndicatorDetails" and "IntermediateDetails" sheets from Google Sheets as `IndicatorDetails.csv` and `IntermediateDetails.csv`.  Put both downloaded files in the `local` folder of the application.  When the application reboots, it will automatically reload the `sspi_metadata` database from these local files. 

Metadata observations for the SSPI are generated programmatically from the `.csv` files.

*Note: The application will not start without these two files in the local database.*
#### SSPI Bulk Data
##### Contents and Format
All bulk data documents must contain identifying fields for the IndicatorCode, Country, Year level.
* `IndicatorCode`: The six letter all caps string IndicatorCode to which the document corresponds.  Refer to [https://www.sspi.world/methodology] or [Fall 2023 - SSPI Indicator Information](https://docs.google.com/spreadsheets/d/1nL0BwtKFvb7SXjPyMlbYCWyGtzQrRXRl_gM05-9ghGI/edit?usp=sharing) for information if you are unsure about which indicator code to use.
* `CountryCode`: Where possible, identify countries with the three letter all caps [ISO-3166-1 alpha-3] country code. If this code is not used in the source dataset, use the best alternative available in the following precedence order:
	1. If an [M49](https://en.wikipedia.org/wiki/UN_M49) country code is available, store it in a field called `CountryCodeM49`, omitting the `CountryCode` field.
	2. If an [ISO-3166 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code is available, store it in a field called `CountryCodeISO2`, omitting the `CountryCode` field.
	3. If only a country name is available, store it in a field called `CountryName`, omitting the `CountryCode` field.
* `Year`: Store year variables as integers, not strings.  If date information is encoded in string format other than year, store the string as `DateInfo` and omit the `Year` field.
* `IntermediateCode`: An optional variable which identifies the intermediate in the computation of an indicator.  Refer to [https://www.sspi.world/methodology] or [Fall 2023 - SSPI Indicator Information](https://docs.google.com/spreadsheets/d/1nL0BwtKFvb7SXjPyMlbYCWyGtzQrRXRl_gM05-9ghGI/edit?usp=sharing) for details.
In addition to the identifier fields above, all documents must contain two additional fields:
* `Value`: Stores the observation value as an integer or floating point number
* `Units` field which stores a string identifying the units in which `Value` is measured. If we are sourcing it from another published index, record the units as `"Index"`.
##### Example Document
```js
{
	"IndicatorCode": "NITROG",
	"CountryCode": "USA",
	"Year": 2015,
	"Value": 14.61,
	"Units": "Index"
}
```
##### Loading Data
The `sspi_bulk_data` database receives data from the data loading notebooks.  All preprocessing for the bulk data is documented in the relevant data loading notebook.

#### SSPI Raw API Data
##### Contents and Format
By nature, raw data varies quite drastically in format, so the format of these documents is more flexible than others.

**Required fields:**
* `IndicatorCode`: specifies the indicator for which the raw observation was collected.
* `Raw`: a document, list, string, float, int, or other representable format containing the raw results of the API call.  Raw data should be stored in as raw a format as possible for reproducibility reasons.
* `CollectedAt`: a `datetime` object corresponding to the time at which the collect route was called.
* `CollectedBy`: the `username` of the user who ran the collect route.
**Additional fields** may be specified as needed in the processing of raw data, including `IntermediateCode` or other identifiers helpful for processing the raw data.

*Note: for observations that contain long HTML or XML files, it may be necessary to chop up documents into smaller chunks to avoid hitting document size limit in MongoDB.  Be sure to add a field that keeps track of the order of the observations for reassembly in the compute route.*
##### Loading Data
All data in the `sspi_raw_api_data` database is inserted by a `collect` route as the result of a call to a data API.

#### SSPI Clean API Data
##### Contents and Format
All `sspi_clean_api_data` documents must be identified at the IndicatorCode, CountryCode, Year level.
**Required fields:**
* `IndicatorCode`: The six letter all caps string IndicatorCode to which the document corresponds.  Refer to [https://www.sspi.world/methodology] or [Fall 2023 - SSPI Indicator Information](https://docs.google.com/spreadsheets/d/1nL0BwtKFvb7SXjPyMlbYCWyGtzQrRXRl_gM05-9ghGI/edit?usp=sharing) for information if you are unsure about which indicator code to use.
* `CountryCode`: Recorded as the three letter all caps [ISO-3166-1 alpha-3] country code.  Use the country lookup utility functions to convert any other formats to the standard format. 
* `Year`: Store year variables as integers, not strings.  If date information is encoded in string format other than year, store the string as `DateInfo` and omit the `Year` field.
* `Intermediates`: A dictionary of `IntermediateCode`:`Value` pairs identifying all intermediates used in the calculations of the `Value` associated with the document. 
* `Value`: Stores the observation value as an integer or floating point number.
* `Units` field which stores a string identifying the units in which `Value` is measured.
	* If the data are sourced from another published index, record the units as `"Index"`.
	* If the document `Value` is the average or aggregate of several intermediates, report the unit as `"Aggregate"`.
##### Loading data
All data in the `sspi_clean_api_data` database is inserted by a `compute` route, whose data are sourced from `sspi_raw_api_data` or `sspi_bulk_data`.
#### SSPI Imputed Data
All `sspi_imputed_data` documents must be identified at the IndicatorCode, CountryCode, Year level.
**Required fields:**
* `IndicatorCode`: The six letter all caps string IndicatorCode to which the document corresponds.  Refer to [https://www.sspi.world/methodology] or [Fall 2023 - SSPI Indicator Information](https://docs.google.com/spreadsheets/d/1nL0BwtKFvb7SXjPyMlbYCWyGtzQrRXRl_gM05-9ghGI/edit?usp=sharing) for information if you are unsure about which indicator code to use.
* `CountryCode`: Recorded as the three letter all caps [ISO-3166-1 alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) country code.  Use the country lookup utility functions to convert any other formats to the standard format. 
* `Year`: Store year variables as integers, not strings.  If date information is encoded in string format other than year, store the string as `DateInfo` and omit the `Year` field.
* `Units` field which stores a string identifying the units in which `Value` is measured.
	* If the data are sourced from another published index, record the units as `"Index"`.
	* If the document `Value` is the average or aggregate of several intermediates, report the unit as `"Aggregate"`.
 * `ImputationFile`: Records a string containing the name of the imputation notebook used to impute the data file, e.g. `"BIODIV.ipynb"`.
#### SSPI Dynamic Data
All `sspi_dynamic_data` documents must be identified at the IndicatorCode, CountryCode, Year level.
**Required fields:**
* `IndicatorCode`: The six letter all caps string IndicatorCode to which the document corresponds.  Refer to [https://www.sspi.world/methodology] or [Fall 2023 - SSPI Indicator Information](https://docs.google.com/spreadsheets/d/1nL0BwtKFvb7SXjPyMlbYCWyGtzQrRXRl_gM05-9ghGI/edit?usp=sharing) for information if you are unsure about which indicator code to use.
* `CountryCode`: Recorded as the three letter all caps [ISO-3166-1 alpha-3] country code.  Use the country lookup utility functions to convert any other formats to the standard format. 
* `Year`: Store year variables as integers, not strings.  If date information is encoded in string format other than year, store the string as `DateInfo` and omit the `Year` field.
* `Units` field which stores a string identifying the units in which `Value` is measured.
	* If the data are sourced from another published index, record the units as `"Index"`.
	* If the document `Value` is the average or aggregate of several intermediates, report the unit as `"Aggregate"`.
* `Goalposts`: A dictionary containing an `UpperGoalpost`and `LowerGoalpost` field with integers or floats as values.  Inverted goalposts are encoded by setting the `LowerGoalpost` value higher than the `UpperGoalposts`.  See the example below.
```js
{
	"LowerGoalpost": 100,
	"UpperGoalpost": 0
}
```
* `Score`: Contains the score for the indicator as a float, normalized according to the goalposts goalpost.
##### Loading Data
Data is loaded into `sspi_final_data` via a `finalize` route, which draws from the `sspi_clean_api_data` and `sspi_final_data` databases.
## SQLite Database
