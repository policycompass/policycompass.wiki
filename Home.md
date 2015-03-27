# [User Stories](wiki/User-Stories)
# [Policy Compass REST API Documentation](wiki/API-Doc)
(The API documentation will go into this wiki page, create your own wiki page for your own component API documentation. Please copy the template and fill it with your documentation, do not delete the initial template. Remember to add the link to your documentation in the list below, please use anchors so it's easier to navigate)
## Resources
* [/api/v1/eventsmanager/events](wiki/Events-Manager)  [[GET](wiki/Events-Manager#list_all_events), [POST](wiki/Events-Manager#create_one_event)]
* [/api/v1/eventsmanager/events/{pk}](wiki/Events-Manager)  [[GET](wiki/Events-Manager#get_one_event), [DELETE](wiki/Events-Manager#delete_one_event), [PUT](wiki/Events-Manager#update_one_event)]
* [/api/v1/eventsmanager/events/{pk}](wiki/Events-Manager)  [[GET](wiki/Events-Manager#get_one_event)]
* [/api/v1/visualizationsmanager/visualizations](wiki/Visualisation-manager)  [[GET](wiki/Visualisation-manager#all_visualisations_get), [POST](wiki/Visualisation-manager#create_visualisation_post), [PUT](wiki/Visualisation-manager#update_visualisation_put)] 
* [/api/v1/visualizationsmanager/visualizations/{pk}](wiki/Visualisation-manager#one_visualisation_get)  [[GET](wiki/Visualisation-manager#one_visualisation_get), [DELETE](wiki/Visualisation-manager#delete_visualisation_delete)]
* [/api/v1/visualizationsmanager/linkedVisualizationsByMetric?metricid={metricid}](wiki/Visualisation-manager#all_visualisationslinked_with_metric_get) [[GET](wiki/Visualisation-manager#all_visualisationslinked_with_metric_get)]
* [/api/v1/visualizationsmanager/linkedVisualizationsByEvent?historicaleventid={event_id}](wiki/Visualisation-manager#all_visualisationslinked_with_event_get) [[GET](wiki/Visualisation-manager#all_visualisationslinked_with_event_get)]

* [/api/\<version\>/\<resource_name\>](#res_abbrv)  [[GET](#res_abbrv_get), POST, ...] 
* [/api/\<version\>/\<resource_name\>/{id}](#res_abbrv)  [[GET](#res_abbrv_get), POST, ...] 

***
START TEMPLATE

***

### <a name="res_abbrv"></a>Resource Name - Resource URL
Description - one or two sentences - keep it short, simple
#### Methods
------
<a name="res_abbrv_get"></a>**method type** (e.g. GET)

/api/\<version\>/\<resource_name\>?param1&param2&param3&param4&param5...

Description - what does it do what does it return?

**Example request URI(s):**

    http://poco/api/version/resource/?param1=value&param2=value&

**Request query parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
 param1 | string | ... | yes
 param2 | int | ... |-
 param3 | int | ... |-


**Available response representations:**
* 200 application/json (content)

    _Example_

   `add json response here as a code fragment`

* 400
   
   description

***

END TEMPLATE

****
