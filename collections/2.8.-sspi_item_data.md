# SSPI Item Data
## Contents and Format
The `sspi_item_data` collection contains the scored item data for the SSPI. Items comprise the overall SSPI, the Pillars, the Categories, and the Indicators.

All `sspi_item_data` documents must be *identified* at the `ItemCode`, `CountryCode`, `Year` level. Passing a document list to `insert_many` which contains two documents with identical `IndicatorCode`, `CountryCode`, `Year` will result in an error. It typically implies that you have not filtered the data correctly, but there are many possibilities. Go back and examine how a duplicate document made it into your dataflow.

## Required fields
* `ItemCode`: An all-caps string identifying the dataset which the document corresponds.  Refer to `./datasets` for metadata and information about datasets and dataset codes.
* `CountryCode`: Recorded as the three letter all caps [ISO-3166-1 alpha-3] country code.  Use the country lookup utility functions to convert any other formats to the standard format. 
* `Score`: A floating point number (or integer) recording the score for the indicator.
* `Year`: Store year variables as integers, not strings.
* `Datasets`: A list containing dataset documents used to compute the score. Handled automatically by `score_indicator`.

## Loading Data
All data in the `sspi_item_data` database is inserted by the `finalize` route `finalize_sspi_dynamic_score`, found in

```
./sspi_flask_app/api/core/finalize.py
```

This function can be called using `sspi finalize` or by navigating to `http://127.0.0.1:5000/api/v1/production/finalize`.

*N.B.* By default, running `compute` will delete any indicator data with a matching `ItemCode` in `sspi_item_data` database in order to remove duplicates. Since raw data is the source of truth, this is not particularly destructive, but it is something to be aware of as you're running the operation.
