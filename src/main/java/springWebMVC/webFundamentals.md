## Client-Server Architecture

Client-Server Architecture is a distributed computing model in which an application is divided into two primary components:
- **Client:** Initiates requests and consumes services. It is responsible for user interaction and presenting data.
- **Server:** Receives requests, executes business logic, interacts with databases or external services, and returns responses.
  The client and server communicate over a network using predefined communication protocols, primarily HTTP/HTTPS in web applications.

Example:

When a user logs into an application:
1. Browser sends login credentials to the backend server.
2. Server validates the credentials.
3. Server interacts with the database to verify the user.
4. Server generates an appropriate response.
5. Browser displays the result.

## HTTP Request and Response

HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between clients and servers.

It follows a request-response communication model:
- Client sends an HTTP request.
- Server processes the request.
- Server returns an HTTP response.
  HTTP is stateless, meaning each request is independent at the protocol level.

HTTPS is HTTP communication secured using TLS (Transport Layer Security).

### HTTP Request
An HTTP request is a message sent by a client to a server to perform an operation on a resource.

```java
GET /api/users/101 HTTP/1.1
Host: example.com
Accept: application/json
Authorization: Bearer <token>
```
![img.png](img.png)

| Component | Description | Example |
|---|---|---|
| Request Line | Contains method, request target, and HTTP version. | `GET /users HTTP/1.1` |
| Headers | Additional metadata about the request. | `Content-Type: application/json` |
| Blank Line | Separates headers from the body. | Empty line |
| Body | Contains data sent to the server, when applicable. | JSON payload |

#### B. Request Headers
Headers provide additional information about the request.

| Header | Purpose | Example |
|---|---|---|
| Host | Identifies the target host (HTTP/1.1). | `Host: example.com` |
| Accept | Specifies acceptable response formats. | `Accept: application/json` |
| Content-Type | Specifies request body format. | `Content-Type: application/json` |
| Authorization | Sends authentication credentials. | `Authorization: Bearer token` |
| User-Agent | Identifies client software. | `User-Agent: Chrome` |
| Cookie | Sends stored cookies. | `Cookie: sessionId=123` |
| Accept-Language | Specifies preferred languages. | `Accept-Language: en-US` |

#### C. Request Body
The request body contains data sent by the client to the server.

Example:
```
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json

{
"name": "John",
"email": "john@example.com"
}
```

### HTTP Response
An HTTP response is a message sent by the server to the client after processing an HTTP request.

Example:
```json
HTTP/1.1 200 OK
Content-Type: application/json

{
"id": 101,
"name": "John",
"email": "john@example.com"
}
```
![img_1.png](img_1.png)

| Component | Description | Example |
|---|---|---|
| Status Line | Contains HTTP version, status code, and reason phrase. | `HTTP/1.1 200 OK` |
| Headers | Contains metadata about the response. | `Content-Type: application/json` |
| Blank Line | Separates headers from the body. | Empty line |
| Body | Contains returned data, when applicable. | JSON response |

#### A. Status Line
Syntax:

    HTTP/VERSION STATUS_CODE REASON_PHRASE

Example:

    HTTP/1.1 200 OK

#### B. Response Headers
Common response headers:

| Header | Purpose | Example |
|---|---|---|
| Content-Type | Describes response body format. | `Content-Type: application/json` |
| Content-Length | Indicates body length in bytes. | `Content-Length: 150` |
| Cache-Control | Defines caching behavior. | `Cache-Control: no-cache` |
| Set-Cookie | Sends cookies to the client. | `Set-Cookie: sessionId=123` |
| Location | Specifies a resource location, commonly for redirects. | `Location: /users/101` |
| Access-Control-Allow-Origin | Controls allowed cross-origin access. | `Access-Control-Allow-Origin: *` |

#### C. Response Body
Contains the actual data returned by the server.

Example:

    {
    "id": 101,
    "name": "John",
    "email": "john@example.com"
    }

### HTTP Status Codes
Status codes indicate the result of processing an HTTP request.

There are five major categories.

| Category | Range | Meaning |
|---|---|---|
| 1xx | 100–199 | Informational |
| 2xx | 200–299 | Success |
| 3xx | 300–399 | Redirection |
| 4xx | 400–499 | Client Error |
| 5xx | 500–599 | Server Error |

### HTTP Codes

| Method | Purpose | CRUD | Request Body | Typical Response |
|---|---|---|---|---|
| GET | Retrieve a resource. | Read | No | 200 OK |
| POST | Create a resource or submit a processing request. | Create | Yes | 201 Created |
| PUT | Replace an existing resource or create one at a known URI. | Update | Yes | 200 OK / 204 No Content |
| PATCH | Partially update a resource. | Update | Yes | 200 OK / 204 No Content |
| DELETE | Remove a resource. | Delete | Usually No | 204 No Content / 200 OK |

#### PUT vs PATCH
One of the most important interview comparisons.

| Feature | PUT | PATCH |
|---|---|---|
| Purpose | Replaces the resource representation. | Partially modifies a resource. |
| Update Type | Complete replacement semantics. | Partial modification semantics. |
| Request Body | Usually contains the complete resource representation. | Usually contains only the fields to update or a patch document. |
| Idempotent | Yes. | Not guaranteed (depends on the patch operation). |
| Example | Update all user fields. | Update only the email field. |

### Query Parameters and Path Parameters

Query parameters and path parameters are two ways of passing information through a URL from a client to a server.

They are commonly used to identify resources, filter data, perform searches, and implement pagination.

Consider the following URLs:

```
GET /api/users/101
GET /api/users?role=ADMIN
GET /api/users/101/orders?status=DELIVERED
```
| Parameter Type | Example | Purpose |
|---|---|---|
| Path Parameter | `/users/101` | Identifies a specific resource. |
| Query Parameter | `/users?role=ADMIN` | Filters or modifies how resources are retrieved. |

A path parameter is a variable part of the URL path used to identify a particular resource or nested resource.

Example:

    GET /api/users/101


Here:
- /api/users identifies the resource collection.
- 101 identifies a specific user.