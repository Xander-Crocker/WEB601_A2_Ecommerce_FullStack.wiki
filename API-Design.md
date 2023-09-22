# Register
Creates a user and session.

## URL
`/api/user/register`

## Method:
`POST`
  
## URL Params
None

## Data Params

| Param      | Type     |
| ---------- | -------- |
| `username` | `string` |
| `name` | `string` |
|     `email`       | `string` |
|   `password`         |    `string`      |

## Success Response

| Code  | Content       |
|:----- | ------------- |
| [`201 Created`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201) | `{ message : 'User registration successful.' }` |

## Error Response

| Code                                                                              | Content                                                              |
|:--------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| [`409 Conflict`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409) | `{ error : "User registration unsuccessful. User already exists." }` |
| [`400 Bad Request`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400) | `{ error : "User registration failed. Please try again." }`          |
|[`500 Internal Server Error`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500) | `{ error : "Something went wrong on our end. Please try again." }`|

| Code                                                                              | Content                                                        |
|:--------------------------------------------------------------------------------- | -------------------------------------------------------------- |

## Sample Call

  ```javascript
   await fetch('/api/user/register', {
        method: "POST",
        mode: "cors",
        cache: "no-cache",
        credentials: "same-origin",
        headers: {
            "Content-Type": "application/json"
        },
        redirect: "follow",
        referrerPolicy: "same-origin",
        body: JSON.stringify(data),
    });
  ```








--- 
# Update
Updates a user's password.

## URL
`/api/user/update/:username`

## Method:
`PUT`
  
## URL Params

| Param      | Type     |
| ---------- | -------- |
| `username` | `string` |
## Data Params

| Param      | Type     |
| ---------- | -------- |
|   `password`         |    `string`      |

## Success Response

| Code  | Content       |
|:----- | ------------- |
| [`201 Created`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201)  | `{ message : 'User password changed successfully.' }` |

## Error Response
| Code                                                                              | Content                                                        |
|:--------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| [`401 Unauthorized`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401) | `{ error : "Your credentials are currently not authorized." }` |
| [`404 Not Found`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404) | `{ error : "Not found. User doesn't exist." }` |
|[`500 Internal Server Error`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500) | `{ error : "Something went wrong on our end. Please try again." }`|

## Sample Call

  ```javascript
   await fetch('/api/user/update/'.concat(username), {
        method: "POST",
        mode: "cors",
        cache: "no-cache",
        credentials: "same-origin",
        headers: {
            "Content-Type": "application/json"
        },
        redirect: "follow",
        referrerPolicy: "same-origin",
        body: JSON.stringify(data),
    });
  ```











---
# Delete
Deletes a user.

## URL
`/api/user/delete/:username`

## Method:
`DELETE`
  
## URL Params

| Param      | Type     |
| ---------- | -------- |
| `username` | `string` |

## Data Params
None


## Success Response

| Code  | Content       |
|:----- | ------------- |
|  [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)  | `{ message : 'User deleted successfully.' }` |

## Error Response
| Code                                                                              | Content                                                        |
|:--------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| [`401 Unauthorized`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401) | `{ error : "Your credentials are currently not authorized." }` |
| [`404 Not Found`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404) | `{ error : "Not found. User doesn't exist." }` |
|[`500 Internal Server Error`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500) | `{ error : "Something went wrong on our end. Please try again." }`|

## Sample Call

  ```javascript
   await fetch('/api/user/delete/'.concat(username), {
        method: "DELETE",
    });
  ```










---
# Login
Authenticates a user login and returns a JSON Web Token.

## URL
`/api/user/login`

## Method:
`POST`
  
## URL Params
None

## Data Params

| Param      | Type     |
| ---------- | -------- |
| `username` | `string` |
| `password` | `string` |

## Success Response

| Code  | Content                                                |
|:----- | ------------------------------------------------------ |
| [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200) | `message: 'User login successful.'` |

## Error Response

| Code               | Content                |
|:------------------ | ---------------------- |
| [`404 Not Found`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404) | `{ error : "Login unsuccessful. User doesn't exist." }` |
| [`401 Unauthorized`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401)|  `{ error : "Login unsuccessful. Invalid credentials." }`|
|[`500 Internal Server Error`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500) | `{ error : "Something went wrong on our end. Please try again." }`|

## Sample Call

  ```javascript
   await fetch('/api/user/login', {
        method: "POST",
        mode: "cors",
        cache: "no-cache",
        credentials: "same-origin",
        headers: {
            "Content-Type": "application/json"
        },
        redirect: "follow",
        referrerPolicy: "same-origin",
        body: JSON.stringify(data),
    });
  ```








---
# Logout
Deletes a user's session

## URL
`/api/user/logout/:username`

## Method:
`DELETE`
  
## URL Params
None

## Data Params

| Param      | Type     |
| ---------- | -------- |
| `username` | `string` |


## Success Response

| Code  | Content       |
|:----- | ------------- |
| [`204 No Content`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204) | `{ message : 'Logout successful.' }` |

## Error Responses

| Code                                                                                        | Content                                                            |
|:------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [`401 Unauthorized`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401)          | `{ error : "Your credentials are currently not authorized." }`     |
| [`404 Not Found`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404) | `{ error : "Not found. User doesn't exist." }` |
| [`500 Internal Server Error`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500) | `{ error : "Something went wrong on our end. Please try again." }` |

## Sample Call

  ```javascript
   await fetch('/api/user/logout/', username, {
        method: "GET",
    });
  ```

