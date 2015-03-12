### Events Manager API - /api/v1/eventsmanager/
==================
API to create historical events

Event Resource
-------------------
Base-URL: /api/v1/eventsmanager/events

Example:

<pre>
<notextile>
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
</notextile> 
</pre>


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


<b>List all Events:</b>
________________________
Operation: <code>GET /api/v1/eventsmanager/events</code>

Parameters:

 * page: The list uses pagination in order to divide the result over multiple pages. This parameter set the page which is to be displayed.
 * page_size: Sets the size of one page. The default is 10.
 * title: Limits the list to metrics where the value of the parameter is in the title of the event
 * start, end: Filters all events that are within the timeframe given through the parameters.

Example: GET /api/v1/eventsmanager/events?title=Test&start=2014-06-28&end=2014-07-04

Return: A list of all events

<b>Get one Event:</b>
________________________
Operation: <code>GET /api/v1/eventsmanager/events/{pk}</code>

Parameters: Not yet implemented

Return: All data of the event

<b>Create an Event:</b>
________________________
Operation: <code>POST /api/v1/eventsmanager/events</code>

Data: The event as JSON (Unit, Language and External Resource are actually IDs referencing to the Reference Pool (see: [[References_api|Reference Pool API]]))

Return: The newly created metric or an error

Example for the data, which has to be sent:

<pre>
<notextile>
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
</notextile> 
</pre>

<b>Delete one Event:</b>
________________________
Operation: <code>DELETE /api/v1/eventsmanager/events/{pk}</code>

Return: Success message

<b>Update one Event:</b>
________________________
Operation: <code>PUT /api/v1/eventsmanager/events/{pk}</code>

Parameters: Not yet implemented

Return: All data of the event

Same data like for creating an event has to be sent.