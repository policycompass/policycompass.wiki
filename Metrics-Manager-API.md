### <a name="res_abbrv"></a>Metrics Resource - `/api/v1/metricsmanager/`
Provides endpoints for listing, creating, editing and deleting metrics.
#### Methods
------
####Get a single metric####

`GET /api/v1/metricsmanager/metrics/{id}`

**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "self": "/api/v1/metricsmanager/metric/1",
    "id": 1,
    "title": "Gross Domestic Product at Market Prices for Germany and Spain",
    "creator": 1,
    "dateCreated": "2014-07-05T16:27:07.168Z",
    "indicator": 1,
    "unit":  1,
    "formula": {
       "node": "operation",
       "operator": "+",
       "operands": [
         {
            "node": "operation",
            "operator": "*",
            "operands": [
               { "node": "constant",
                 "value": 0.6
               },
               {
                   "node": "apply",
                   "function": "nle",
                   "arguments": [
                     {
                        "node": "variable",
                        "id": "__1__"
                     }
                   ]
               }
            ]
         },
         {
            ...
         }
    ]
    "variables": {
        "__1__": {
           "type": "indicator",
           "id": 1
        }
        "__2__": {
           "type": "indicator",
           "id": 2
        },
        "__3__": {
           "type": "indicator",
           "id": 3
        }
    }
}
```
**Field Overview:**
 * `self` - The URL of the metric
 * `id` - Unique Identifier
 * `title` - The title of the metric
 * `creator` - The ID of the user that created the metric
 * `dateCreated` - The datetime the metric was uploaded
 * `indicator` - Id of the Indicator of the metric (Resolved with Indicator Service)
 * `formula` - Machine-readable formula of the metric as tree structure, variables encoded
 * `variables` - Links to the properties and metrics which are uses in the metric, identified by the variables
  * `type` - Type of the variable, either `property` or `metric`
  * `id` - Id of the indicator or metric

####Create a metric ####

`POST /api/v1/metricsmanager/metrics`

Returns the created metric or an error message. The payload is a JSON object consisting at least of the fields not marked as optional in the field overview. In the header of the request the `Content-Type` has to be set to `application\json`.`unit`, `properties` and `metrics` are passed as IDs of the respective resource type. (Reference Pool, Property Service, Metrics Manager)

**Example**

```json
{
    "title": "Gross Domestic Product at Market Prices for Germany and Spain",
    "indicator": 1,
    "unit": 1,
    "formula": "0.6*nle(__1__)+0.4*ncm(__2__)/__3__",
    "variables": {
        "__1__": {
            "type": "indicator",
            "id": 2
        },
        "__1__": {
            "type": "indicator",
            "id": 3
        }
        "__1__": {
            "type": "indicator",
            "id": 4
        }
    }
}
```

**Field Overview:**
 * see above
 * `formular` - Human readable formular as text string

####Apply datasets to a metric ####

`POST /api/v1/metricsmanager/metrics/{id}/apply`

Returns the created dataset or an error message. In the header of the request the `Content-Type` has to be set to `application\json`. The variables are identified by their encoded name (e.g. \__{no}__). Sub-properties of included metrics can be identified as sub-variables (e.g. \_\_{no}\_\_.\_\_{no}\_\_).
The dataset are passed as a ID from the Dataset Manager. User needs to be authenticated.

**Example**

```json
{
    "datasets": [
        {
            "variable": "__1__",
            "dataset": 3
        },
        {
            "variable": "__2__",
            "dataset": 5
        },
        {
            "variable": "__3__",
            "dataset": 5
        }
    ]
}
```

####Delete a metric ####

`DELETE /api/v1/metricsmanager/metrics/{id}`

Deletes the metric or returns an error if not possible.

####List validator functions####

`GET /api/v1/metricsmanager/normalizers`

Get the list of support normalization functions.

**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
[
    {
        "name": "Linear bounds normalizers",
        "acronym": "norm",
        "description": "Maps all smaller than the lower bound to zero and all bigger than upper bound to one. In between values are distributed linearly",
        "arguments": [
            {
                "name": "indicator",
                "type": "indicator"
            },
            {
                "name": "lower bound",
                "type": "int"
            },
            {
                "name": "upper bound",
                "type": "int"
            }
        ]
    }
]
```

####Validate a formula####

`GET /api/v1/metricsmanager/formulas/validate?formula=0.5%2Anf%28__1__%29&variables=%7B%22__1__%22%3A+%7B%22type%22%3A+%22indicator%22%2C+%22id%22%3A+2%7D%7D`

Check if the formula given as parameter is syntactically correct and the posted mapping between indicators is semantically sound in context of the formula.

**Parameter overview:**

* `formula` - Formula as defined above (url encoded)
* `variables` - Mapping between variable and indicators (json in url encoded)