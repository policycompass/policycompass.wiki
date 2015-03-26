### <a name="res_abbrv"></a>Dataset Resource - `/api/v1/datasetmanager/`
Provides endpoints for listing, creating, editing and deleting datasets.
#### Methods
------
####List Datasets####

`GET /api/v1/datasetmanager/datasets`

Returns a list of datasets, including pagination. The datasets just include the metadata, not the actual data
and no detailed information about the origin of the data (if applied dataset).

**Request Query Parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
 search | string | Searches for the value in title, keywords, acronym and spatial and returns only matching datasets.  | no
 language | int | Filters the list by a language. (Value is ID from reference pool) | no
 unit | int | Filters the list by an unit. (Value is ID from reference pool) | no
 external_resource | int | Filters the list by an external resource. (Value is ID from reference pool) | no 
 policy_domain | int | Filters the list by a policy domain. (Value is ID from reference pool) | no
 class | int | Filters the list by the class. (Value is ID from reference pool) | no
 property | int | Filters the list by the property. (Value is ID from property service) | no
 time_start | string | Filters the list for datasets which tabular data contains time values higher than the set value. | no
 time_end | string | Filters the list for datasets which tabular data contains time values lower than the set value. | no
time_strict | boolean | If set to `false` the `time_start` and  `time_end` values are not evaluated strict. So if any time value of the time series is higher or lower the dataset will be returned. If set to `true` als time values have to be higher or lower. Default: `true`. | no
time_resolution | string | Filters the list for the set time resolution. Values: year, month, day, quarter. | no
individuals | string | Filters the list by individuals used in the tabular data of a dataset. The individuals are identified by there respective ID. Multiple individuals can be passed as a comma-separated list.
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
			"self": "/api/v1/datasetmanager/dataset/1",
			"id": 1,
			"title": "Gross Domestic Product at Market Prices for Germany and Spain",
			"acronym": "GDP (GER, SPA)",
			"description": "GDP (gross domestic product) is....",
			"keywords": "GDP, Market Price",
			"license": "",
			"version": 1,
			"user_id": 1,
			"dateAddedtoPC": "2014-07-05T16:27:07.168Z",
			"dateModified": "2014-07-05T16:27:07.168Z",
			"is_applied": true,
			"spatial": [
				{
					"id": 1,
					"title": "Spain",
					"class": {
						"id": 1,
						"title": "Country",
					}
				}
			],
			"resource": {
				"resource_url": "http://epp.eurostat.ec.europa.eu/tgm/refreshTableAction.do?tab=table&plugin=1&pcode=tec00001&language=en",
				"resource_issued": "2014-05-28",
				"external_resource": {
					"url": "http://epp.eurostat.ec.europa.eu/",
					"api_url": "http://epp.eurostat.ec.europa.eu/portal/page/portal/sdmx_web_services/getting_started/rest_sdmx_2.1",
					"title": "Eurostat",
					"id": 1
				}
			},
			"unit": {
				"unit_category": {
					 "id": 2,
					 "title": "Mass",
					 "identifier": "mass"
				},
				"id": 6,
				"title": "kg",
				"description": "Kilogram",
				"identifier": "kilogram"
			},
			"language": {
				"code": "en",
				"title": "English",
				"id": 1
			},
			"policy_domains": [
				{
					"description": "Education",
					"title": "Education",
					"id": 1
				},
				{
					"description": "Economy",
					"title": "Economy",
					"id": 2
				}
			],
			"class": {
				"id": 1,
				"name": "Country"
			},
			"dimensions": [
				{
					"class": {
						"id": 2,
						"name": "Gender"
					},
					"individual": {
						"id": 12,
						"name": "Female"
					}
				}	
			],
			"property": {
				"id": 1,
				"title": "Health",
				"description": "Property for health"
			},
			"time": {
				"resolution": "year",
				"start": 2000,
				"end": 2001,
			}
		}

}	
```

####Get a single dataset####

`GET /api/v1/datasetmanager/datasets/{id}`

Returns a single dataset including metadata and tabular data.

**Request Query Parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
individuals | string | Filters the tabular data by the individuals. The individuals are identified by there respective ID. Multiple individuals can be passed as a comma-separated list | no
time_start | string | Filters the tabular data by a start time. All time columns, which are smaller than the value are omitted. The format has to fit the format of the time resolution. | no
time_end | string | Filters the tabular data by a end time. All time columns, which are greater than the value are omitted. The format has to fit the format of the time resolution. | no
time_resolution | string | Try to convert the data into a different time resolution. Values: year, month, day, quarter. Will return an error if not possible | no
unit | int | Try to convert the data into a different unit. Value is ID from reference pool. Will return an error if not possible | no

**Example Requests:**
```
GET /api/v1/datasetmanager/datasets/1?individuals=2,3
GET /api/v1/datasetmanager/datasets/1?time_start=2000&time_end=2010
GET /api/v1/datasetmanager/datasets/1?time_resolution=day
GET /api/v1/datasetmanager/datasets/1?unit=4
```
**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "self": "/api/v1/datasetmanager/dataset/1",
    "id": 1,
    "title": "Gross Domestic Product at Market Prices for Germany and Spain",
    "acronym": "GDP (GER, SPA)",
    "description": "GDP (gross domestic product) is....",
    "keywords": "GDP, Market Price",
    "license": "",
    "version": 1,
    "user_id": 1,
    "dateAddedtoPC": "2014-07-05T16:27:07.168Z",
    "dateModified": "2014-07-05T16:27:07.168Z",
    "is_applied": true,
    "applied_details": {
        "metric": {
            "id": 3,
            "title": "Gross Domestic Product at Market Prices for Germany and Spain",
            "formula": "0.6*nle(__1__)+0.4*ncm(__2__)/__3__"
        },
        "datasets": [
            {
                "variable": "__1__",
                "dataset": 3
            },
            {
                "variable": "__2__",
                "dataset": 5
            }
        ]
    },
    "spatial": [
        {
            "id": 1,
            "title": "Spain",
            "class": {
                "id": 1,
                "title": "Country"
            }
        }
    ],
    "resource": {
        "resource_url": "http://epp.eurostat.ec.europa.eu/tgm/refreshTableAction.do?tab=table&plugin=1&pcode=tec00001&language=en",
        "resource_issued": "2014-05-28",
        "external_resource": {
            "url": "http://epp.eurostat.ec.europa.eu/",
            "api_url": "http://epp.eurostat.ec.europa.eu/portal/page/portal/sdmx_web_services/getting_started/rest_sdmx_2.1",
            "title": "Eurostat",
            "id": 1
        }
    },
    "unit": {
        "unit_category": {
            "id": 2,
            "title": "Mass",
            "identifier": "mass"
        },
        "id": 6,
        "title": "kg",
        "description": "Kilogram",
        "identifier": "kilogram"
    },
    "language": {
        "code": "en",
        "title": "English",
        "id": 1
    },
    "policy_domains": [
        {
            "description": "Education",
            "title": "Education",
            "id": 1
        },
        {
            "description": "Economy",
            "title": "Economy",
            "id": 2
        }
    ],
    "class": {
        "id": 1,
        "name": "Country"
    },
    "dimensions": [
        {
            "class": {
                "id": 2,
                "name": "Gender"
            },
            "individual": {
                "id": 12,
                "name": "Female"
            }
        }
    ],
    "property": {
        "id": 1,
        "title": "Health",
        "description": "Property for health"
    },
    "time": {
        "resolution": "year",
        "start": 2000,
        "end": 2001
    },
    "data": {
        "table": [
            {
                "individual": {
                    "id": 1,
                    "title": "Spain"
                },
                "row": 1,
                "values": {
                    "2000": 2232.3,
                    "2001": 4324.3
                }
            },
            {
                "individual": {
                    "id": 1,
                    "title": "Germany"
                },
                "row": 2,
                "values": {
                    "2000": 3543.6,
                    "2001": 3324.3
                }
            }
        ]
    }
}
```

**Field Overview:**
 * `self` (read-only) - The URL of the dataset
 * `id` (read-only) - Unique Identifier
 * `title` - The title of the dataset
 * `acronym` - The acronym of the dataset
 * `description` - Description of the dataset
 * `keywords` - Keywords used for describing each the dataset
 * `license` (optional) - The license of the dataset
 * `version` (read-only) - The version of the dataset
 * `user_id` (read-only) - The ID of the user that uploaded the dataset
 * `dateAddedtoPC` (read-only) - The datetime the dataset was uploaded
 * `dateModified` (read-only) - The datetime the dataset was modified
 * `is_applied` - Indicates if the dataset was generate from a metric
 * `applied_details` - If applied details about the creation of the dataset, otherwise `null`
  * `metric` - Basic data of the metric which was used for the creation
  * `datasets` - List of variable-dataset associations, linking to the variables of the metric
 * `spatial` (optional) - Geo Location of the dataset - taken from the Individuals resource of the reference pool
 * `resource` (optional) - Source of the data, either an external resource from the reference pool or a custom input
  * `resource_url` (optional) - URL of the original resource of the dataset
  * `resource_issued` (optional) - The date the dataset was issued by the External Resource
  * `external_resource` (optional) - Link to one of the known external resources (Resolved with the Reference Pool)
  * `custom` (optional) - Custom resource name (when `external_resource` is set it will be ignored)
 * `unit` - Unit of the dataset (Resolved with the Reference Pool)
 * `language` - Language of the dataset (Resolved with the Reference Pool)
 * `policy_domains` - List of Policy Domains (Resolved with the Reference Pool)
 * `class` - Class of the dataset (Resolved with the Reference Pool)
 * `dimensions` - List of dimensions associated with the dataset (Resolved with the Reference Pool Individual Resource)
 * `property` - Property of the dataset (Resolved with Property Service)
 * `time` - Time data of the dataset
  * `resolution` - Time resolution - year, day, month, quarter
  * `start` - Start time
  * `end` - End time
 * `data` - The actual tabular raw data of the dataset, includes
  * `table` - A list of row objects
   * `row` - Number of the row
   * `individual` - Individual associated with the row
   * `values` - Dictionary representing the time series by mapping time to value 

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
        "description": "Description",
        "keywords": "Test, Metric",
        "user_id": 1,
        "policy_domains": [1],
        "unit": 6,
        "class": 1,
        "property": 1,
        "dimensions": [5],
        "time": {
            "resolution": "year"
        },
        "data": {
            "table": [
               {
                  "individual": 1,
                  "values": {
                      "2000": 1223,
                      "2001": 2133
                  }
                },
                {
                  "individual": 2,
                  "values": {
                      "2000": 5355,
                      "2001": 4333
                  }
                }
            ]
        }
}
```

**Example Responses:**
```
Status: 201 CREATED
Content-Type: application/json
```
```json

{
    "self": "/api/v1/datasetmanager/dataset/21",
	"id": 21,
	"title": "Test Metric",
    "acronym": "TM",
	"description": "Description",
	"keywords": "Test, Metric",
	"version": 1,
	"user_id": 1,
	"dateAddedtoPC": "2014-07-05T16:27:07.168Z",
    "dateModified": "2014-07-05T16:27:07.168Z",
	"is_applied": false,
	"applied_details": null,

    "unit": {
		"unit_category": {
			 "id": 2,
			 "title": "Mass",
			 "identifier": "mass"
		},
		"id": 6,
		"title": "kg",
		"description": "Kilogram",
		"identifier": "kilogram"
	},
    "language": {
        "code": "en",
        "title": "English",
        "id": 1
    },
    "policy_domains": [
        {
            "description": "Education",
            "title": "Education",
            "id": 1
        }
    ],
	"class": {
		"id": 1,
		"name": "Country"
	},
	"dimensions": [
		{
			"class": {
				"id": 2,
				"name": "Gender"
			},
			"individual": {
				"id": 12,
				"name": "Female"
			}
		}	
	],
	"property": {
		"id": 1,
		"title": "Health",
		"description": "Property for health"
	},
	"time": {
		"resolution": "year",
		"start": 2000,
		"end": 2001,
	},
    "data": {
		"table": [
			{
				"individual" : {
					"id": 1,
					"title": "Spain",
				},
				"row": 1,
				"values": {
					"2000": 1223,
					"2001": 2133	
				}
			},
			{
				"individual" : {
					"id": 2,
					"title": "Germany",
				},
				"row": 1,
				"values": {
					"2000": 5355,
					"2001": 4333	
				}
			}
		]
	}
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