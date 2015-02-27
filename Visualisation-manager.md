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
 sort | string | Order by created_at (issued), updated_at (modified) or title. A '-' reverses the order |-
 page_size | int | Max number of items per page, by default page_size = 10 |-
 page | int | Number of page, by default 1 |-


**Available response representations:**
* 200 application/json (content)

    _Example_

 `
{
    "count": 3,
    "next": "?page=2",
    "previous": null,
    "results": [
        {
            "self": "/api/v1/visualizationsmanager/visualizations/1",
            "language": {
                "title": "English",
                "id": 1,
                "code": "en"
            },
            "createdat": "2014-05-02T22:00:00Z",
            "viewscount": 0,
            "visualizationtypeid": 1,
            "statusflagid": 0,
            "historicaleventsinvisualization": [],
            "metricsinvisualization": [
                {
                    "visualization": 1,
                    "id": 98,
                    "metricid": 36,
                    "visualizationquery": "Label:from,Column:Country,Grouping:"
                }
            ],
            "id": 1,
            "title": "mapa b Test visualization",
            "description": "This is a first test .",
            "keywords": "test demo",
            "publisher": "1",
            "userid": 1,
            "filterconfiguration": "graphSelected=graphline,showLegend=true,showLines=true,showAreas=false,showPoints=true,showLabels=true,showGrid=true,showYAxes=false,showZoom=false,showMovement=false"
        },
        {
            "self": "/api/v1/visualizationsmanager/visualizations/16",
            "language": {
                "title": "English",
                "id": 1,
                "code": "en"
            },
            "createdat": "2014-10-29T16:08:53.867Z",
            "viewscount": 0,
            "visualizationtypeid": 1,
            "statusflagid": 0,
            "historicaleventsinvisualization": [
                {
                    "color": "#400e0e",
                    "visualization": 16,
                    "description": "Flood incident in Belgium.General Flood disaster in All country, especially Wallonia, Brussels and Oriental Flanders, 2010. 3 people killed. 690 people affected. 183372,42 damage  (millions EUR).",
                    "id": 28,
                    "historicaleventid": 59
                }
            ],
            "metricsinvisualization": [
                {
                    "visualization": 16,
                    "id": 106,
                    "metricid": 24,
                    "visualizationquery": "Label:from,Column:,Grouping:undefined"
                }
            ],
            "id": 16,
            "title": "test 2",
            "description": "test 2",
            "keywords": "test 2",
            "publisher": "",
            "userid": 1,
            "filterconfiguration": "graphSelected=graphline,showLegend=true,showLines=true,showAreas=true,showPoints=true,showLabels=true,showGrid=true,showYAxes=true,showZoom=true,showMovement=true"
        }
    ]
}
 `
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

`
{
    "self": "/api/v1/visualizationsmanager/visualizations/16",
    "language": {
        "title": "English",
        "id": 1,
        "code": "en"
    },
    "createdat": "2014-10-29T16:08:53.867Z",
    "viewscount": 0,
    "visualizationtypeid": 1,
    "statusflagid": 0,
    "historicaleventsinvisualization": [
        {
            "color": "#400e0e",
            "visualization": 16,
            "description": "Flood incident in Belgium.General Flood disaster in All country, especially Wallonia, Brussels and Oriental Flanders, 2010. 3 people killed. 690 people affected. 183372,42 damage  (millions EUR).",
            "id": 28,
            "historicaleventid": 59
        }
    ],
    "metricsinvisualization": [
        {
            "visualization": 16,
            "id": 106,
            "metricid": 24,
            "visualizationquery": "Label:from,Column:,Grouping:undefined"
        }
    ],
    "id": 16,
    "title": "test 2",
    "description": "test 2",
    "keywords": "test 2",
    "publisher": "",
    "userid": 1,
    "filterconfiguration": "graphSelected=graphline,showLegend=true,showLines=true,showAreas=true,showPoints=true,showLabels=true,showGrid=true,showYAxes=true,showZoom=true,showMovement=true"
}
 `

