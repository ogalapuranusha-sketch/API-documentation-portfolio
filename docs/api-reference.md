# API Reference

## Overview
This API reference provides detailed information about the Employee Management API endpoints, including HTTP methods, endpoint paths, authentication requirements, request parameters, request bodies, successful responses, and error responses. It helps developers construct valid API requests and interpret API responses.

## Base URL
All API requests use the following illustrative base URL:
```http
https://api.example.com
```
Replace this URL with the actual API base URL provided by
your API administrator.

## Authentication
The Employee Management API uses HTTP bearer authentication. All API requests must include a valid bearer token in the `Authorization` header. 
```http
Authorization: Bearer <token>
```
Replace `<token>` with your valid bearer token.  

If the bearer token is missing or invalid, the API returns a `401 Unauthorized` error response. 

For information on obtaining a bearer token and authenticating
API requests, see [Authentication](authentication.md).

For authentication error details, see [Error Handling](errors.md).

## Endpoints

|Endpoint|HTTP Method|Endpoint Path|
|---|---|---|
|[Retrieve Employee by ID](#retrieve-employee-by-id)|GET|`/api/v2/employees/{employeeId}`|
|[Search Employees](#search-employees)|GET|`/api/v2/employees`|
|[Create Employee](#create-employee)|POST|`/api/v2/employees`|
|[Update Employee](#update-employee)|PATCH|`/api/v2/employees/{employeeId}`|
|[Delete Employee](#delete-employee)|DELETE|`/api/v2/employees/{employeeId}`|


### Retrieve employee by ID

#### HTTP method and endpoint path
This endpoint uses the `GET` HTTP method to retrieve details of a specific employee using their unique employee ID.  
```http  
GET /api/v2/employees/{employeeId}
```

#### Path parameters
|Parameter|Type|Required|Constraints|Description|
|----|----|---|----|----|
|`employeeId`|integer|Yes|Minimum: 1|Unique identifier of the employee to retrieve.|

#### Request example
```bash
curl -sS -X GET "https://api.example.com/api/v2/employees/1058" \
-w "\nHTTP Status: %{http_code}\n" \
-H "Authorization: Bearer <token>" \
-H "Accept: application/json" 
```

- Replace `https://api.example.com` with the actual API base URL.
- Replace `1058` with a valid employee ID.
- Replace `<token>` with a valid bearer token.

#### Successful response
A successful request returns the HTTP status code `200 OK`.  
The response body contains the requested employee details in JSON format. 
Example response:
```json
{
  "employeeId": 1058,
  "firstName": "Anita",
  "lastName": "Sharma",
  "email": "anita@example.com",
  "department": "Engineering",
  "status": "active"
}
```

#### Response fields

|Field|Type|Description|
|---|---|----|
|`employeeId`| integer| Unique employee ID. Must be a positive integer.|
|`firstName`|string| First name of the employee.|
|`lastName`| string| Last name of the employee.|
|`email`|string| Email address of the employee in valid email format.|
|`department`|string| Department to which the employee belongs. Allowed values: `Engineering`, `HR`, `Finance`, `Marketing`.|
|`status`|string|Current status of the employee. Allowed values: `active`, `inactive`.|

#### Error responses
|HTTP Status| Error|Cause|Resolution|
|---|---|---|---|
|`400`|Bad Request|The employee ID is invalid.| Provide a valid employee ID that is a positive integer.|
|`401`|Unauthorized|The bearer token is missing or invalid.|Provide a valid bearer token in the `Authorization` header.|
|`404`| Not Found| The requested employee does not exist in the system.| Provide the ID of an existing employee.| 
|`500`|Internal Server Error| An unexpected internal server error occurred while processing the request.| Retry the request later. If the error persists, contact the API administrator.|

For more information, see [Error Handling](errors.md).

### Search employees

#### HTTP method and endpoint path
Retrieves a paginated list of employees with optional filtering,
searching and sorting.
```http  
GET /api/v2/employees
```
#### Query parameters
|Parameter|Type|Required|Constraints|Description|
|---|---|---|---|---|
|`department`|string|No|Allowed values: `Engineering`, `HR`, `Finance`, `Marketing`|Filter by department.|
|`status`|string|No|Allowed values: `active`, `inactive`| Filter by employee status.|
|`search`|string|No|Minimum Length: 2, Maximum Length: 100|Case-insensitive partial search across first name, last name, and email.|
|`page`|integer|No|Minimum: 1; Default: 1|Page number.|
|`pageSize`|integer|No| Minimum: 1, Maximum: 100; Default: 20|Number of employees per page.|
|`sortBy`|string|No|Allowed values: `employeeId`, `firstName`, `lastName`, `department`. Default: `employeeId` |Field used for sorting.|
|`sortOrder`|string|No|Allowed values: `asc`, `desc`. Default: `asc`| Sort direction.|

#### Request example

```bash
curl -sS -X GET "https://api.example.com/api/v2/employees?department=Engineering&status=active&page=1&pageSize=2&sortBy=employeeId&sortOrder=asc" \
-w "\nHTTP Status: %{http_code}\n" \
-H "Authorization: Bearer <token>" \
-H "Accept: application/json"
```

- Replace `https://api.example.com` with the actual API base URL.
- Modify or omit the optional query parameters as needed.
- Replace `<token>` with a valid bearer token.

#### Filtering and sorting behavior

- If no filters are provided, employees from all departments
  and statuses are returned.
- Multiple filters are combined using AND logic.
- Filtering and sorting are applied before pagination.
- If multiple employees have the same value for `sortBy`,
  the results are sorted by `employeeId` in ascending order
  as a secondary sorting criterion.

#### Successful response
A successful request returns the HTTP status code `200 OK`. The response body contains a list of matching employees and pagination metadata.
```json
{
    "employees": [
        {
            "employeeId": 1058,
            "firstName": "Anita",
            "lastName": "Sharma",
            "email": "anita@example.com",
            "department": "Engineering",
            "status": "active"
        },
        {
            "employeeId": 1062,
            "firstName": "Anjali",
            "lastName": "Rao",
            "email": "anjali@example.com",
            "department": "Engineering",
            "status": "active"  
        }
    ],
    "pagination": {
        "page": 1,
        "pageSize": 2,
        "totalItems": 12,
        "totalPages": 6,
        "hasNextPage": true,
        "hasPreviousPage": false
    }
}
```
**Example: No matching employees**  
If no employees match the search criteria, the API returns `200 OK` with an empty `employees` array and sets
`totalItems` and `totalPages` to `0`.
```json
{
    "employees": [],
    "pagination":
    {
        "page": 1,
        "pageSize": 20,
        "totalItems": 0,
        "totalPages": 0,
        "hasNextPage": false,
        "hasPreviousPage": false
    }
}
```
If the requested page exceeds the available pages, the API returns `200 OK` with an empty `employees` array instead of `404 Not Found`.

#### Response fields

##### Top-level response fields
|Field|Type|Description|
|---|---|---|
|`employees`|array of objects|List of employees matching the search criteria on the requested page.|
|`pagination`|object| Pagination metadata for the search results.|

##### Employee object fields
|Field|Type|Description|
|---|---|----|
|`employeeId`| integer| Unique employee ID. Must be a positive integer.|
|`firstName`|string| First name of the employee.|
|`lastName`| string| Last name of the employee.|
|`email`|string| Email address of the employee.|
|`department`|string| Department to which the employee belongs.|
|`status`|string|Current status of the employee. Allowed values: `active`, `inactive`.|

##### Pagination object fields
|Field|Type|Description|
|---|---|---|
|`page`|integer|Page number.|
|`pageSize`|integer|Number of employees per page.|
|`totalItems`|integer|Total number of matching employees across all pages.|
|`totalPages`|integer|Total number of pages required to display all matching employees.|
|`hasNextPage`|boolean|`true` if the next page exists.|
|`hasPreviousPage`|boolean| `true` if the earlier page exists.|

#### Error responses
|HTTP Status| Error|Cause|Resolution|
|---|---|---|---|
|`400`|Bad Request|Invalid query parameters.|Verify that the query parameter values satisfy the documented constraints and allowed values.|
|`401`|Unauthorized|The bearer token is missing or invalid.|Provide a valid bearer token in the `Authorization` header.|
|`500`|Internal Server Error| An unexpected internal server error occurred while processing the request.| Retry the request later. If the error persists, contact the API administrator.|

For more information, see [Error Handling](errors.md).

### Create employee

#### HTTP method and endpoint path
Creates a new employee record in the system.

```http
POST /api/v2/employees
```
#### Request Headers
|Header|Required|Value|Description|
|---|---|---|---|
|`Authorization`|Yes|`Bearer <token>`| Authenticates the API request.|
|`Content-Type`|Yes|`application/json`|Specifies the request body format.|
|`Accept`| No|`application/json`|Specifies the preferred response body format.|

#### Request body
The request body is required and must be provided in JSON
format.

```json
{
    "firstName": "Anita",
    "lastName": "Sharma",
    "email": "anita@example.com",
    "department": "Engineering",
    "employmentType": "full-time",
    "phone": "+919876543210",
    "managerId": 1050
}
```
#### Request body fields

|Field|Type|Required|Constraints|Description|
|---|---|---|---|---|
|`firstName`|string|Yes|-|First name of the employee.|
|`lastName`|string|Yes|-|Last name of the employee.|
|`email`|string|Yes|Valid email format; must not already be registered.|Email address of the employee.|
|`department`|string|Yes|Allowed values: `Engineering`, `HR`, `Finance`, `Marketing`|Department to which the employee belongs.|
|`employmentType`|string|Yes|Allowed values: `full-time`, `part-time`|Employment type of the employee.|
|`phone`|string|No|-|Contact number of the employee.|
|`managerId`|integer|No|Minimum: 1; must identify an existing employee.|Unique identifier of the employee's manager.|

#### Request example

```bash
curl -sS -X POST "https://api.example.com/api/v2/employees" \
-w "\nHTTP Status: %{http_code}\n" \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json" \
-H "Accept: application/json" \
-d '{
    "firstName": "Anita",
    "lastName": "Sharma",
    "email": "anita@example.com",
    "department": "Engineering",
    "employmentType": "full-time",
    "phone": "+919876543210",
    "managerId": 1050
   }'
```

- Replace `https://api.example.com` with the actual API base URL.
- Replace `<token>` with a valid bearer token.
- Replace the sample request body values with the actual employee details.

#### Successful response
A successful API request returns HTTP status code `201 Created`. The response body contains the newly created employee record details in JSON format.
```json
{
    "employeeId": 1058,
    "firstName": "Anita",
    "lastName": "Sharma",
    "email": "anita@example.com",
    "department": "Engineering",
    "status": "active"
}
```
#### Response fields
|Field|Type|Description|
|---|---|---|
|`employeeId`|integer|Employee's unique identifier. Must be a positive integer.|
|`firstName`|string|First name of the employee.|
|`lastName`|string|Last name of the employee.|
|`email`|string|Email address of the employee in valid email format.|
|`department`|string|Department to which the employee belongs. Allowed values: `Engineering`, `HR`, `Finance`, `Marketing`.|
|`status`|string|Current status of the employee. Allowed values: `active`, `inactive`.|

#### Error responses
|HTTP Status| Error|Cause|Resolution|
|---|---|---|---|
|`400`|Bad Request|Required fields are missing or the request contains invalid input. | Verify that all required fields are provided and that the request data satisfies the documented constraints and allowed values.|
|`401`|Unauthorized|The bearer token is missing or invalid.|Provide a valid bearer token in the `Authorization` header.|
|`409`|Conflict|The supplied email address is already registered to another employee. |Provide an email address that is not already registered.|
|`422`|Unprocessable Content| The supplied `managerId` does not identify an existing employee.| Provide the ID of an existing employee or omit the optional `managerId` field. |
|`500`|Internal Server Error| An unexpected internal server error occurred while processing the request.|Check whether the employee record was created before retrying the request. If the error persists, contact the API administrator.|

For more information, see [Error Handling](errors.md).

### Update employee

#### HTTP method and endpoint path
Partially updates an existing employee record. Only fields included in the request body are updated. Omitted fields remain unchanged.

```http
PATCH /api/v2/employees/{employeeId}
```
#### Path parameters
|Parameter|Type|Required|Constraints|Description|
|----|----|---|----|----|
|`employeeId`|integer|Yes|Minimum: 1|Unique identifier of the employee. Must be a positive integer.|

#### Request headers
|Header|Required|Value|Description|
|---|---|---|---|
|`Authorization`|Yes|`Bearer <token>`| Authenticates the API request.|
|`Content-Type`|Yes|`application/json`|Specifies the request body format.|
|`Accept`| No|`application/json`|Specifies the preferred response body format.|

#### Request body
The request body is required and must be provided in JSON
format. It must contain at least one field to update.
```json
{
    "department": "Finance",
    "phone": "+919876543210",
    "managerId": 1050
}
```
#### Request body fields

|Field|Type|Required|Nullable|Constraints|Description|
|---|---|---|---|---|----|
|`firstName`|string|No|No|-|First name of the employee.|
|`lastName`|string|No|No|-|Last name of the employee.|
|`email`|string|No|No|Valid email format; must not be registered to another employee.|Email address of the employee.|
|`department`|string|No|No|Allowed values: `Engineering`, `HR`, `Finance`, `Marketing`|Department to which the employee belongs.|
|`employmentType`|string|No|No|Allowed values: `full-time`, `part-time`|Employment type of the employee.|
|`status`|string|No|No|Allowed values: `active`, `inactive`|Current status of the employee.|
|`phone`|string|No|Yes|-|Contact number of the employee.|
|`managerId`|integer|No|Yes|If non-null, minimum: 1; must identify an existing employee.|Unique identifier of the employee's manager.|

#### Update behavior

- Set `phone` to `null` to clear the existing phone number.
- Set `managerId` to `null` to remove the existing manager assignment.
- Non-nullable fields must not be set to `null`.

Example request body to clear the phone number and remove
the manager assignment:

```json
{
    "phone": null,
    "managerId": null
}
```

#### Request example

```bash
curl -sS -X PATCH "https://api.example.com/api/v2/employees/1058" \
-w "\nHTTP Status: %{http_code}\n" \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json" \
-H "Accept: application/json" \
-d '{
    "department": "Finance",
    "phone": "+919876543210",
    "managerId": 1050
   }'
```

- Replace `https://api.example.com` with the actual API base URL.
- Replace `1058` with the ID of the employee to be updated.
- Replace `<token>` with a valid bearer token.
- Replace the sample request body values with the actual employee details.


#### Successful response
A successful request returns HTTP status code `200 OK`. The response body contains the updated employee record in JSON format.

```json
{
    "employeeId": 1058,
    "firstName": "Anita",
    "lastName": "Sharma",
    "email": "anita@example.com",
    "department": "Finance",
    "status": "active"
}
```
#### Response fields
|Field|Type|Description|
|---|---|---|
|`employeeId`|integer|Employee's unique identifier. Must be a positive integer.|
|`firstName`|string|First name of the employee.|
|`lastName`|string|Last name of the employee.|
|`email`|string|Email address of the employee in valid email format.|
|`department`|string|Department to which the employee belongs. Allowed values: `Engineering`, `HR`, `Finance`, `Marketing`.|
|`status`|string|Current status of the employee. Allowed values: `active`, `inactive`.|

#### Error responses
|HTTP Status| Error|Cause|Resolution|
|---|---|---|---|
|`400`|Bad Request|The employee ID or request body is invalid.| Provide a valid employee ID as a positive integer and at least one field to update. Ensure that the request data satisfies the documented constraints.|
|`401`|Unauthorized|The bearer token is missing or invalid.|Provide a valid bearer token in the `Authorization` header.|
|`404`| Not Found| The requested employee does not exist.| Verify that the employee ID identifies an existing employee.| 
|`409`|Conflict|The supplied email address already belongs to another employee.|Provide an email address that does not already belong to another employee.|
|`422`|Unprocessable Content|The supplied non-null `managerId` does not identify an existing employee.|Provide the ID of an existing employee or omit the optional `managerId` field. To remove the manager assignment, set `managerId` to `null`.|
|`500`|Internal Server Error| An unexpected internal server error occurred while processing the request.|Check whether the requested changes were applied before retrying the request. If the error persists, contact the API administrator.|

For more information, see [Error Handling](errors.md).

### Delete employee

#### HTTP method and endpoint path
Permanently deletes an existing employee record using its unique employee ID.

```http
DELETE /api/v2/employees/{employeeId}
```
#### Path parameters
|Parameter|Type|Required|Constraints|Description|
|----|----|---|----|----|
|`employeeId`|integer|Yes|Minimum: 1|Unique identifier of the employee. Must be a positive integer.|

#### Request headers
|Header|Required|Value|Description|
|---|---|---|---|
|`Authorization`|Yes|`Bearer <token>`| Authenticates the API request.|
|`Accept`| No|`application/json`|Specifies the preferred response body format.|

#### Deletion behavior

- The DELETE operation permanently deletes both active and inactive employee records.
- This operation does not require a request body.
- Employees assigned as managers to other employees cannot be deleted.
- Remove or reassign the manager assignments of the dependent employees before attempting to delete the manager.
- Subsequent retrieval or deletion requests for the deleted employee return `404 Not Found`.


#### Request example

```bash
curl -sS -X DELETE "https://api.example.com/api/v2/employees/1058" \
-w "\nHTTP Status: %{http_code}\n" \
-H "Authorization: Bearer <token>" \
-H "Accept: application/json"
```  

- Replace `https://api.example.com` with the actual API base URL.
- Replace `1058` with the ID of the employee to be deleted.
- Replace `<token>` with a valid bearer token.

#### Successful response
A successful request returns HTTP status code `204 No Content`. The employee record is deleted. No response body is returned.

#### Error responses
|HTTP Status| Error|Cause|Resolution|
|---|---|---|---|
|`400`|Bad Request|The employee ID is invalid.| Provide a valid employee ID. Must be a positive integer.|
|`401`|Unauthorized|The bearer token is missing or invalid.|Provide a valid bearer token in the `Authorization` header.|
|`404`| Not Found| The requested employee does not exist.| Verify that the employee ID identifies an existing employee.| 
|`409`|Conflict|The employee is assigned as a manager to other employees.|Remove or reassign the existing manager assignments before retrying the deletion request.|
|`500`|Internal Server Error| An unexpected internal server error occurred while processing the request.|Check whether the employee record was deleted before retrying the request. If the error persists, contact the API administrator.|

For more information, see [Error Handling](errors.md).


