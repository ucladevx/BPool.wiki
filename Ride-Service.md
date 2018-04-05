# Types

## Ride
```json
{
    "id": {
        "description": "Unique identifier",
        "type": "string",
    },
    "driver_id": {
        "description": "Unique identifier related to a user id",
        "type": "string",
    },
    "car_id": {
        "description": "Unique identifier related to a car id",
        "type": "string",
    },
    "seats": {
        "description": "Number of seats available for a ride",
        "type": "integer",
        "exclusiveMinimum": 0
    },
    "start_dest_lat": {
        "description": "Ride starting longitude/latitude",
        "type": "float",
    },
    "start_dest_long": {
        "description": "Ride starting longitude/latitude",
        "type": "float",
    },
    "end_dest_lat": {
        "description": "Ride final longitude/latitude",
        "type": "float",
    },
    "end_dest_long": {
        "description": "Ride final longitude/latitude",
        "type": "float",
    },
    "start_date": {
        "description": "Date ride leaves for end destination",
        "type": "string",
        "format": "date-time in RFC3339 format"
    },
    "price_per_seat": {
        "description": "Cost for a seat in a ride",
        "type": "integer",
        "exclusiveMinimum": 0
    },
    "info": {
        "description": "Extra informaton pertaining to the ride",
        "type": "string"
    },
    "created_at": {
        "type": "string",
        "format": "date-time in RFC3339 format"
    },
    "updated_at": {
        "type": "string",
        "format": "date-time in RFC3339 format"
    }
}
```

# Endpoints

## List: GET /api/v1/rides/

**Response**
```json
{
    "rides": ["Ride"]
}
```

## Show: GET /api/v1/rides/:id

**Response**
```json
{
    "ride": "Ride"
}
```

## Create: POST /api/v1/rides

**Request**
```json
{
    "$schema": "http://json-schema.org/draft-07/schema",
    "properties": {
        "driver_id": {
            "description": "Unique identifier related to a user id",
            "type": "string",
        },
        "car_id": {
            "description": "Unique identifier related to a car id",
            "type": "string",
        },
        "seats": {
            "description": "Number of seats available for a ride",
            "type": "integer",
            "exclusiveMinimum": 0
        },
        "start_dest_lat": {
            "description": "10.10, ingestible by Google Maps API",
            "type": "float",
        },
        "start_dest_long": {
            "description": "10.10, ingestible by Google Maps API",
            "type": "float",
        },
        "end_dest_lat": {
            "description": "10.10, ingestible by Google Maps API",
            "type": "float",
        },
        "end_dest_long": {
            "description": "10.10, ingestible by Google Maps API",
            "type": "float",
        },
        "start_date": {
            "description": "",
            "type": "string",
            "format": "2018-04-04T15:00:00Z"
        },
        "price_per_seat": {
            "description": "15 (dollars)",
            "type": "integer",
            "exclusiveMinimum": 0
        },
        "info": {
            "description": "Extra informaton pertaining to the ride",
            "type": "string"
        }
    },
    "required": [
        "drive_id",
        "car_id",
        "seats",
        "start_dest_lat",
        "start_dest_long",
        "end_dest_lat",
        "end_dest_long",
        "start_date",
        "price_per_seat",
    ]
}
```

**Response**

Status Code: 201

```json
{
    "ride": "Rides"
}
```

## Create: PUT /api/v1/rides

**Request**

TODO

**Response**

Status Code: 201

```json
{
    "ride": "Ride"
}
```

## Delete: DELETE /api/v1/rides/:id

Status Code: 204
