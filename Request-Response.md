
### Description

**Responses**

An API specification needs to specify the responses for all API operations. Each operation must have at least one response defined, usually a successful response. A response is defined by its HTTP status code and the data returned in the response body and/or headers. 

An API can respond with various media types. JSON is the most common format for data exchange, but not the only one possible. It contains
* **HTTP Status Codes** -Under responses, each response definition starts with a status code, such as 200 or 404. An operation typically returns one successful status code and one or more error statuses.
* **Response Body** - The schema keyword is used to describe the response body.
Here response body defines _Success Status_, _Message_, _Error(if any)_ and _Data_.

![ResponseBody](https://user-images.githubusercontent.com/65208936/139054075-66c27566-489d-4055-9a95-fa2c0f1663eb.png)

**Request Body**

The POST, PUT and PATCH requests can have the request body (payload), such as JSON or XML data. In Swagger terms, the request body is called a body parameter. 
Many APIs transmit data as an object, such as JSON. Schema for an object should specify _type: object_ and properties for that object. For example, the
Event/POST operation with this JSON body:

![RequestBody](https://user-images.githubusercontent.com/65208936/139054574-d48d12e4-019b-4612-ab4c-1dfc7eea5ebe.png)

Here we take SampleEntityDTO object as a request and it will return ResponseEntity as a response. 

![RequestBody](https://user-images.githubusercontent.com/65208936/139204043-95548e6a-ebfb-4de0-99fe-d9fc39170d2d.png)












