# Service Contracts

## Authentication Service

### Login

#### **Endpoint**: `POST /auth/login`

#### **Description**:

Authenticates existing user and sets an HTTP-Only cookie with a token.

#### **Request Body**

```
{
    "username" : "example user",
    "password" : "password123"
}
```

#### **Response**

```
{"message" : "User logged in successfully"}
```

### Register

#### **Endpoint**: `POST /auth/register`

#### **Description**:

Creates a new user and sets an HTTP-Only cookie with a token.

#### **Request Body**

```
{
    "username" : "New user",
    "email" : "newuser@email.com",
    "password" : "password123"
}
```

#### **Response**

```
{"message" : "User registered successfully"}
```

## Discovery Service

### Bestiary

#### Endpoint: `GET /discover/bestiary`

#### Description:

Returns a list of animals that are identifiable by the AI model.

#### Response

```
{
    "success" : true,
    "message" : "Animals retrieved successfully",
    "data" : [
        {"id": 1, "name": "Rhino"},
        {"id": 2, "name": "Elephant"},
        [ ... ]
    ]
}
```

### Map Sightings

_Requires_ `credentials: include` _when making the request_

#### Endpoint: `GET /discover/`

#### Description:

Fetches all past sightings for the current user as well as all public sightings of other users to display on a map.

#### Response

```
{
    "success" : true,
    "message" : "Successfully fetched all discoveries",
    "data" : [
        {
            "image_url": "animal.png",
            "animals": ["Impala", "Warthog", ...],
            "geolocation_long": 24.35728,
            "geolocation_lat": -13.34566
        },
        { ... }
    ]
}
```

## Sightings Service

### Identify Animal

_Requires_ `credentials: include` _when making the request_

#### Endpoint: `POST /sightings/`

#### Description:

Uses an AI model to identify animals in an uploaded image

#### Request Body

_Content-Type: multipart/form-data_  
|Field|Value|Description|
|-----|-----|-----------|
|file|_uploaded image_|User uploaded image|
|longitude|53.12345|Longitude of where the image was taken/uploaded|
|latitude|12.34567|Latitude of where the image was taken/uploaded|

#### Response

```
{
    "success": true,
    "message": "Successfully created new sighting",
    "data": {
        "image_url": "animal.png",
        "animal": "Giraffe",
        ...
    }
}
```

### Fetch Sighting

#### Endpoint: `GET /sightings/:id`

#### Description:

Fetches the details for the specified sighting

#### Response

```
{
    "success": true,
    "message": "Sighting retrieved successfully",
    "data": {
        "image_url": "animal.png",
        "animal": "Giraffe",
        ...
    }
}
```

### Fetch User History

_Requires_ `credentials: include` _when making the request_

#### Endpoint: `GET /sightings/history`

#### Description

Fetches all of the current user's past sightings

#### Response

```
{
    "success": true,
    "message": "Sighting history retrieved successfully",
    "data": [
        {
            "image_url": "animal.png",
            "animal": "Giraffe",
            ...
        },
        { ... }
    ]
}
```
