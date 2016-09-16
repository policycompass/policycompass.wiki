### Story Manager API - /api/v1/storymanager/
API to create stories, chapters, contents

#### Story Resource
------
Base-URL: /api/v1/storymanager/stories

Example:

```json
{
    "id": 1,
    "title": "First Story",
    "chapters": ["12", "13"],
    "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000000",
    "issued": "2016-05-05T16:27:07.168Z",
    "modified": "2016-05-05T16:27:07.168Z"
}
```
**Field Overview:**
 * `id` - Unique Identifier
 * `title` - The title of the story
 * `chapters` - A list of IDs of the chapters
 * `creator_path` - URL used to link the creator with Adhocracy
 * `issued` - The datetime the story was uploaded
 * `modified` - The datetime the story was modified

#### Methods
------
####Get a single Story####

`GET /api/v1/storymanager/stories/{id}`

**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "id": 1,
    "title": "First Story",
    "chapters": ["12", "13"],
    "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000000",
    "issued": "2016-05-05T16:27:07.168Z",
    "modified": "2016-05-05T16:27:07.168Z"
}
```

####Get a list of Stories####

`GET /api/v1/storymanager/stories`

**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "count": 1,
    "next": null,
    "previous": null,
    "results":[
     {
        "id": 1,
        "title": "First Story",
        "chapters": ["12", "13"],
        "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000000",
        "issued": "2016-05-05T16:27:07.168Z",
        "modified": "2016-05-05T16:27:07.168Z"
     }
    ]
}
```

####Create a Story ####

`POST /api/v1/storymanager/stories`

Returns the created story or an error message. The payload is a JSON object consisting at least of the fields not marked as optional in the field overview. 

**Example**

```json
{
    "title": "First Story",
    "chapters": ["12", "13"]
}
```

####Update a Story ####

`PUT /api/v1/storymanager/stories/{id}`

Returns the updated story or an error message. The payload is a JSON object consisting at least of the fields not marked as optional in the field overview. 

**Example**

```json
{
    "title": "First Story",
    "chapters": ["12", "13"]
}
```

####Delete a Story ####

`DELETE /api/v1/storymanager/stories/{id}`

Deletes the story or returns an error if not possible.




#### Chapter Resource
------
Base-URL: /api/v1/storymanager/chapters

Example:

```json
{
    "id": 1,
    "title": "First Chapter",
    "text": "This is the first chapter",
    "contents": ["1", "2"],
    "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000000",
    "issued": "2016-05-05T16:27:07.168Z",
    "modified": "2016-05-05T16:27:07.168Z"
}
```
**Field Overview:**
 * `id` - Unique Identifier
 * `title` - The title of the chapter
 * `text` - The text of the chapter
 * `contents` - A list of IDs of the contents
 * `creator_path` - URL used to link the creator with Adhocracy
 * `issued` - The datetime the chapter was uploaded
 * `modified` - The datetime the chapter was modified

#### Methods
------
####Get a single Chapter####

`GET /api/v1/storymanager/chapters/{id}`

**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "id": 1,
    "title": "First Chapter",
    "text": "This is the first chapter",
    "contents": ["1", "2"],
    "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000000",
    "issued": "2016-05-05T16:27:07.168Z",
    "modified": "2016-05-05T16:27:07.168Z"
}
```

####Get a list of Chapters####

`GET /api/v1/storymanager/chapters`

**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "count": 1,
    "next": null,
    "previous": null,
    "results":[
     {
        "id": 1,
        "title": "First Chapter",
        "text": "This is the first chapter",
        "contents": ["1", "2"],
        "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000000",
        "issued": "2016-05-05T16:27:07.168Z",
        "modified": "2016-05-05T16:27:07.168Z"
     }
    ]
}
```

####Create a Chapter ####

`POST /api/v1/storymanager/chapters`

Returns the created chapter or an error message. The payload is a JSON object consisting at least of the fields not marked as optional in the field overview. 

**Example**

```json
{
    "title": "First Chapter",
    "text": "This is the first chapter",
    "contents": ["1", "2"]
}
```

####Update a Chapter ####

`PUT /api/v1/storymanager/chapters/{id}`

Returns the updated chapter or an error message. The payload is a JSON object consisting at least of the fields not marked as optional in the field overview. 

**Example**

```json
{
    "title": "First Chapter",
    "text": "This is the first chapter",
    "contents": ["1", "2"]
}
```

####Delete a Chapter ####

`DELETE /api/v1/storymanager/chapters/{id}`

Deletes the chapter or returns an error if not possible.




#### Content Resource
------
Base-URL: /api/v1/storymanager/contents

Example:

```json
{
    "id": 1,
    "type":3,
    "index":2,
    "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000000",
    "issued": "2016-05-05T16:27:07.168Z",
    "modified": "2016-05-05T16:27:07.168Z"
}
```
**Field Overview:**
 * `id` - Unique Identifier
 * `type` - The type of the PolicyCompass content
 * `text` - The index of the PolicyCompass content
 * `creator_path` - URL used to link the creator with Adhocracy
 * `issued` - The datetime the content was uploaded
 * `modified` - The datetime the content was modified

#### Methods
------
####Get a single Content####

`GET /api/v1/storymanager/contents/{id}`

**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "id": 1,
    "type":3,
    "index":2,
    "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000000",
    "issued": "2016-05-05T16:27:07.168Z",
    "modified": "2016-05-05T16:27:07.168Z"
}
```

####Get a list of Contents####

`GET /api/v1/storymanager/contents`

**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "count": 1,
    "next": null,
    "previous": null,
    "results":[
     {
        "id": 1,
        "type":3,
        "index":2,
        "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000000",
        "issued": "2016-05-05T16:27:07.168Z",
        "modified": "2016-05-05T16:27:07.168Z"
     }
    ]
}
```

####Create a Content ####

`POST /api/v1/storymanager/contents`

Returns the created content or an error message. The payload is a JSON object consisting at least of the fields not marked as optional in the field overview. 

**Example**

```json
{
    "type":3,
    "index":2
}
```

####Update a Content ####

`PUT /api/v1/storymanager/contents/{id}`

Returns the updated content or an error message. The payload is a JSON object consisting at least of the fields not marked as optional in the field overview. 

**Example**

```json
{
    "type":3,
    "index":2
}
```


####Delete a Content ####

`DELETE /api/v1/storymanager/contents/{id}`

Deletes the content or returns an error if not possible.

