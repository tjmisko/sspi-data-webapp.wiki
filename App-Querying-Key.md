Once the application is running (you've flask run), this page will guide any queries you hope to make. Below is the "base url" for the app.

*Base URL:*  http://127.0.0.1:5000

## Register / Login
Once you've started the app, you will need to register an account with the SSPI API. This is mostly for internal purposes, so we can see who's collected data and when.
#### Register URL: base URL + /register

If you have already registered, you can login using the URL below:
#### Login URL: base URL + /login

## API
The rest of the URLs and queries detailed below are related to the SSPI API directly. The URL defined below serves as a summary page for the API, with general statistics by database and specific indicator progress.
#### API URL: base URL + /api/v1

## Delete
This page hosts all of our delete capabilities. This allows us to remove duplicates from databases, delete specific databases (by indicator), etc.
#### Delete URL: API URL + /delete

## Collect / Compute
These two functions are core to SSPI data collection and processing. Collect sends a GET request to external data source (like the World Bank) and stores the raw response in the sspi_raw_api_data database. Compute first parses and processes our locally-stored raw data, and then stores cleaned data in the sspi_clean_api_data database. There is one collect and one compute route per indicator.
#### Collect URL: API URL + /collect/<INDICATOR_CODE>
#### Compute URL: API URL + /compute/<INDICATOR_CODE>

## Querying SSPI Databases
This important function allows for inspection of data (in its raw or clean form) in its respective databases.
#### General Database Query URL: API URL + /query/<SSPI_DATABASE>
#### By Indicator: API URL + /query/<SSPI_DATABASE>?IndicatorCode=<INDICATOR_CODE>

## Plotting
After you have confirmed collect and compute are working, you can plot the country scores (by indicator) on the website! Below are the steps for doing so:
#### 1) Prepare the all local data for plotting: API URL + /production/finalize
#### 2) Plot by indicator: base URL + /data/indicator/<INDICATOR_NAME>



