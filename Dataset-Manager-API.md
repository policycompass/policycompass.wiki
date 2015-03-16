### <a name="res_abbrv"></a>Dataset Resource - `/api/v1/datasetmanager/`
Provides endpoints for listing, creating, editing and deleting datasets.
#### Methods
------
####List Datasets####

`GET /api/v1/datasetmanager/datasets`

Returns a list of datasets, including pagination. The datasets just include the metadata, not the actual data.

**Request Query Parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
 search | string | Searches for the value in title, keywords, acronym and spatial and returns only matching datasets.  | no
 language | int | Filters the list by a language. (Value is ID from reference pool) | no
 unit | int | Filters the list by an unit. (Value is ID from reference pool) | no
 external_resource | int | Filters the list by an external resource. (Value is ID from reference pool) | no 
 policy_domain | int | Filters the list by a policy domain. (Value is ID from reference pool) | no
 sort | string | Sorts the list by the value. Can be either: `created_at`, `updated_at` or `title`. A trailing `-` reverses the order. Default: `created_at`. | no
 page | int | Page number to view. Default: `1` | no
 page_size | int | Number of items per page. Default: `10` | no

**Example Request:**

`GET /api/v1/datasetmanager/datasets?languages=1&sort=-title`

**Example Response (Extract):**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "count": 51,
    "next": "?page=2",
    "previous": null,
    "results": [
        {
            "self": "/api/v1/metricsmanager/metrics/8",
            "spatial": "Europe",
            "resource_url": "http://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=env_air_emis&lang=en",
            "unit": {
                "description": "Tonnes",
                "title": "Tonnes",
                "unit_category": {
                    "title": "Mass",
                    "id": 2
                },
                "id": 13
            },
            "language": {
                "code": "en",
                "title": "English",
                "id": 1
            },
            "external_resource": {
                "url": "http://epp.eurostat.ec.europa.eu/",
                "api_url": "http://epp.eurostat.ec.europa.eu/portal/page/portal/sdmx_web_services/getting_started/rest_sdmx_2.1",
                "title": "Eurostat",
                "id": 1
            },
            "resource_issued": "2014-09-18",
            "issued": "2014-09-17T23:33:55.678Z",
            "modified": "2014-09-17T23:33:55.678Z",
            "policy_domains": [
                {
                    "description": "Environment",
                    "title": "Environment",
                    "id": 8
                }
            ],
            "id": 8,
            "title": "Air pollution emissions for the national territory",
            "acronym": "env_air_emis",
            "description": "Air pollution is the introduction of particulates, biological molecules, or other harmful materials into the Earth's atmosphere, possibly causing disease, death to humans, damage to other living organisms such as food crops, or the natural or built environment. The metric shows the total sectors of emissions for the national territory (sulphur oxides). The measure of unit is in tonnes.",
            "keywords": "pollution,emissions",
            "publisher": "Eurostat",
            "license": "Eurostat License",
            "user_id": 1,
            "formula": "1",
            "version": 1
        },
```

####Get a single dataset####

`GET /api/v1/datasetmanager/datasets/{id}`

Returns a single dataset including metadata and tabular data.

**Request Query Parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
 sort | string | Sorts the tabular data by any given column (except `row`). A trailing `-` reverses the order. Multiple sorting can be separated by comma. Default: Order as inserted.  | no
 {column} | string | Filters the tabular data by the given value for the given column name. Multiple filters are possible. Tip: The field `ranges` gives you all possible values of the extra columns. | no

**Example Requests:**
```
GET /api/v1/datasetmanager/datasets/1?sort=-value
GET /api/v1/datasetmanager/datasets/1?sort=Country,from
GET /api/v1/datasetmanager/datasets/1?Country=Germany&value=23900.0
GET /api/v1/datasetmanager/datasets/1?from=2003-01-01
```
**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json

{
    "spatial": "Germany, Spain",
    "resourceurl": "http://epp.eurostat.ec.europa.eu/tgm/refreshTableAction.do?tab=table&plugin=1&pcode=tec00001&language=en",
    "unit": {
        "title": "Million Euro",
        "id": 10,
        "unitcategory": {
            "title": "Currency",
            "id": 4
        },
        "description": "Million Euro"
    },
    "language": {
        "code": "en",
        "title": "English",
        "id": 1
    },
    "externalresource": {
        "url": "http://epp.eurostat.ec.europa.eu/",
        "title": "Eurostat",
        "id": 1,
        "apiurl": "http://epp.eurostat.ec.europa.eu/portal/page/portal/sdmx_web_services/getting_started/rest_sdmx_2.1"
    },
    "resourceissued": "2014-05-28",
    "issued": "2014-07-05T16:27:07.168Z",
    "modified": "2014-08-11T15:47:21.865Z",
    "policydomains": [
        {
            "title": "Culture",
            "id": 6,
            "description": "Culture"
        }
    ],
    "data": {
        "table": [
            {
                "from": "2003-01-01",
                "State": "Germany",
                "row": 1,
                "value": 23900.0,
                "to": "2003-12-31"
            },
            {
                "from": "2004-01-01",
                "State": "Germany",
                "row": 2,
                "value": 25000.0,
                "to": "2004-12-31"
            }
        ],
        "extracolumns": [
            "State"
        ]
        "ranges": {
            "Country": [
                "Germany"
            ]
        }
    },
    "id": 1,
    "title": "Gross Domestic Product at Market Prices for Germany and Spain",
    "acronym": "GDP (GER, SPA)",
    "description": "GDP (gross domestic product) is an indicator for a nation\u00b4s economic situation. It reflects the total value of all goods and services produced less the value of goods and services used for intermediate consumption in their production. Expressing GDP in PPS (purchasing power standards) eliminates differences in price levels between countries, and calculations on a per head basis allows for the comparison of economies significantly different in absolute size. (Source: Eurostat)",
    "keywords": "GDP, Market Price",
    "publisher": "Eurostat",
    "license": "",
    "userid": 1,
    "version": 6,
    "formula": "1"
}
```

**Field Overview:**

 * `title` - The title of the metric 
 * `acronym` - The acronym of the metric 
 * `description` - Description of the metric 
 * `keywords` - Keywords used for describing each the metric 
 * `user_id` - The ID of the User that uploaded the Metric 
 * `formula` - The calculation formula of a metric. If formula is 1, then this is not a composite metric 
 * `unit` - Unit of the metric (Resolved with the Reference Pool)
 * `language` - Language of the metric (Resolved with the Reference Pool)
 * `policy_domains` - List of Policy Domains (Resolved with the Reference Pool)
 * `spatial` (optional) - Geo Location of the metric
 * `license` (optional) - The License of the Metric 
 * `external_resource` (optional) - Link to one of the known external resources (Resolved with the Reference Pool)
 * `resource_url` (optional) - URL of the original resource of the metric
 * `resource_issued` (optional) - The Date the metric was issued by the External Resource
 * `publisher` (optional) - The original publisher providing the metric 
 * `issued` (read-only) - The datetime the metric was uploaded
 * `modified` (read-only) - The datetime the metric was modified
 * `id` (read-only) - Unique Identifier
 * `version` (read-only) - The Version of the metric
 * `self` (read-only) - URL to the metrics detail view
 * `data` - The actual tabular raw data of the metric, includes
  * `table` - A list of row objects
  * `extra_columns` - A list of additional columns, appearing in the table data
  * `ranges` - For each extra column a list of values which occur in the table

####Create a dataset ####

`POST /api/v1/datasetmanager/datasets`

Returns the created dataset or an error message. The payload is a JSON object consisting at least of the fields not marked as optional in the field overview. In the header of the request the `Content-Type` has to be set to `application\json`.

**Example**

```json
{
        "unit": 1,
        "language": 1,
        "title": "Test Metric",
        "acronym": "TM",
        "description": "Description)",
        "keywords": "Test, Metric",
        "user_id": 1,
        "formula": "1",
        "policy_domains": [1],
        "data": {
            "date_format": 2,
            "extra_columns":[
            ],
            "table": [
               {
                "to": "2003-12-31",
                "value": 23900.0,
                "from": "2003-01-01"
                },
                {
                "to": "2004-12-31",
                "value": 25000.0,
                "from": "2004-01-01"
                }
            ]
        }
}
```
Note: The `data` field supports an additional field when creating a dataset. `date_format` refers to the Reference Pool and determines the format of the date in the `from` and `to` fields.

**Example Responses:**
```
Status: 201 CREATED
Content-Type: application/json
```
```json
{
    "self": "/api/v1/metricsmanager/metrics/61",
    "spatial": "",
    "resource_url": "",
    "unit": {
        "detail": "Not found"
    },
    "language": {
        "code": "en",
        "title": "English",
        "id": 1
    },
    "external_resource": null,
    "resource_issued": null,
    "issued": "2015-03-16T14:32:21.564Z",
    "modified": "2015-03-16T14:32:21.564Z",
    "policy_domains": [
        {
            "description": "Education",
            "title": "Education",
            "id": 1
        }
    ],
    "data": {
        "extra_columns": [],
        "ranges": {},
        "table": [
            {
                "row": 1,
                "from": "2003-01-01",
                "to": "2003-12-31",
                "value": "23900.0"
            },
            {
                "row": 2,
                "from": "2004-01-01",
                "to": "2004-12-31",
                "value": "25000.0"
            }
        ]
    },
    "id": 61,
    "title": "Test Metric",
    "acronym": "TM",
    "description": "Description)",
    "keywords": "Test, Metric",
    "publisher": "",
    "license": "",
    "user_id": 1,
    "formula": "1",
    "version": 1
}
```
```
Status: 400 BAD REQUEST
Content-Type: application/json
```
```json
{
    "title": [
        "Metric with this Title already exists."
    ],
    "acronym": [
        "Metric with this Acronym already exists."
    ]
}
```


####Update a dataset ####

`PUT /api/v1/datasetmanager/datasets/{id}`

Returns the updated dataset or an error message. The payload is a JSON object as used for creating a dataset. 

####Delete a dataset####

`DELETE /api/v1/datasetmanager/datasets/{id}`

Deletes the dataset or returns an error if not possible.

**Example Responses:**
```
Status: 404 NOT FOUND
Content-Type: application/json
```
```json
{
    "detail": "Not found"
}
```
```
Status: 204 NO CONTENT
Content-Type: application/json
```
####Convert a Spreadsheet file to a JSON table####

This endpoint takes a file, either a CSV, XLS or XLSX file and converts it into a JSON representation. 

`POST /api/v1/datasetmanager/datasets/converter`

The `Content-Type` needs to be set to `multipart/form-data` and the key of the file has to be named `file`.

**Example Responses:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "filename": "Test3.xlsx",
    "filesize": 11173,
    "result": [
        [
            "2013-01-01",
            "2014-01-01",
            "33.0",
            "Germany",
            "25.0"
        ],
        [
            "2014-01-01",
            "2015-01-01",
            "66.0",
            "Germany",
            "35.0"
        ]
    ]
}
```
```
Status: 400 BAD REQUEST
Content-Type: application/json
```
```json
{
    "error": "No Form field 'file'"
}
```
####List extra column categories####

`GET /api/v1/datasetmanager/datasets/extra_categories`

Returns a list of extra column categories.

**Example Response (Extract):**
```
Status: 200 OK
Content-Type: application/json
```
```json
[
    {
        "id": 1,
        "title": "Country",
        "description": "Country"
    },
    {
        "id": 2,
        "title": "Age Class",
        "description": "Age Class"
    },
```

####Get single extra column category####

`GET /api/v1/datasetmanager/datasets/extra_categories/{id}`

Returns a single extra column category.

**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "id": 1,
    "title": "Country",
    "description": "Country"
}
```