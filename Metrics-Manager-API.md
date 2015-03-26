### <a name="res_abbrv"></a>Metrics Resource - `/api/v1/metricsmanager/`
Provides endpoints for listing, creating, editing and deleting metrics.
#### Methods
------
####List Metrics####

`GET /api/v1/metricsmanager/metrics`

Returns a list of metrics, including pagination. The datasets just include the metadata, not the linking of the variables to concrete datasets and metrics.

**Request Query Parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
 unit | int | Filters the list by an unit. (Value is ID from reference pool) | no 
 property | int | Filters the list by the property. (Value is ID from property service) | no
 sort | string | Sorts the list by the value. Can be either: `created_at`, `updated_at` or `title`. A trailing `-` reverses the order. Default: `created_at`. | no
 page | int | Page number to view. Default: `1` | no
 page_size | int | Number of items per page. Default: `10` | no

**Example Request:**

`GET api/v1/metricsmanager/metrics?sort=-title`

**Example Response (Extract):**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "count": 45,
    "next": "?page=2",
    "previous": null,
    "results": [
        {
            "self": "/api/v1/metricsmanager/metric/1",
            "id": 1,
            "title": "Gross Domestic Product at Market Prices for Germany and Spain",
            "acronym": "GDP (GER, SPA)",
            "description": "GDP (gross domestic product) is....",
            "keywords": "GDP, Market Price",
            "version": 1,
            "user_id": 1,
            "dateAddedtoPC": "2014-07-05T16:27:07.168Z",
            "dateModified": "2014-07-05T16:27:07.168Z",
            "unit": {
                "unit_category": {
                    "id": 1,
                    "title": "unitless",
                    "identifier": "mass"
                },
                "id": 6,
                "title": "kg",
                "description": "Kilogram",
                "identifier": "kilogram"
            },
            "property": {
                "id": 1,
                "title": "Health",
                "description": "Property for health"
            },
            "formula": "0.6*nle(__1__)+0.4*ncm(__2__)/__3__",
            "human_formula": "0.6*nle(Life Expectancy)+0.4*ncm(Child Mortality)/GDP"
        }
    ]
}
```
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
    "acronym": "GDP (GER, SPA)",
    "description": "GDP (gross domestic product) is....",
    "keywords": "GDP, Market Price",
    "version": 1,
    "user_id": 1,
    "dateAddedtoPC": "2014-07-05T16:27:07.168Z",
    "dateModified": "2014-07-05T16:27:07.168Z",
    "unit": {
        "unit_category": {
            "id": 1,
            "title": "unitless",
            "identifier": "mass"
        },
        "id": 6,
        "title": "kg",
        "description": "Kilogram",
        "identifier": "kilogram"
    },
    "property": {
        "id": 1,
        "title": "Health",
        "description": "Property for health"
    },
    "formula": "0.6*nle(__1__)+0.4*ncm(__2__)/__3__",
    "human_formula": "0.6*nle(Life Expectancy)+0.4*ncm(Child Mortality)/GDP",
    "variables": {
        "__1__": {
            "type": "property",
            "value": {
                "id": 2,
                "title": "Life Expectancy",
                "description": "Property for Life Expectancyh"
            }
        },
        "__2__": {
            "type": "property",
            "value": {
                "id": 3,
                "title": "Child Mortality",
                "description": "Property for Life Expectancyh"
            }
        },
        "__3__": {
            "type": "metric",
            "value": {
                "id": 45,
                "title": "GDP"
            }
        }
    }
}
```
**Field Overview:**
 * `self` (read-only) - The URL of the metric
 * `id` (read-only) - Unique Identifier
 * `title` - The title of the metric
 * `acronym` - The acronym of the metric
 * `description` - Description of the metric
 * `keywords` - Keywords used for describing each the metric
 * `version` (read-only) - The version of the metric
 * `user_id` (read-only) - The ID of the user that created the metric
 * `dateAddedtoPC` (read-only) - The datetime the metric was uploaded
 * `dateModified` (read-only) - The datetime the metric was modified
 * `unit` - Unit of the metric (Resolved with the Reference Pool)
 * `property` - Property of the metric (Resolved with Property Service)
 * `formula` - Machine-readable formula of the metric, variables are encoded
 * `human_formula` (read-only) - Human-readable formula of the metric
 * `variables` - Links to the properties and metrics which are uses in the metric, identified by the variables
  * `{variable}` - Encoded variable, format: \_\_{no}__
    * `type` - Type of the variable, either `property` or `metric`
    * `value` - Value of the variable

####Create a metric ####

`POST /api/v1/metricsmanager/metrics`

Returns the created metric or an error message. The payload is a JSON object consisting at least of the fields not marked as optional in the field overview. In the header of the request the `Content-Type` has to be set to `application\json`.`unit`, `properties` and `metrics` are passed as IDs of the respective resource type. (Reference Pool, Property Service, Metrics Manager)

**Example**

```json
{
    "title": "Gross Domestic Product at Market Prices for Germany and Spain",
    "acronym": "GDP (GER, SPA)",
    "description": "GDP (gross domestic product) is....",
    "keywords": "GDP, Market Price",
    "user_id": 1,
    "unit": 6,
    "property": 1,
    "formula": "0.6*nle(__1__)+0.4",
    "variables": {
        "__1__": {
            "type": "property",
            "value": 2
        }
    }
}
```

####Apply datasets to a metric ####

`POST /api/v1/metricsmanager/metrics/{id}/apply`

Returns the created dataset or an error message. In the header of the request the `Content-Type` has to be set to `application\json`. The variables are identified by their encoded name (e.g. \__{no}__). Sub-properties of included metrics can be identified as sub-variables (e.g. \_\_{no}\_\_.\_\_{no}\_\_).
The dataset are passed as a ID from the Dataset Manager.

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
            "variable": "__2__.__1__",
            "dataset": 5
        }
    ]
}
```

####Update a metric ####

`PUT /api/v1/metricsmanager/metrics/{id}`

Returns the updated metric or an error message. The payload is a JSON object as used for creating a dataset. 

####Delete a metric ####

`DELETE /api/v1/metricsmanager/metrics/{id}`

Deletes the metric or returns an error if not possible.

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