### <a name="res_abbrv"></a>Property Resource - `/api/v1/propertyservice/properties`
Provides endpoints for listing, creating, editing and deleting properties.
#### Methods
------
####List Properties####

`GET /api/v1/propertyservice/properties`

Returns a list of properties, including pagination.
 
**Request Query Parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
 page | int | Page number to view. Default: `1` | no
 page_size | int | Number of items per page. Default: `10` | no

**Example Request:**

`GET /api/v1/propertyservice/properties`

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
            "self": "/api/v1/propertyservice/properties/1",
            "id": 1,
            "title": "Unemployment",
            "description": "This property measures unemployment",
            "user_id": 1,
            "dateAddedtoPC": "2014-07-05T16:27:07.168Z",
            "dateModified": "2014-07-05T16:27:07.168Z",
            "units": [
                {
                    "unit_category": {
                        "id": 1,
                        "title": "unitless",
                        "identifier": "unitless"
                    },
                    "id": 6,
                    "title": "People",
                    "description": "People",
                    "identifier": "people"
                }
            ],
            "classes": [
                {
                    "id": 1,
                    "title": "Country"
                },
                {
                    "id": 4,
                    "title": "Age Class"
                }
            ],
            "indicators": [3, 4, 5]
        }
    ]
}
```

####Get a single property####

`GET /api/v1/propertyservice/properties/{id}`

Returns a single property.

**Example Request:**
```
GET /api/v1/propertyservice/properties/42
```
**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "self": "/api/v1/propertyservice/properties/1",
    "id": 1,
    "title": "Unemployment",
    "description": "This property measures unemployment",
    "user_id": 1,
    "dateAddedtoPC": "2014-07-05T16:27:07.168Z",
    "dateModified": "2014-07-05T16:27:07.168Z",
    "units": [
        {
            "unit_category": {
                "id": 1,
                "title": "unitless",
                "identifier": "unitless"
            },
            "id": 6,
            "title": "People",
            "description": "People",
            "identifier": "people"
        }
    ],
    "classes": [
        {
            "id": 1,
            "title": "Country"
        },
        {
            "id": 4,
            "title": "Age Class"
        }
    ],
    "indicators": [3,4,5]
}
```

**Field Overview:**
 * `self` (read-only) - The URL of the property
 * `id` (read-only) - Unique Identifier
 * `title` - The title of the property
 * `description` - Description of the property
 * `user_id` (read-only) - The ID of the user that uploaded the property
 * `dateAddedtoPC` (read-only) - The datetime the property was uploaded
 * `dateModified` (read-only) - The datetime the property was modified
 * `units` - List of units which are allowed to be used in datasets which are associated with the property
 * `classes` (optional) - List of classes which are recommended to choose for a dataset when it is associated with the property
 * `indicators` (optional) - List of IDs of other properties which are indicating the property

####Create a property####

`POST /api/v1/propertyservice/properties`

Returns the created property or an error message. The payload is a JSON object consisting at least of the fields not marked as optional in the field overview. In the header of the request the `Content-Type` has to be set to `application\json`. `units`, `classes` and `indicators` are passed as IDs of the respective resource type. (Reference Pool and Property Service)

**Example**

```json
{
    "title": "Unemployment",
    "description": "This property measures unemployment",
    "user_id": 1,
    "units": [6],
    "classes": [1,4],
    "indicators": [3,4,5]
}
```

**Example Responses:**
```
Status: 201 CREATED
Content-Type: application/json
```
```json

{
    "self": "/api/v1/propertyservice/properties/1",
    "id": 1,
    "title": "Unemployment",
    "description": "This property measures unemployment",
    "user_id": 1,
    "dateAddedtoPC": "2014-07-05T16:27:07.168Z",
    "dateModified": "2014-07-05T16:27:07.168Z",
    "units": [
        {
            "unit_category": {
                "id": 1,
                "title": "unitless",
                "identifier": "unitless"
            },
            "id": 6,
            "title": "People",
            "description": "People",
            "identifier": "people"
        }
    ],
    "classes": [
        {
            "id": 1,
            "title": "Country"
        },
        {
            "id": 4,
            "title": "Age Class"
        }
    ],
    "indicators": [3,4,5]
}
```
```
Status: 400 BAD REQUEST
Content-Type: application/json
```
```json
{
    "title": [
        "Property with this title already exists."
    ]
}
```

####Update a property####

`PUT /api/v1/propertyservice/properties/{id}`

Returns the updated property or an error message. The payload is a JSON object as used for creating a dataset. 

####Delete a property####

`DELETE /api/v1/propertyservice/properties/{id}`

Deletes the property or returns an error if not possible.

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
