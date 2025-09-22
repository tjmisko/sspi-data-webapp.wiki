# SSPI Incomplete Indicator Data
## Contents and Format
The `sspi_incomplete_indicator_data` collection contains indicator data which failed to be scored because one or more datasets was missing from the `IndicatorCode`-`CountryCode`-`Year` group assembled internally inside of `score_indicator`. Its structure is like that of `sspi_indicator_data` except that documents do not contain scores. Additionally, the intersection of documents in `sspi_indicator_data` and `sspi_incomplete_indicator_data` should be empty.

All `sspi_indicator_data` documents must be *identified* at the `IndicatorCode`, `CountryCode`, `Year` level. Passing a document list to `insert_many` which contains two documents with identical `IndicatorCode`, `CountryCode`, `Year` will result in an error. It typically implies that you have not filtered the data correctly, but there are many possibilities. Go back and examine how a duplicate document made it into your dataflow.

## Required fields
* `IndicatorCode`: An all-caps string identifying the dataset which the document corresponds.  Refer to `./datasets` for metadata and information about datasets and dataset codes.
* `CountryCode`: Recorded as the three letter all caps [ISO-3166-1 alpha-3] country code.  Use the country lookup utility functions to convert any other formats to the standard format. 
* `Year`: Store year variables as integers, not strings.
* `Datasets`: A list containing dataset documents used to compute the score. Handled automatically by `score_indicator`.

## Loading Data
All data in the `sspi_incomplete_indicator_data` database is inserted by a `compute` route. Compute routes can be found in

```
./sspi_flask_app/api/core/sspi/[PILLAR_CODE]/[CATEGORY_CODE]/[INDICATOR_CODE].py
```

files. By convention, they are named `compute_[indicator_code]`.

> **Note**  
> Not all compute routes require an insertion into `sspi_incomplete_indicator_data`. If you have one dataset, no incomplete data, or imputations will not require using the incomplete data, then you may not need to insert documents into this database.

To initiate the compute process after cleaning raw data, call `sspi compute [INDICATOR_CODE]` or navigate to `/api/v1/compute/{INDICATOR_CODE}` in your browser.

*N.B.* By default, running `compute` will delete any indicator data with a matching `IndicatorCode` in `sspi_indicator_data` database in order to remove duplicates. Since raw data is the source of truth, this is not particularly destructive, but it is something to be aware of as you're running the operation.
