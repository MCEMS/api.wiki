Requests in General
===================

Requests are made to the API endpoint, `https://api.bergems.org/api/v1/`. Standard RESTful HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`) are used to indicate the action that should be taken. In case a request cannot be made with the proper verb, a request header of `X-HTTP-Method-Override` can specify the verb that the server should understand.

When using a `POST` or `PUT` method, the `Content-Type` header MUST be `application/json`.

If performing an OAuth request (almost always), the `Authorization` header must be `Bearer <your-access-token>`.

Sorting
-------

Use a `sort` parameter with a comma-separated list of the fields you want to sort by. Optionally, include  `-` (descending) before any field to order the results descending rather than ascending. Example: `GET https://api.bergems.org/api/v1/person?sort=last_name,-first_name`. The sorting is applied in the order that you specify.

Pagination
----------

Use the `limit` and `offset` parameters to pick which records you see. Example:

```
GET https://api.bergems.org/api/v1/person?limit=10
GET https://api.bergems.org/api/v1/person?offset=10&limit=10
GET https://api.bergems.org/api/v1/person?offset=20&limit=10
```

You should probably be using a `sort` as well, otherwise you may get inconsistent results.

Filtering
---------

TBD

Responses in general
====================

* All responses will have a `Content-Type: application/json` header.
* All responses will have the `Access-Control-Allow-Origin: *` header.
* All responses are UTF-8 encoded.

HTTP Status Codes
-----------------

If the request `Accept` header does not contain `application/json`, a 406 Not Acceptable will be returned.

By default, a request for any URI will result in a 404 status. If the requested URI exists or has the potential to exist (e.g., requesting `/api/v1/person/76`, where there may not actually be a Person 76), the status of 401 Unauthorized will be issued if the client does not present valid authentication. If the authentication is valid but authorization is not granted for the requested resource, a 403 Forbidden will be issued.

Next, query string parameters will be validated. If any parameters contain illegal values, a 400 Bad Request will be issued.

Once the requested action has been carried out, the final status determination will be made. If a request was made to a resource that does not exist (like Person 76 from above), a 404 Not Found will be returned.

If a new resource is created, a 201 Created will be issued, along with a `Location` header that specifies the URI for the newly-created resource. If an existing resource is returned and/or updated, a 200 OK will be returned. If a resource is deleted, 204 No Content will be returned.

If the server encounters an error processing the request, a 500 Internal Server Error will likely be issued, though another 5xx error may result.

Response Body
-------------

For a successful query, the response will simply be a JSON serialization of the result. When a single resource is requested, updated, or created, the response will be a JSON object representation of that object. For example,

* `GET https://api.bergems.org/api/v1/person/1`,
* `POST https://api.bergems.org/api/v1/person`, and
* `PUT https://api.bergems.org/api/v1/person/` might all result in:

```javascript
{
  "id": 1,
  "first_name": "Malcolm",
  "last_name": "Reynolds"
}
```

When a resource is deleted, the response body will be empty if successful.

When a collection of objects is returned, the root of the JSON document will be an array that contains the resulting objects.

Error Responses
---------------

If an error occurs, and the HTTP status code is not 2xx, the response body will be a JSON object with a `message` property. This will be a string that describes the error encountered.