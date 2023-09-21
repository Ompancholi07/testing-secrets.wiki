# API Documentation

Welcome to the documentation for our API. This document provides detailed information about the endpoints, request methods, parameters, and response formats for our API.

## Table of Contents

- [Introduction](#introduction)
- [Authentication](#authentication)
- [Endpoints](#endpoints)
  - [synthesia-automation](#endpoint-1)
  - [disable-menu](#endpoint-2)
- [Error Handling](#error-handling)
- [Sample Requests and Responses](#sample-requests-and-responses)
- [Versioning](#versioning)
- [Rate Limits](#rate-limits)
- [Conclusion](#conclusion)

## Introduction

Provide a brief introduction to your API, its purpose, and any key features.

## Authentication

Explain how users can authenticate with your API, whether it uses API keys, OAuth, or another method.

## Endpoints

Here we are working on demo documentation of synthesia API and disable-menu API

### [synthesia-automation](#endpoint-1)

#### `POST /(https://api.synthesia.io/v2/videos)`

This API is used for video creation using synthesia feature.

##### Request

- **URL:** `/https://api.synthesia.io/v2/videos`
- **Method:** `POST`
- **Parameters:**
  - Parameter 1: 
```
{
    "test": true,
    "input": [{
        "scriptText": "Hi, this is demo from OM",
        "avatar": "laura_costume1_cameraA",
        "background": "warm_white"
    }],
     "soundtrack": "urban"
}
```

##### Response

- **Status Code:** 200 OK
- **Response Body:** 
```
{
    "createdAt": 1695288113,
    "id": "2cc145e4-dc88-4859-9726-039e9e428326",
    "lastUpdatedAt": 1695288113,
    "status": "in_progress",
    "visibility": "private"
}
```

### [disable-menu API](#endpoint-2)

#### `PUT /https://dev-api.videomagic.app/disable-menu/`

Description of what this endpoint does.

##### Request

- **URL:** `/https://dev-api.videomagic.app/disable-menu/`
- **Method:** `PUT`
- **Parameters:** 
  - Parameter 1: 
```
{
    "id": "4e4cb2f5-90ee-4565-9d71-64ec4bae2d4e",
    "value": 1
}
```

##### Response

- **Status Code:** 201 Created
- **Response Body:** 
```
{
        status: "success",
        message: "Record updated successfully",
        data: Record with id :4e4cb2f5-90ee-4565-9d71-64ec4bae2d4e is updated
      };
```


## Sample Requests and Responses

Provide some sample API requests and responses to help users understand how to use your API effectively.

## Versioning

Explain your API versioning strategy and how users can specify the API version they want to use.

## Rate Limits

Describe any rate limiting or usage restrictions for your API.

## Conclusion

Wrap up the documentation with any additional information or closing remarks.

---

Thank you for using our API! If you have any questions or need further assistance, please don't hesitate to contact our support team at [support@example.com](mailto:support@example.com).
