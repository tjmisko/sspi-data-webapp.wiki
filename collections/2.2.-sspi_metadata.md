## SSPI Metadata

### Database Methods
The `sspi_metadata` Database Wrapper object comes equipped with many useful methods. For example:
- `sspi_metadata.indicator_codes()` returns a list of all the indicator codes available in the database
- `sspi_metadata.get_indicator_detail("BIODIV")` returns the Indicator Detail object (a dictionary with information like the name, description, which category and pillar it's in, etc.) for the indicator BIODIV. 
- `sspi_metadata.get_goalposts("DEFRST")`: Returns the goalposts for the indicator "DEFRST" as a two element tuple `(lg, ug)`, which are the minimum and maximum values used for normalization.
- `sspi_metadata.get_item_detail("ECO")`: Returns the details of a specific item identified by its code, in this case the Ecosystem Category. Works for anything from the overall SSPI (ItemCode is `"SSPI"`) through the pillars, categories, indicators, and intermediates. Useful for wrting flexible functions which work for all sorts of different kinds of data.
- `sspi_metadata.country_group("SSPI49")`: Retrieves the list of country codes that belong to the `"SSPI49"` country group.
- `sspi_metadata.country_groups()`: Returns the list of all available country groups.
- `sspi_metadata.get_country_groups("USA")`: Returns the list of country group codes to which `"USA"` specific country belongs.

For more useful functions, refer to the class definition at `./sspi_flask_app/models/database/sspi_metadata.py`.

### Contents and Format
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

The `DocumentType` field contains a string, and `Metadata` field can contain a dictionary, list, string, integer, or float.

One advantage of MongoDB is its flexibility for storing objects like our metadata, which come in many different shapes and sizes.

### Loading and Updating Metadata
The metadata for the SSPI is generated from several sources. When the `load()` method of the `sspi_metadata` wrapper gets called, data gets processed from the YAML frontmatter contained in the `methodology` and `datasets` directories. These generate most of the metadata, including, most importantly, the structure of the SSPI and the available underlying datasets. 

In order to change the structure of the SSPI (add a policy indicator, move an indicator to a different category, etc.), you must update the metadata to reflect the new intended structure. Then you must delete the old metadata and reload it (`sspi metadata reload` does exactly that in one step).
