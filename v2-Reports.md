The Reports client runs report queries through OWA Server's REST API: metrics, optionally broken down by dimensions, over a date range, read from a Property's reporting cube. It needs an [[application password|v2-Home#application-passwords]] whose user has the `view_reports` capability on a Profile of the Property.

```php
$sdk = new OwaSdk\sdk( [
    'instance_url' => 'https://owa.example.com/',
    'credentials'  => [ 'app_password' => '...' ],
] );

$reports = $sdk->createReports();
```

## Running a query

```php
$rs = $reports->query( [
    'propertyId'       => '3',
    'metrics'          => [ 'sessions', 'pageViews' ],
    'dimensions'       => [ 'pagePath' ],
    'period'           => 'last_seven_days',
    'dimensionFilters' => [ [ 'dimension' => 'deviceType', 'value' => 'mobile' ] ],
    'metricFilters'    => [ [ 'metric' => 'pageViews', 'operator' => '>=', 'value' => 10 ] ],
    'sort'             => [ [ 'name' => 'pageViews', 'descending' => true ] ],
    'resultsPerPage'   => 10,
] );

foreach ( $rs['resultsRows'] as $row ) {

    echo $row['pagePath']['value'], ' ', $row['pageViews']['formatted_value'], "\n";
}
```

| Param | |
|---|---|
| `metrics` | **Required.** A list of metric names |
| `propertyId` | The Property whose cube is read. Required unless `siteId` is given |
| `siteId` | A Profile's tracking id: only its events are counted. Names the Property when `propertyId` is not given |
| `dimensions` | A list of dimension names |
| `period` | `today` (the default), `yesterday`, `last_seven_days`, `last_28_days`, `this_month`, `last_month` and others, or `date_range` |
| `startDate`, `endDate` | `YYYYMMDD`, both or neither |
| `dimensionFilters`, `metricFilters` | Lists of filters; a row must match all of them |
| `segment` | A list of dimension filters: the sessions or visitors to count |
| `sort` | A list of `[ 'name' => ..., 'descending' => true\|false ]` |
| `compare` | A period to compare with, such as `previous_period` |
| `resultsPerPage`, `page` | 1 to 1,000 rows a page, and the page |

Metric and dimension names, the periods, filter operators and comparisons are on [Reporting API](https://github.com/Open-Web-Analytics/Open-Web-Analytics/wiki/Reporting-API) and [Metrics and Dimensions](https://github.com/Open-Web-Analytics/Open-Web-Analytics/wiki/Metrics-and-Dimensions) in the OWA Server wiki.

## The result set

`query()` returns the result set as an array:

| Key | |
|---|---|
| `aggregates` | The totals over every row: metric name => cell |
| `resultsRows` | The rows of this page, each name => cell. Empty without dimensions |
| `page`, `resultsPerPage`, `more`, `totalRows` | Paging. `more` is `true` when a row exists past this page |
| `query` | The query as it was run. Send it again with another `page` for that page |
| `timePeriod` | The period's dates |
| `compare` | The comparison, when `compare` was given |

A cell is an array of `name`, `value`, `formatted_value`, `label` and `data_type`. The full list of keys is on [REST API](https://github.com/Open-Web-Analytics/Open-Web-Analytics/wiki/REST-API#post-basev2reports) in the OWA Server wiki.

```php
$next = $reports->query( [ 'page' => $rs['page'] + 1 ] + $rs['query'] );
```

## When a query fails

`query()` returns `null`, with the reason in `getLastErrors()`:

```php
$rs = $reports->query( [ 'propertyId' => '3', 'metrics' => [ 'noSuchMetric' ] ] );

print_r( $reports->getLastErrors() );   // [ '"noSuchMetric" cannot be queried here.' ]
```

| `getLastResponse()->status` | |
|---|---|
| 400 | A parameter the route does not take, or a value it does not take |
| 403 | The user has no access to the Property |
| 409 | The Property has no reporting cube yet |
| 422 | A query that cannot be run |
| 503 | The database refused the query or stopped it at the time limit |
