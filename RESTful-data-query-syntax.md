## Query Endpoint

The `/query` endpoint supports the following query string format:

```
/s/{source}|{column}(/f/{filter expression})(/a/{aggregate}|{aggfn})(/cum)({sampling})
```
* `{source}`: the data source name, as configured in you data_cfg.py file, e.g. `basics`
* `{column}`: columns to eventually be returned: one or more column names separated by `&`, e.g. `kw_mean` or `kw_mean&therm_mean`
* `{filter expression}`: The filter expression has the format `(<filter 1>&<filter 2>|<filter 3>)&<filter 4>` where & is a logical AND operation, | is a logical OR operation and `<filter x>` is structured as `{feature name}{operator}{value}` (as in `kw_mean<=1.5` or `zip5'in'[94611,93304]`) where:
    1. `{feature name}` is one of the named features from /query?/s/basics/colInfo
    2. `{operator}` is one of `<`,`>`,`<=`,`>=`,`=`,`'in'`,`'isnull'` and any of these can be logically negated when preceded by a ! (note that means `!'in'` and `!'isnull'`)
    3. `{value}` is a numerical value or string value as appropriate to the column type and operator, except for 'in', where it is a comma separated list of values, enclosed in square brackets, like `[93304,94611]`. Values are never enclosed in quotes.
    The filter groups in parentheses are executed first. Within groups, filters are executed left to right, with all `&` filters executed before their '|' peers. This matches operator precedence in Python and most other languages.
* `{aggregate}`: a column to group by for aggregation functions
* `{aggfn}`: the function used to calculate aggregate values, e.g. `sum`, `mean` or `count`
* `{sampling}`: one or more sampling expressions:
    * `/rand/{n}`: sub-sample *n* rows at random
    * `/thin/{n}`: sub-sample *n* evenly spaced, ordered rows
    * `/head/{n}`: sub-sample *n* rows from the beginning of the data
    * `/tail/{n}`: sub-sample *n* rows from the end of the data
* `/cum`: calculate cumsums for all selected columns of data (the original
values are also returned)
* `/hist/{n}([min:max])`: returns histogram data (see np.histogram) in the form of bin counts and bin boundaries for n bins, with optional min and max range values in bracket [0:10.8]
* `/fmt/csv`: *experimental* flag that can be added to a query to force its return values into a csv formatted file for download, rather than the native json format consumed by the web interface. Note that this will only work with queries that return data in a table format.

### Examples:
1. [↪](http://localhost:8080/query?/s/basics|kw_mean&therm_mean/f/zip5=93304) `/query?/s/basics|kw_mean&therm_mean/f/zip5=93304` all *kw_mean* and *therm_mean* readings for zip code 93304
2. [↪](http://localhost:8080/query?/s/basics|kw_mean/a/zip5|mean) `/query?/s/basics|kw_mean/a/zip5|mean` zip code means of average home power consumption
3. [↪](http://localhost:8080/query?/s/basics|kw_mean/f/kw_mean>1.0&kw_mean<5.0/a/zip5|mean) `/query?/s/basics|kw_mean/f/kw_mean>1.0&kw_mean<5.0/a/zip5|mean` zip code means restricted to homes with average consumption > 1.0 kW and < 5.0 kw
4. [↪](http://localhost:8080/query?/s/basics|kw_mean&therm_mean/a/zip5|mean) `/query?/s/basics|kw_mean&therm_mean/a/zip5|mean` zip code means of both kw and therm consumption
5. [↪](http://localhost:8080/query?/s/basics|kw_mean) `/query?/s/basics|kw_mean` all `kw_mean` readings
6. [↪](http://localhost:8080/query?/s/basics|kw_total/cum/thin/100) `/query?/s/basics|kw_total/cum/thin/100` calculate the cumulative sum of annual total kwh, down sampled to 100 data points
7. [↪](http://localhost:8080/query?/s/basics|kw_total&therm_total/f/therm_total!'isnull'/rnd/100) `/query?/s/basics|kw_total&therm_total/f/therm_total!'isnull'/rnd/100` random sample of 100 rows of total annual kwh electricity and therms of NG, where the therms are not null (suitable for a scatter plot of NG energy vs. electricity energy, probably more interesting if presented as a percentile)
8. [↪](http://localhost:8080/query?/s/basics|kw_total&zip5/f/zip5'in'[94611,93304]) `/query?/s/basics|kw_total&zip5/f/zip5'in'[94611,93304]` all kw_total and zip5 values in the zip codes 94611 and 93304.
9. [↪](http://localhost:8080/query?/s/basics|kw_total&zip5/f/zip5!'in'[94611,93304]) `/query?/s/basics|kw_total&zip5/f/zip5!'in'[94611,93304]` all kw.total and zip5 values NOT in the zip codes 94611 and 93304.
10. [↪](http://localhost:8080/query?/s/basics|kw_mean&zip5/f/(kw_mean>2&zip5'in'[95991,95993])&zip5'in'[95993]) `/query?/s/basics|kw_mean&zip5/f/(kw_mean>2&zip5'in'[95991,95993])&zip5'in'[95993]` kw_mean and zip code for all customers over 2 kW average in zip 95993 (note that the compound filter narrows to a single zip)

## Metadata queries
* The `/colInfo` keyword: To get a complete list of all data columns *configured by `data_cfg.py`* in a data source and some related summary statistics, like min, mean, max, the key word `/colInfo` is used as the only operation following the source, as in [↪](http://localhost:8080/query?/s/basics/colInfo) `http://localhost:8080/query?/s/basics/colInfo`
* The `/colList` keyword: To get a complete list of all the column names in the *raw* data frame associated with the data source, the key word `/colList` is used as the only operation following the source, as in [↪](http://localhost:8080/query?/s/basics/colList) `http://localhost:8080/query?/s/basics/colList`

## Data source info

A call to [↪](http://localhost:8080/query/sources) `/query/sources` will return the list of available data sources. 
The returned object is a map whose keys are the names of the sources and whose values are as follows:

* `public` is a boolean indicating whether the data source is meant to be directly queried and only public sources are returned here.
* `metaData` is a boolean indicating whether the data source has column metaData associated. Note that this is just a check for whether there is a non-empty path to the metaData csv file. It does not guarantee that the file has valid entries.
* `label` is a human readable name for the data source, suitable for display.

## Query parser and POST queries

Any `/query?<etc.>` url can be changed to `/query/parse?<etc.>` to request the parsed query data structure instead of the results. When called with an associated query string in any of the above formats, it returns a json formatted version of the parsed query object. This can be used to get an object version of a query on the client side without duplicating all the parsing logic and is guaranteed to provide the same object as will be used on the server side.

### Examples
1. [↪](http://localhost:8080/query/parse?/s/basics|kw_mean&zip5/f/(kw_mean>2&zip5'in'[95991,95993])&zip5'in'[95993]) `/query/parse?/s/basics|kw_mean&zip5/f/(kw_mean>2&zip5'in'[95991,95993])&zip5'in'[95993]` some compound filter expression parsing.
2. [↪](http://localhost:8080/query/parse?/s/basics|kw_total/cum/thin/100) `/query/parse?/s/basics|kw_total/cum/thin/100` cumulative sum with thinning.
3. [↪](http://localhost:8080/query/parse?/s/basics|kw_total/hist/100[1.1:4.3]/f/kw_mean>1.0) `/query/parse?/s/basics|kw_total/hist/100[1.1:4.3]/f/kw_mean>1.0` histogram with 100 bins and use specified min and max values. 

Posting such a json object back to the server in this format as the POST body to a request for `/query` will run the query in the same way that issuing a GET request using `/query?<query string>` runs the query specified by the query string.