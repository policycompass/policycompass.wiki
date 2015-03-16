### <a name="res_abbrv"></a>Dataset Resource - `/api/v1/datasetmanager/`
Provides endpoints for listing, creating, editing and deleting datasets.
#### Methods
------
**List Datasets**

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


