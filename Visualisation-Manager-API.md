### <a name="res_abbrv"></a>Visualisation Resource -  /api/v1/visualizationsmanager/
Description - This API enable users to list/create/update/delete visualisations 
#### Methods
------
<a name="all_visualisations_get"></a> List all Visualisations (GET)

/api/v1/visualizationsmanager/visualizations

This method returns the list of visualisations

**Example request URI(s):**

    http://poco/api/v1/visualizationsmanager/visualizations?search=test&sort=title&page_size=1&page=2

**Request query parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
 search | string | Searches in title, keywords | -
 sort | string | Order by date_created (issued), date_modified (modified) or title. A '-' reverses the order |-
 page_size | int | Max number of items per page, by default page_size = 10 |-
 page | int | Number of page, by default 1 |-


**Available response representations:**
* 200 application/json (content)

    _Example_
```json
{
    "count": 3,
    "next": "?page=2",
    "previous": null,
    "results": [{
        "self": "/api/v1/visualizationsmanager/visualizations/1",
        "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000037/",
        "language": {
            "title": "English",
            "id": 1,
            "code": "en"
        },
        "date_created": "2014-05-02T22:00:00Z",
        "date_modified": "2015-05-02T22:00:00Z",
        "visualization_type_id": 1,
        "policy_domains": [7],
        "status_flag_id": 0,
        "historical_events_in_visualization": [],
        "datasets_in_visualization": [{
            "scale": 2.0,
            "unit": "custom",
            "visualization": 1,
            "id": 98,
            "dataset_id": 36,
            "visualization_query": "Individual:253,Colors:#44572b"
        }],
        "id": 1,
        "title": "mapa b Test visualization",
        "description": "This is a first test .",
        "keywords": "test demo",
        "publisher": "1",
        "user_id": 1,
        "filter_configuration": "graphSelected=graph_line,showLegend=true,showLines=true,showAreas=false,showPoints=true,showLabels=true,showGrid=true,showYAxes=false,showZoom=false,showMovement=false",
        "is_draft": false,
        "derived_from_id": null
    }, {
        "self": "/api/v1/visualizationsmanager/visualizations/16",
        "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000037/",
        "language": {
            "title": "English",
            "id": 1,
            "code": "en"
        },
        "date_created": "2014-10-29T16:08:53.867Z",
        "date_modified": "2015-10-29T16:08:53.867Z",
        "visualization_type_id": 1,
        "policy_domains": [6],
        "status_flag_id": 0,
        "historical_events_in_visualization": [{
            "color": "#400e0e",
            "visualization": 16,
            "description": "Flood incident in Belgium.General Flood disaster in All country, especially Wallonia, Brussels and Oriental Flanders, 2010. 3 people killed. 690 people affected. 183372,42 damage  (millions EUR).",
            "id": 28,
            "historical_event_id": 59
        }],
        "datasets_in_visualization": [{
            "scale": null,
            "unit": null,
            "visualization": 16,
            "id": 106,
            "dataset_id": 24,
            "visualization_query": "Individual:253,Colors:#44572b"
        }],
        "id": 16,
        "title": "test 2",
        "description": "test 2",
        "keywords": "test 2",
        "publisher": "",
        "user_id": 1,
        "filter_configuration": "graphSelected=graph_line,showLegend=true,showLines=true,showAreas=true,showPoints=true,showLabels=true,showGrid=true,showYAxes=true,showZoom=true,showMovement=true",
        "is_draft": false,
        "derived_from_id": null
    }]
}
```

------
<a name="one_visualisation_get"></a> Get one Visualisation (GET)

/api/v1/visualizationsmanager/visualizations/{pk}

This method returns the content of one visualisation by id

**Example request URI(s):**

    http://poco/api/v1/visualizationsmanager/visualizations/23

**Request query parameters:**

 none

**Available response representations:**
* 200 application/json (content)

    _Example_

```json
{
    "self": "/api/v1/visualizationsmanager/visualizations/16",
    "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000037/",
    "language": {
        "title": "English",
        "id": 1,
        "code": "en"
    },
    "date_created": "2014-10-29T16:08:53.867Z",
    "date_modified": "2015-10-29T16:08:53.867Z",
    "visualization_type_id": 1,
    "policy_domains": [7],
    "status_flag_id": 0,
    "historical_events_in_visualization": [{
        "color": "#400e0e",
        "visualization": 16,
        "description": "Flood incident in Belgium.General Flood disaster in All country, especially Wallonia, Brussels and Oriental Flanders, 2010. 3 people killed. 690 people affected. 183372,42 damage  (millions EUR).",
        "id": 28,
        "historical_event_id": 59
    }],
    "datasets_in_visualization": [{
        "scale": null,
        "unit": null,
        "visualization": 16,
        "id": 106,
        "dataset_id": 24,
        "visualization_query": ""
    }],
    "id": 16,
    "title": "test 2",
    "description": "test 2",
    "keywords": "test 2",
    "publisher": "",
    "user_id": 1,
    "filter_configuration": "graphSelected=graph_line,showLegend=true,showLines=true,showAreas=true,showPoints=true,showLabels=true,showGrid=true,showYAxes=true,showZoom=true,showMovement=true",
    "is_draft": false,
    "derived_from_id": null
}
```

**Field Overview:**
* title - The title of the visualisation
* description - Description of the visualisation
* keywords - Keywords used for describing each visualisation
* user_id - The ID of the User that uploaded the visualisation
* language - Language of the visualisation (Resolved with the Reference Pool)
* self (read-only) - URL to the visualisation detail view
* id (read-only) - Unique Identifier
* filter_configuration - Informatio ablou how the visualisation is configured
* historicaleventsin_visualization (optional) - List of the related events
* datasetsinvisualization - List of the related datasets
* is_draft - it's to inform other users that the author is still working on it
* derived_from_id - it's to the id of the original visualisation in case a user copies it

------
<a name="create_visualisation_post"></a> Create a Visualisation (POST)

/api/v1/visualizationsmanager/visualizations

This method create a visualisation. Return: The newly created visualisation or an error

**Example request URI(s):**

    http://poco/api/v1/visualizationsmanager/visualizations

**Data:**

The visualisation as JSON (Language, related datasetss and related events are IDs)

```json
{
    "title": "test",
    "description": "test",
    "keywords": "test",
    "language": "2",
    "user_id": 1,
    "visualization_type_id": 1,
    "status_flag_id": 0,
    "filter_configuration": "graphSelected=graph_line,showLegend=true,showLines=true,showAreas=true,showPoints=true,showLabels=true,showGrid=true,showYAxes=true,showZoom=true,showMovement=true",
    "historical_events_in_visualization": [],
    "datasets_in_visualization": [{
        "scale": null,
        "unit": null,
        "dataset": 40,
        "visualization_query": ""
    }],
    "imageurl": "blob:http%3A//localhost%3A9000/165fc1ba-7fe2-4235-966f-0cfe8b55ba8c",
    "is_draft": false,
    "derived_from_id": null
}
```

**Available response representations:**
* 200 application/json (content)

```json
{
    "self": "/api/v1/visualizationsmanager/visualizations/44",
    "language": {
        "code": "de",
        "id": 2,
        "title": "German"
    },
    "date_created": "2015-02-27T12:51:47.979Z",
    "visualization_type_id": 1,
    "status_flag_id": 0,
    "historical_events_in_visualization": [],
    "datasets_in_visualization": [{
        "detail": "Not found"
    }],
    "id": 44,
    "title": "test",
    "description": "test",
    "keywords": "test",
    "publisher": "",
    "user_id": 1,
    "filter_configuration": "graphSelected=graph_line,showLegend=true,showLines=true,showAreas=true,showPoints=true,showLabels=true,showGrid=true,showYAxes=true,showZoom=true,showMovement=true",
    "is_draft": false,
    "derived_from_id": null
}
```

------
<a name="update_visualisation_put"></a> Update a Visualisation (PUT)

/api/v1/visualizationsmanager/visualizations/{pk}

This method update a visualisation by their id. Return: The updated visualisation or an error

**Example request URI(s):**

    http://poco/api/v1/visualizationsmanager/visualizations

**Data:**

The visualisation as JSON (Language, related datasets and related events are IDs)

```json
{
    "self": "/api/v1/visualizationsmanager/visualizations/43",
    "language": 3,
    "date_created": "2015-02-27T12:37:03.678Z",
    "visualization_type_id": 1,
    "status_flag_id": 0,
    "historical_events_in_visualization": [{
        "historical_event": 694,
        "description": "Arab Spring and the Libyan Civil War: The United Nations Security Council votes 10-0 to create a no-fly zone over Libya in response to allegations of ",
        "color": "#ac1212"
    }],
    "datasets_in_visualization": [{
        "dataset":14,
        "visualization_query":"Individual:253,Colors:#44572b",
        "scale":2,
        "unit":"custom"
    }],
    "id": 43,
    "title": "dataset",
    "description": "dataset",
    "keywords": "dataset",
    "publisher": "",
    "user_id": 1,
    "filter_configuration": "graphSelected=graph_line,showLegend=true,showLines=true,showAreas=false,showPoints=true,showLabels=true,showGrid=true,showYAxes=true,showZoom=true,showMovement=true",
    "imageurl": "blob:http%3A//localhost%3A9000/107e663c-0077-4209-b023-7a6d224025d0",
    "is_draft": true,
    "derived_from_id": null
}
```

**Available response representations:**
* 200 application (content)

```json
{
    "self": "/api/v1/visualizationsmanager/visualizations/43",
    "language": {
        "code": "es",
        "id": 3,
        "title": "Spanish"
    },
    "date_created": "2015-02-27T12:37:03.678Z",
    "visualization_type_id": 1,
    "status_flag_id": 0,
    "historical_events_in_visualization": [{
        "color": "#ac1212",
        "historical_event_id": 694,
        "id": 93,
        "visualization": 43,
        "description": "Arab Spring and the Libyan Civil War: The United Nations Security Council votes 10-0 to create a no-fly zone over Libya in response to allegations of "
    }],
    "datasets_in_visualization": [{
        "dataset":14,
        "visualization_query":"Individual:253,Colors:#44572b",
        "scale":2,
        "unit":"custom"
    }],
    "id": 43,
    "title": "dataset",
    "description": "dataset",
    "keywords": "dataset",
    "publisher": "",
    "user_id": 1,
    "filter_configuration": "graphSelected=graph_line,showLegend=true,showLines=true,showAreas=false,showPoints=true,showLabels=true,showGrid=true,showYAxes=true,showZoom=true,showMovement=true",
    "is_draft": true,
    "derived_from_id": null
}
```

------
<a name="delete_visualisation_delete"></a> Delete a Visualisation (DELETE)

/api/v1/visualizationsmanager/visualizations/{pk}

This method delete a visualisation by their id

**Example request URI(s):**

    http://poco/api/v1/visualizationsmanager/visualizations/{pk}

------
<a name="all_visualisationslinked_with_dataset_get"></a> List all Visualisations linked with a dataset (GET)

/api/v1/visualizationsmanager/linkedVisualizationsByDataset?dataset_id={datasetid}

This method returns the list of visualisations related with a dataset.

**Example request URI(s):**

    http://poco/api/v1/visualizationsmanager/linkedVisualizationsByDataset?dataset_id=25&page_size=1&page=2

**Request query parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
 page_size | int | Max number of items per page, by default page_size = 10 |-
 page | int | Number of page, by default 1 |-


**Available response representations:**
* 200 application/json (content)

```json
{
    "count": 2,
    "next": null,
    "previous": null,
    "results": [{
        "title": "Employment in Germany vs. Contract types",
        "dataset_id": 37,
        "visualization": 7
    }, {
        "title": "Germany's Labour Market 2002-2013",
        "dataset_id": 37,
        "visualization": 6
    }]
}
```

------
<a name="all_visualisationslinked_with_event_get"></a> List all Visualisations linked to an event (GET)

/api/v1/visualizationsmanager/linkedVisualizationsByEvent?historicaleventid={event_id}

This method returns the list of visualisations related with a dataset.

**Example request URI(s):**

    http://poco/api/v1/visualizationsmanager/linkedVisualizationsByEvent?historicaleventid=988

**Request query parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
 page_size | int | Max number of items per page, by default page_size = 10 |-
 page | int | Number of page, by default 1 |-


**Available response representations:**
* 200 application/json (content)

```json
{
    "count": 2,
    "next": null,
    "previous": null,
    "results": [{
        "title": "Germany's Labour Market 2002-2013",
        "visualization": 6,
        "historical_event_id": 988
    }, {
        "title": "Unemployment Germany vs USA - catalyst Lehman Brother collapse",
        "visualization": 10,
        "historical_event_id": 988
    }]
}
```