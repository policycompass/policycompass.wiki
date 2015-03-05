### <a name="res_abbrv"></a>FCM Resource -  /api/v1/fcmmanager/
Description - This API enable users to list/create/update/delete Fuzzy Cognitive Map (FCM) Models and Simulations
#### Methods
------
<a name="all_fcmmodels_get"></a> List all FCM models (GET)

/api/v1/fcmmanager/models

This method returns the list of FCM Models

**Request query parameters:**

 none

**Example request URI(s):**

    http://poco/api/v1/fcmmanager/models

**Available response representations:**
* 200 application/json (content)

    _Example_

``

------
<a name="one_fcmmodel_get"></a> Get one FCM model (GET)

/api/v1/fcmmanager/models/{pk}

This method returns the content of one FCM model by id

**Example request URI(s):**

    http://poco/api/v1/fcmmanager/models/1

**Request query parameters:**

 none

**Available response representations:**
* 200 application/json (content)

    _Example_

``

**Field Overview:**
* title - The title of the FCM model
* description - Description of the FCM model
* keywords - Keywords used for describing each FCM model
* user_id - The ID of the User that uploaded the FCM model
* id (read-only) - Unique Identifier
* concepts - List of the concepts included in the FCM model
* connections - List of the connections between concepts included in the FCM model

------
<a name="create_fcmmodel_post"></a> Create a FCM model (POST)

/api/v1/fcmmanager/models

This method create a FCM model. Return: The newly created FCM model or an error

**Example request URI(s):**

    http://poco/api/v1/fcmmanager/models

**Data:**

The FCM model as JSON (model detail, related concepts and connections are IDs)

``

**Available response representations:**
* 200 application/json (content)

``

------
<a name="update_fcmmodel_put"></a> Update a FCM model (PUT)

/api/v1/fcmmanager/models/{pk}

This method update a FCM model by their id. Return: The updated FCM model or an error

**Example request URI(s):**

    http://poco/api/v1/fcmmanager/models/1

**Data:**

The FCM model as JSON (model detail, related concepts and connections are IDs)

``

**Available response representations:**
* 200 application (content)

``

------
<a name="delete_fcmmodel_delete"></a> Delete a FCM model (DELETE)

/api/v1/fcmmanager/models/{pk}

This method delete a FCM model by their id

**Example request URI(s):**

    http://poco/api/v1/fcmmanager/models/{pk}

------
<a name="all_activators_get"></a> List all activators for FCM simulation (GET)

/api/v1/fcmmanager/activators

This method returns the list of activators.

**Example request URI(s):**

    http://poco/api/v1/fcmmanager/activators

**Request query parameters:**

none

**Available response representations:**
* 200 application/json (content)

``
