### <a name="res_abbrv"></a>Argumentation service resource - `/api/v1/agmanager/`
Provides endpoints for listing, creating, editing and deleting argumentation graphs.
#### Methods
------
####List Argumentation graphs####

`GET /api/v1/agmanager/ags`

Returns a list of argumentation graphs including their actual graph data. This request supports pagination.

**Request Query Parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
 sort | string | Sorts the list by the value. Can be either: `created_at`, `updated_at` or `title`. A trailing `-` reverses the order. Default: `created_at`. | no
 page | int | Page number to view. Default: `1` | no
 page_size | int | Number of items per page. Default: `10` | no

**Example Request:**

`GET /api/v1/agmanager/ags?page=1&page_size=1`

**Example Response (Extract):**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "count": 3,
    "next": "http://services-stage.policycompass.eu/api/v1/agmanager/ags?page_size=1&page=2",
    "previous": null,
    "results": [
        {
            "creator_path": "",
            "id": 1,
            "name": "Porsche Example",
            "description": "Illustrates support for Issue-Based Information Systems (IBIS) and cumulative arguments. Needs to be revised to used weighed sums.",
            "data": "meta:\n  title: Porsche Example\n  notes: > \n    Illustrates support for Issue-Based Information Systems (IBIS) \n    and cumulative arguments. Needs to be revised to used weighed sums.\n  source: > \n      Brewka, Gerhard, and Thomas F. Gordon. \"How to Buy a Porsche: An Approach to Defeasible Decision Making .\" Working Notes of the AAAI-94 Workshop on Computational Dialectics. Seattle, Washington, 1994. 28-38. \n\n\nstatements:\n  Porsche: Buy a Porsche.\n  Volvo: Buy a Volvo.\n  price(Volvo)=med: Volvos have a medium price.\n  type(Volvo)=family: Volvos are family cars.\n  speed(Volvo)=med: Volvos have a medium maximum speed.\n  safety(Volvo)=high: Volvos are very safe.\n  safety(Volvo)=med:  Volve are fairly safe.\n  type(Porsche)=sports: Porsches are sports cars.\n  price(Porsche)=high: Porsches are expensive.\n  safety(Porsche)=med: Porsches are fairly safe.\n  speed(Porsche)=fast: Porsches are fast.\n  advertising: Volvo advertising claims Volvos are safe.\n  gov-stats: Government statistics show Volvos to be fairly safe.\n\nissues:\n  i1:\n    positions: [Porsche, Volvo]\n  i2:\n    positions: [safety(Volvo)=med, safety(Volvo)=high]\n\narguments:\n  a1: \n    scheme: cumulative\n    conclusion: Porsche\n    premises: \n      - type(Porsche)=sports\n      - price(Porsche)=high\n      - safety(Porsche)=med\n      - speed(Porsche)=fast\n  a2:\n    scheme: cumulative\n    conclusion: Volvo\n    premises:\n      - type(Volvo)=family\n      - price(Volvo)=med\n      - speed(Volvo)=med\n      - safety(Volvo)=high\n  a3:\n    conclusion: safety(Volvo)=high\n    premises:\n      - advertising\n  a4:\n    conclusion: safety(Volvo)=med\n    premises:\n      - gov-stats\n\nassumptions:\n  - advertising\n  - gov-stats\n  - price(Volvo)=med\n  - speed(Volvo)=med\n  - type(Volvo)=family\n  - type(Porsche)=sports\n  - price(Porsche)=high\n  - safety(Porsche)=med\n  - speed(Porsche)=fast\n\nlabels:\n  in:\n    - advertising\n    - gov-stats\n    - price(Volvo)=med\n    - speed(Volvo)=med\n    - type(Volvo)=family\n    - type(Porsche)=sports\n    - price(Porsche)=high\n    - safety(Porsche)=med\n    - speed(Porsche)=fast\n    - Porsche\n  out:\n    - safety(Volvo)=high\n    - safety(Volvo)=med\n    - Volvo",
            "issued": "2015-07-02T11:21:16.615Z",
            "modified": "2015-07-02T11:21:16.615Z"
        }
    ]
}	
```

####Get a single argumentation graph####

`GET /api/v1/agmanager/ags/{id}`

Returns a single argumentation graph including all data.
**Example Requests:**
```
GET /api/v1/agmanager/ags/1
GET /api/v1/datasetmanager/datasets/1?time_start=2000&time_end=2010
GET /api/v1/datasetmanager/datasets/1?time_resolution=day
GET /api/v1/datasetmanager/datasets/1?unit=4
```
**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "creator_path": "",
    "id": 1,
    "name": "Porsche Example",
    "description": "Illustrates support for Issue-Based Information Systems (IBIS) and cumulative arguments. Needs to be revised to used weighed sums.",
    "data": "meta:\n  title: Porsche Example\n  notes: > \n    Illustrates support for Issue-Based Information Systems (IBIS) \n    and cumulative arguments. Needs to be revised to used weighed sums.\n  source: > \n      Brewka, Gerhard, and Thomas F. Gordon. \"How to Buy a Porsche: An Approach to Defeasible Decision Making .\" Working Notes of the AAAI-94 Workshop on Computational Dialectics. Seattle, Washington, 1994. 28-38. \n\n\nstatements:\n  Porsche: Buy a Porsche.\n  Volvo: Buy a Volvo.\n  price(Volvo)=med: Volvos have a medium price.\n  type(Volvo)=family: Volvos are family cars.\n  speed(Volvo)=med: Volvos have a medium maximum speed.\n  safety(Volvo)=high: Volvos are very safe.\n  safety(Volvo)=med:  Volve are fairly safe.\n  type(Porsche)=sports: Porsches are sports cars.\n  price(Porsche)=high: Porsches are expensive.\n  safety(Porsche)=med: Porsches are fairly safe.\n  speed(Porsche)=fast: Porsches are fast.\n  advertising: Volvo advertising claims Volvos are safe.\n  gov-stats: Government statistics show Volvos to be fairly safe.\n\nissues:\n  i1:\n    positions: [Porsche, Volvo]\n  i2:\n    positions: [safety(Volvo)=med, safety(Volvo)=high]\n\narguments:\n  a1: \n    scheme: cumulative\n    conclusion: Porsche\n    premises: \n      - type(Porsche)=sports\n      - price(Porsche)=high\n      - safety(Porsche)=med\n      - speed(Porsche)=fast\n  a2:\n    scheme: cumulative\n    conclusion: Volvo\n    premises:\n      - type(Volvo)=family\n      - price(Volvo)=med\n      - speed(Volvo)=med\n      - safety(Volvo)=high\n  a3:\n    conclusion: safety(Volvo)=high\n    premises:\n      - advertising\n  a4:\n    conclusion: safety(Volvo)=med\n    premises:\n      - gov-stats\n\nassumptions:\n  - advertising\n  - gov-stats\n  - price(Volvo)=med\n  - speed(Volvo)=med\n  - type(Volvo)=family\n  - type(Porsche)=sports\n  - price(Porsche)=high\n  - safety(Porsche)=med\n  - speed(Porsche)=fast\n\nlabels:\n  in:\n    - advertising\n    - gov-stats\n    - price(Volvo)=med\n    - speed(Volvo)=med\n    - type(Volvo)=family\n    - type(Porsche)=sports\n    - price(Porsche)=high\n    - safety(Porsche)=med\n    - speed(Porsche)=fast\n    - Porsche\n  out:\n    - safety(Volvo)=high\n    - safety(Volvo)=med\n    - Volvo",
    "issued": "2015-07-02T11:21:16.615Z",
    "modified": "2015-07-02T11:21:16.615Z"
}
```

**Field Overview:**
 * `id` (read-only) - Unique Identifier
 * `creator_path` (read-only) - Identifier of the record owner
 * `name` - The name of the argumentation graph
 * `description` - Description of the argumentation graph
 * `data` - Argumentation graph body encoded as JSON.
 * `issued` (read-only) - The datetime the dataset was uploaded
 * `modified` (read-only) - The datetime the dataset was modified

####Create an argumentation graph ####

`POST /api/v1/agmanager/ags`

Returns the created argumentation graph or an error message. The payload is a JSON object consisting at least of the fields not marked as optional in the field overview. In the header of the request the `Content-Type` has to be set to `application\json`.

**Example**

```json
{
    "name": "Hallo Welt. Test.",
    "description": "Abcdefgh",
    "data": "meta:\n  title: Sample WellAGEd YAML export.\nstatements:\n  f855b7d8-bb79-4231-bed2-bfc8e50a07b2:\n    label: out\n    meta:\n      text: Increase social justice.\n    assumed: false\n  5e3a5209-180f-43f5-b3e4-f5cb0e9a96c6:\n    label: out\n    meta:\n      text: Statement\n    assumed: false\n  2db59e74-7d97-4d9f-b0b0-48959953aa98:\n    label: out\n    meta:\n      text: Statement\n    assumed: false\nissues:\n  daa1c54e-1cc0-4558-a092-66717108fe20:\n    positions:\n      - f855b7d8-bb79-4231-bed2-bfc8e50a07b2\n    meta:\n      text: Issue\narguments:\n  3ea0342e-be1a-47e1-b276-811476e43f57:\n    meta:\n      text: 'a2: cumulative'\n    premises:\n      - 2db59e74-7d97-4d9f-b0b0-48959953aa98\n    conclusion: f855b7d8-bb79-4231-bed2-bfc8e50a07b2\n    undercutter: 5e3a5209-180f-43f5-b3e4-f5cb0e9a96c6\n",
}
```

**Example Responses:**
```
Status: 201 CREATED
Content-Type: application/json
```
```json
{
    "creator_path": "https://adhocracy-frontend-stage.policycompass.eu/api/principals/users/0000022/",
    "id": 3,
    "name": "Hallo Welt. Test.",
    "description": "Abcdefgh",
    "data": "meta:\n  title: Sample WellAGEd YAML export.\nstatements:\n  f855b7d8-bb79-4231-bed2-bfc8e50a07b2:\n    label: out\n    meta:\n      text: Increase social justice.\n    assumed: false\n  5e3a5209-180f-43f5-b3e4-f5cb0e9a96c6:\n    label: out\n    meta:\n      text: Statement\n    assumed: false\n  2db59e74-7d97-4d9f-b0b0-48959953aa98:\n    label: out\n    meta:\n      text: Statement\n    assumed: false\nissues:\n  daa1c54e-1cc0-4558-a092-66717108fe20:\n    positions:\n      - f855b7d8-bb79-4231-bed2-bfc8e50a07b2\n    meta:\n      text: Issue\narguments:\n  3ea0342e-be1a-47e1-b276-811476e43f57:\n    meta:\n      text: 'a2: cumulative'\n    premises:\n      - 2db59e74-7d97-4d9f-b0b0-48959953aa98\n    conclusion: f855b7d8-bb79-4231-bed2-bfc8e50a07b2\n    undercutter: 5e3a5209-180f-43f5-b3e4-f5cb0e9a96c6\n",
    "issued": "2016-03-18T14:58:55.588Z",
    "modified": "2016-03-18T14:58:55.588Z"
}
```
```
Status: 400 BAD REQUEST
Content-Type: application/json
```
```json
{
    "title": [
        "Argumentation graph with this Title exists already."
    ]
}
```


####Update an argumentation graph ####

`PUT /api/v1/agmanager/ags/{id}`

Returns the updated argumentation graph or an error message. The payload is a JSON object as used for creating a dataset. 

####Delete an argumentation graph####

`DELETE /api/v1/agmanager/ags/{id}`

Deletes the argumentation graph or returns an error if not possible.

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