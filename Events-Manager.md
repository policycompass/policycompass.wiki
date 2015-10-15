### Events Manager API - /api/v1/eventsmanager/
API to create historical events

#### Event Resource
------
Base-URL: /api/v1/eventsmanager/events

Example:

```json
{
    "id": 1,
    "title": "Test Event 1",
    "description": "Test Event 1 description",
    "keywords": "Berlin, Test",
    "startEventDate": "2014-06-30T22:00:00Z",
    "endEventDate": "2014-07-02T22:00:00Z",
    "detailsURL": "",
    "geoLocation": "52.521332, 13.342037",
    "relatedVisualisation": "visualisation1",
    "languageID": 1,
    "userID": 1,
    "scale": "Global",
    "externalResourceID": 0,
    "dateAddedToPC": "2014-07-30T19:06:23.779Z",
    "dateIssuedByExternalResource": "2014-07-30T19:06:23.779Z",
    "dateModified": "2014-07-30T19:06:23.779Z",
    "viewsCount": 1
}
```


Field Overview:

 * id - Unique Identifier
 * title - Title of event 
 * description - Description of event 
 * keywords - Keywords used for describing each event
 * startEventDate - Start date of event
 * endEventDate - End date of event
 * detailsURL - URL to get more details about event
 * geoLocation - Geolocation of the event
 * relatedVisualisation - Related Visualisation of event
 * language - Language of event
 * userID - ID of user which uploaded event
 * scale - Defines the scale to which the event applies
 * externalResourceID - External resource of event
 * dateAddedToPC - Date when event was added to pc
 * dateIssuedByExternalResource - Date when event was issued by external resource
 * dateModified - Date when event was last time modified
 * viewsCount - Count of how many views event had already

#### Methods
------
<a name="list_all_events"></a><b>List all Events:</b>

<code>GET /api/v1/eventsmanager/events</code>

Parameters:

 parameter | value | description | required
 --- | --- | --- | ---
 page | string | The list uses pagination in order to divide the result over multiple pages. This parameter set the page which is to be displayed. | no
 page_size | string | Sets the size of one page. The default is 10. | no
 title | string | Limits the list to metrics where the value of the parameter is in the title of the event. | no
 start, end | string | Filters all events that are within the timeframe given through the parameters. | no
 time_resolution | string | Filters the list for the set time resolution. Values: year, month, day, quarter. | no

```
Example: GET /api/v1/eventsmanager/events?title=Test&start=2014-06-28&end=2014-07-04
Example: GET /api/v1/eventsmanager/events?title=Test&start=2014&end=2014&time_resolution=year
Example: GET /api/v1/eventsmanager/events?title=Test&start=2014-03&end=2014-10&time_resolution=month
Example: GET /api/v1/eventsmanager/events?title=Test&start=2014-Q2&end=2014-Q4&time_resolution=quarter
```

**Available response representations:**

* 200 application/json (content)

    _Example_

```json
{
    "id": 1,
    "title": "Test Event 1",
    "description": "Test Event 1 description",
    "keywords": "Berlin, Test",
    "startEventDate": "2014-06-30T22:00:00Z",
    "endEventDate": "2014-07-02T22:00:00Z",
    "detailsURL": "",
    "geoLocation": "52.521332, 13.342037",
    "relatedVisualisation": "visualisation1",
    "languageID": 1,
    "userID": 1,
    "scale": "Global",
    "externalResourceID": 0,
    "dateAddedToPC": "2014-07-30T19:06:23.779Z",
    "dateIssuedByExternalResource": "2014-07-30T19:06:23.779Z",
    "dateModified": "2014-07-30T19:06:23.779Z",
    "viewsCount": 1
}
```

* 400
   
   Bad Request

<a name="get_one_event"></a><b><b>Get one Event:</b>

<code>GET /api/v1/eventsmanager/events/{pk}</code>

Parameters: Not yet implemented

**Available response representations:**

* 200 application/json (content)

    _Example_

```json
{
    "id": 1,
    "title": "Test Event 1",
    "description": "Test Event 1 description",
    "keywords": "Berlin, Test",
    "startEventDate": "2014-06-30T22:00:00Z",
    "endEventDate": "2014-07-02T22:00:00Z",
    "detailsURL": "",
    "geoLocation": "52.521332, 13.342037",
    "relatedVisualisation": "visualisation1",
    "languageID": 1,
    "userID": 1,
    "scale": "Global",
    "externalResourceID": 0,
    "dateAddedToPC": "2014-07-30T19:06:23.779Z",
    "dateIssuedByExternalResource": "2014-07-30T19:06:23.779Z",
    "dateModified": "2014-07-30T19:06:23.779Z",
    "viewsCount": 1
}
```

* 400
   
   Bad Request

<a name="create_one_event"></a><b><b>Create an Event:</b>

<code>POST /api/v1/eventsmanager/events</code>

Data: The event as JSON (Unit, Language and External Resource are actually IDs referencing to the Reference Pool (see: [[References_api|Reference Pool API]]))

**Available response representations:**

* 200 application/json (content)

    _Example_

```json
{
    "id": 1,
    "title": "Test Event 1",
    "description": "Test Event 1 description",
    "keywords": "Berlin, Test",
    "startEventDate": "2014-06-30T22:00:00Z",
    "endEventDate": "2014-07-02T22:00:00Z",
    "detailsURL": "",
    "geoLocation": "52.521332, 13.342037",
    "relatedVisualisation": "visualisation1",
    "languageID": 1,
    "userID": 1,
    "scale": "Global",
    "externalResourceID": 0,
    "dateAddedToPC": "2014-07-30T19:06:23.779Z",
    "dateIssuedByExternalResource": "2014-07-30T19:06:23.779Z",
    "dateModified": "2014-07-30T19:06:23.779Z",
    "viewsCount": 1
}
```

* 400
   
   Bad Request

Example for the data, which has to be sent:

```json
{
    "title": "Test Event 1",
    "description": "Test Event 1 description",
    "keywords": "Berlin, Test",
    "startEventDate": "2014-06-30T22:00:00Z",
    "endEventDate": "2014-07-02T22:00:00Z",
    "detailsURL": "",
    "geoLocation": "52.521332, 13.342037",
    "relatedVisualisation": "visualisation1",
    "languageID": 1,
    "userID": 1,
    "scale": "Global",
    "externalResourceID": 0,
    "dateAddedToPC": "2014-07-30T19:06:23.779Z",
    "dateIssuedByExternalResource": "2014-07-30T19:06:23.779Z",
    "dateModified": "2014-07-30T19:06:23.779Z",
    "viewsCount": 1
}
```

* 400
   
   Bad Request

<a name="delete_one_event"></a><b>Delete one Event:</b>

<code>DELETE /api/v1/eventsmanager/events/{pk}</code>

**Available response representations:**
* 200
   
   OK

* 400
   
   Bad Request

<a name="update_one_event"></a><b><b>Update one Event:</b>

<code>PUT /api/v1/eventsmanager/events/{pk}</code>

Parameters: Not yet implemented

**Available response representations:**

* 200 application/json (content)

    _Example_

```json
{
    "id": 1,
    "title": "Test Event 1",
    "description": "Test Event 1 description",
    "keywords": "Berlin, Test",
    "startEventDate": "2014-06-30T22:00:00Z",
    "endEventDate": "2014-07-02T22:00:00Z",
    "detailsURL": "",
    "geoLocation": "52.521332, 13.342037",
    "relatedVisualisation": "visualisation1",
    "languageID": 1,
    "userID": 1,
    "scale": "Global",
    "externalResourceID": 0,
    "dateAddedToPC": "2014-07-30T19:06:23.779Z",
    "dateIssuedByExternalResource": "2014-07-30T19:06:23.779Z",
    "dateModified": "2014-07-30T19:06:23.779Z",
    "viewsCount": 1
}
```

* 400
   
   Bad Request

Same data like for creating an event has to be sent.

<a name="external_resource"></a><b>Get Events from external Resource:</b>

<code>GET /api/v1/eventsmanager/harvestevents</code>

Parameters:

 parameter | value | description | required
 --- | --- | --- | ---
 keyword | string | Keyword for which the search should be performed in the given source(s). | yes
 extractors | string | Name(s) of the Extraction-Resource(s) (see [here](#get_extraction_resources)) for which the search should be performed. | yes
 start, end | string | Filters all events that are within the timeframe given through the parameters. Format: YYYY-MM-DD | yes

```
Example: GET /api/v1/eventsmanager/harvestevents?keyword=war&extractors=DBpedia&start=1933-08-10&end=2015-10-06
```

**Available response representations:**

* 200 application/json (content)

    _Example_

```json
{
    "date": "1942-03-07T00:00:00Z",
    "title": "Battle of Pegu",
    "url": "http://dbpedia.org/resource/Battle_of_Pegu",
    "description": "The Battle of Pegu was an engagement in the Burma...",
    "source": "DBpedia",
    "id": 1
}
```

* 400
   
   Bad Request
   
<a name="get_extraction_resources"></a><b>Get available Extraction-Resources:</b>

<code>GET /api/v1/eventsmanager/getextractor</code>

**Available response representations:**

* 200 application/json (content)

    _Example_

```json
{
    "id": 1,
    "name": "DBpedia",
    "active": true,
    "valid": true
}
```

* 400
   
   Bad Request

<a name="create_new_extractor"></a><b><b>Create new extraction Script:</b>

<code>POST /api/v1/eventsmanager/configextractor</code>

**Available response representations:**

* 200 application/json (content)

    _Example_

```json
{
    "name": "DBpedia",
    "script": "{Content of Python-Script}",
}
```

* 400
   
   Bad Request

Example for the data, which has to be sent:

```json
{
    "name": "DBpedia",
    "script": "{Content of Python-Script}",
}
```

<a name="activate_extractor"></a><b><b>Enable or Disable an Extraction-Resource:</b>
   
<code>PATCH /api/v1/eventsmanager/configextractor</code>

**Available response representations:**

* 200 application/json

* 400
   
   Bad Request

Example for the data, which has to be sent:

```json
{
    "name": "DBpedia",
    "active": "false",
}
```