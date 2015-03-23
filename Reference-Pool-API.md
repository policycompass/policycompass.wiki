### <a name="res_abbrv"></a>Reference Pool Resource - `/api/v1/references/`
Provides endpoints for getting reference data.
#### Methods
------
####List a reference resource####

`GET /api/v1/references/{identifier}`

Returns a list of the respective reference named by the `identifier`.

**Example Request:**

`GET /api/v1/references/languages`

**Example Response (Extract):**
```
Status: 200 OK
Content-Type: application/json
```
```json
[
    {
        "id": 1,
        "code": "en",
        "title": "English"
    },
    {
        "id": 2,
        "code": "de",
        "title": "German"
    },
```

####Get a single reference resource####

`GET /api/v1/references/{identifier}/{id}`

Returns a single reference resource.

**Example Request:**

`GET /api/v1/references/languages/1`

**Example Response (Extract):**
```
Status: 200 OK
Content-Type: application/json
```
```json
{
    "id": 1,
    "code": "en",
    "title": "English"
}
```
#### Available Reference Resources
------

 name | identifier| description 
 --- | --- | --- | ---
Languages | `languages` | A list of languages.
Units | `units` | A list of units.
Unit Categories | `unitcategories` | A list of unit categories. Each unit resource is linked to such a category.
Policy Domains | `policydomains` | A list of Policy Domains.
External Resources | `externalresources` | A list of external resources.
Date Formats | `dateformats` | A list of date formats and their corresponding regular expression.
Classes | `classes` | A list of classes
Individuals | `individuals` | A list of individuals for the classes