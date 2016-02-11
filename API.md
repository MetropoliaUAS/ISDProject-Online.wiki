# For Android

## Login
send POST request to `/login` with parameters:
* `email`
* `password`

**Make sure that this an ajax request**, meaning, the header of the request needs a `X-Requested-With` with a value of `XMLHttpRequest`.
The body of the request can be anything (has to be verified, but Laravel is supposed to be able to handle any of them).


##### Response
Returns a HTTP Status code 200 if successful, `401` if bad credentials and `429` if too many attempts have been made.




## Logout
GET request to `logout`
_Don't pay attention to the response, beside if you get a `500 Internal Server Error` then you should be worried, else not_




## Products
send GET request to `/api/products`

#### Response
Returns a list of products with the sensors and generic ones details.

    [
        {
            "id": "0601E779AC00",
            "version": "0.1",
            "sensors": [
                {
                    "id": 13,
                    "generic_sensor_id": 1,
                    "product_id": "0601E779AC00",
                    "created_at": "2016-01-19 00:10:45",
                    "updated_at": "2016-01-19 00:10:45",
                    "generic_sensor": {
                        "id": 1,
                        "alias": "Accelerometer",
                        "name": "ADXL330 Analog Devices Accelerometer",
                        "symbol": "",
                        "unit": "G",
                        "range": "",
                        "producer": "",
                        "created_at": "2016-01-19 00:10:45",
                        "updated_at": "2016-01-19 00:10:45"
                    }
                },
                {
                    "id": 14,
                    "generic_sensor_id": 2,
                    "product_id": "0601E779AC00",
                    "created_at": "2016-01-19 00:10:45",
                    "updated_at": "2016-01-19 00:10:45",
                    "generic_sensor": {
                        "id": 2,
                        "alias": "Humidity",
                        "name": "BME280 Bosch combined humidity and pressure sensor",
                        "symbol": "",
                        "unit": "",
                        "range": "",
                        "producer": "",
                        "created_at": "2016-01-19 00:10:45",
                        "updated_at": "2016-01-19 00:10:45"
                    }
                },
                {
                    "id": 15,
                    "generic_sensor_id": 3
                    // ...
                },
                {
                    "id": 16,
                    "generic_sensor_id": 4
                    // ...
                }
            ]
        }
    ]




## Samplings
send a GET request to `/api/samplings/show/{productId}` with parameters:
* None: all the samplings for the product of the current day will be returned
* `start`: period from the start date to now
* `end`: coupled with `start`, you specify a period
* `date`: samplings for the specified date
* `limit`: limit the number of returned samples
* `generic_sensor_id`: get the samples for a specific "generic" sensor.

**NOTE**: the limit of return is 1000! Even if your give a bigger `limit` parameter. (If you have anything to say about this restriction, use hipchat or create an issue)


#### Response
Example of a successful request, status code `200`:

    [
        {
            "id": 1011,
            "sensor_id": 14,
            "generic_sensor_id": 2,
            "sampled": 26.79,
            "created_at": "2016-01-17 23:50:45"
        },
        {
            "id": 5331,
            "sensor_id": 16,
            "generic_sensor_id": 4,
            "sampled": 21.81,
            "created_at": "2016-01-17 23:50:45"
        }
    ]

If the product is not found or not associated with the logged in user, it will return a `404 Not Found`.
(Need to write description for validation exception.)