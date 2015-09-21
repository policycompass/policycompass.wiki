### <a name="res_abbrv"></a>Auth service API through Adhocracy
Provides endpoints for user login, register and user management.
#### Methods
------

**NOTE**: This is properly described in the [Adhocracy docs](http://adhocracy3mercator.readthedocs.org/en/latest/api/authentication_api.html#user-authentication) and incomplete here.


###Session validation###

Other services can validate whether a certain `(user_path, user_token)` tuple is valid. This is used by the different services in order to do authorization management (users may edit or delete only their own entries).

In order to do that, request an arbitrary resource with the appropriate headers, e.g.

**Example Request:**
```
curl -H "X-User-Path:http://localhost:6541/principals/users/0000018/" -H "X-User-Token:1078d89e1287e9119c939ff79c31ea75294433ccaace9deff344621da032e96818d6ed6f269359209307c9ebe7cfcf674d8291423c3da42119d1b592a9071759" http://localhost:6541/

```
**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```

```json
{
    "content_type": "adhocracy_core.resources.root.IRootPool",
    "data": {
        "adhocracy_core.sheets.metadata.IMetadata": {
            "modification_date": "2015-02-20T18:12:40.763458+00:00",
            "hidden": "false",
            "deleted": "false",
            "creator": "",
            "modified_by": "",
            "creation_date": "2015-02-20T18:12:40.763458+00:00",
            "item_creation_date": "2015-02-20T18:12:40.763458+00:00"
        },
        "adhocracy_core.sheets.name.IName": {
            "name": ""
        },
        "adhocracy_core.sheets.pool.IPool": {
            "elements": [
                "http://localhost:6541/principals/",
                "http://localhost:6541/adhocracy/",
                "http://localhost:6541/mercator/"
            ]
        }
    },
    "path": "http://localhost:6541/"
}
```

If the token is invalid, we'd get a different response:

```
curl -H "X-User-Path:http://localhost:6541/principals/users/0000018/" -H "X-User-Token:078d8e1287e9119c939ff79c31ea75294433ccaace9deff344621da032e96818d6ed6f269359209307c9ebe7cfcf674d8291423c3da42119d1b592a9071759" http://localhost:6541/
```

**Example Response:**
```
Status: 400 Bad Request
Content-Type: application/json
```

```json
{
    "errors": [
        {
            "location": "header",
            "description": "Invalid user token",
            "name": "X-User-Token"
        }
    ],
    "status": "error"
}
```

###Check for admin role###

Other services can check whether a user is an admin in the system. In Adhocracy as an authentication system, this requires a user to have the `god` role, typically by belonging to a `gods` group which has the role `god` assigned.

In order to do this, it's sufficient in the default policycompass Adhocracy setup to fetch the `gods` group resource and check whether the user in question is in the `data["adhocracy_core.sheets.principal.IGroup"]["users"]` list of the returned object.

In the example below, only user `http://localhost:6541/principals/users/0000000/` is an admin.

**Request:**
```
curl http://localhost:6541/principals/groups/gods/

```
**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```

```json
{
   "content_type" : "adhocracy_core.resources.principal.IGroup",
   "data" : {
      "adhocracy_core.sheets.pool.IPool" : {
         "elements" : []
      },
      "adhocracy_core.sheets.metadata.IMetadata" : {
         "modified_by" : null,
         "modification_date" : "2015-08-31T09:56:16.157121+00:00",
         "creation_date" : "2015-08-31T09:56:16.157121+00:00",
         "hidden" : "false",
         "deleted" : "false",
         "creator" : null,
         "item_creation_date" : "2015-08-31T09:56:16.157121+00:00"
      },
      "adhocracy_core.sheets.name.IName" : {
         "name" : ""
      },
      "adhocracy_core.sheets.workflow.IWorkflowAssignment" : {
         "state_data" : [],
         "workflow_state" : "",
         "workflow" : ""
      },
      "adhocracy_core.sheets.principal.IGroup" : {
         "roles" : [
            "god"
         ],
         "users" : [
            "http://localhost:6541/principals/users/0000000/"
         ]
      },
      "adhocracy_core.sheets.title.ITitle" : {
         "title" : ""
      }
   },
   "path" : "http://localhost:6541/principals/groups/gods/"
}
```

###Bonus: Verify session token *and* check for admin role at once###

You can combine session validation and admin role check in one request:

```
curl -H "X-User-Path:http://localhost:6541/principals/users/0000018/" -H "X-User-Token:1078d89e1287e9119c939ff79c31ea75294433ccaace9deff344621da032e96818d6ed6f269359209307c9ebe7cfcf674d8291423c3da42119d1b592a9071759" http://localhost:6541/principals/groups/gods/
```

If your session is wrong, you get the error 400 from above, if it's right, you can check whether the given user is in the gods group.


###Make user admin###

In order to make a user admin, create a json file with the user definition and use the `bin/import_users` script in the `adhocracy3` directory. This script creates users on the fly or updates users if they already exist.

Create a file `users.json` like the following:

```json
[
  {
    "name": "jason",
    "email": "jason@example.com",
    "initial-password": "secret",
    "roles": [],
    "groups": ["gods"]
  }
]
```

and import it like the following:

```
bin/import_users etc/development.ini users.json
```

At some point there will also be a UI for these kinds of things in Adhocracy.


###Other###

Other topics (account activation, login etc.) are described in the [Adhocracy docs](http://adhocracy3mercator.readthedocs.org/en/latest/api/authentication_api.html) and don't need to be listed here, as they're only used through the adhocracy frontend. Exemplarily, the user registration is described:


####Create user####

`POST /api/v1/auth/principals/users/`

Returns a single dataset including metadata and tabular data.

**Request Query Parameters:**

 parameter | value | description | required
 --- | --- | --- | ---
 name | string | The username (has to be unique) | yes
 email | string | The email (has to be unique) | yes
 password | string | User password, min length 6 | yes
 

**Example Requests:**
```
curl -X POST --data-binary @- http://localhost:9901/principals/users <<EOF

{"content_type": "adhocracy.resources.principal.IUser",
    "data": {
        "adhocracy.sheets.user.IUserBasic": 
            "name": "name"},
        "adhocracy.sheets.user.IUserExtended":
            "email": "email@example.org"},
        "adhocracy.sheets.user.IPasswordAuthentication": {
             "password": "password"}
       }
    }

EOF

```
**Example Response:**
```
Status: 200 OK
Content-Type: application/json
```
```json
{"path": "/principals/users/000001", "content_type": "adhocracy.resources.principal.IUser"}
```

**Field Overview:**

 * `path` - The path to the newly created user resource
 * `content_type` - The user resource type

#### Usage from within policycompass-services ####

In `policycompass_services.auth` an Adhocracy based Django REST framework auth provider has been implemented. Use the following snippet to activate for an `APIView`

```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework.permissions import IsAuthenticated
from policycompass_services.permissions import IsAdhocracyGod
from policycompass_services.auth import AdhocracyAuthentication

class ExampleAuthenticated(APIView):

     authentication_classes = (AdhocracyAuthentication,)
     permission_classes = (IsAuthenticated,)               # any authenticated users
      # permission_classes = (IsAdhocracyGod,)             # only adhocracy admins

     def get(self, request, format=None):
          return Response("Success")
```
