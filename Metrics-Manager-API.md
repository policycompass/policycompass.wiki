### <a name="res_abbrv"></a>Dataset Resource - `/api/v1/metricsmanager/`
Provides endpoints for listing, creating, editing and deleting metrics.
#### Methods
------
####Get a single metric####

`GET /api/v1/metricsmanager/metric/{id}`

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
			 "title": "Mass",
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
	"variables": {
		"properties": {
			"__1__": {
				"id": 2,
				"title": "Life Expectancy",
				"description": "Property for Life Expectancyh"
			},
			"__2__": {
				"id": 3,
				"title": "Child Mortality",
				"description": "Property for Life Expectancyh"
			}
		},
		"metrics": {
			"__3__": {
				"id": 45,
				"title": "GDP"
			}
		}
	}
}
```