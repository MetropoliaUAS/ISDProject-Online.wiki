# Webserver

## Introduction / Motivation
The task of the international project team is to develop a sensor system in a bulb. To manage and process all the measurement data for storage and review is the responsibility of the group Webserver.
_Communication tools …_

The group work can be separated into the following topics: Backend, API and Frontend. The Backend handles the data storage and functions to get or insert new data. The Application Interface Programming (API) represents several routines and interfaces to define the communication between the bulb devices, the data storage and Human-Machine-Interfaces. The Frontend provide a GUI, which allows the end-user to interact with the project and to display measured data. In the next chapters those topics are explained in detail and provides a general overview as well as basic understanding about the used methods and usability.


### Communication
During our first meeting in Finland, we had to choose how are we gonna communicate between Germany-Finland and in our working groups. Alain Schaller came up with HipChat as a proposition. We didn't have any proposition, so we went for it. 

HipChat is an online application to send instantaneous messages very easy to setup. Create a team, invite your team member, create rooms to communicate in groups, mention/tag some mate to be sure he is paying attention to one of your point and personal messages. You can also add add-ons to rooms, to connect your rooms with third-part applications. We added the github one in our team's room for example. We also use the Api access, so laravel forge can send us notification when the project is pushed in production.


### Workflow
For our workflow, we needed a service to share code, since it's our main task. So he didn't have to decide much and went straight for git. Then Joseph Hotchkiss create an organisation on github where we could after created a repository. This way, we have:
* all the code in one place
* version control
* issue tracker
* code comments
* wiki
* forks

And many other great functions.


## Backend

### Models
* Introducing models, include a picture of all models
* Short explanation about 1 or 2 models (User ->Location->Product)

### Routes and Controller
* Principle behind routes and controllers, where to find in laravel, mention auth and post/get
* Restful controller for models (one controller handles most of the work for one model)
* Overview of all Controller and one controller in detail: productsController
* (request validation)

## API
The API is the bridge between the product (raspberry PI with the sensors) and the different applications. 

Our API isn't really big, we only have to register the products, save the samplings from the sensors. After we just have to serve them samplings, first of all in our Android and web applications. And finally, return product informations for the logged in user.

We will register the product in our database right after it got internet access. So we are able to sample values from the sensors. 

# Product registration
To register the product, the raspberry will send a `POST` request to `/api/products/create` with the parameters:

    {
        "id": "60d54595e41f",
        "version": "0.1",
        "sensors": [1, 2, 3, 4, 5, 6, 7, 8]
    }

* the `id` being the product's mac address.
* the `sensors` being ids of the sensors the product has. Ids that are predefined by us in collaboration with the raspberry team.

    [
        {
            "id": 1,
            "alias": "Carbon-Dioxide",
            "name": "MD62",
            "symbol": "CO^2",
            "unit": "ppm",
        },
        {
            "id": 2,
            "alias": "Carbon-Monoxide",
            "name": "MQ7",
            "symbol": "CO",
            "unit": "ppm",
        },
        {
            "id": 3,
            "alias": "Volume",
            "name": "MAX4465",
            "symbol": "Vol",
            "unit": "dB",
        },
        {
            "id": 4,
            "alias": "Light intensity",
            "name": "TSL2561",
            "symbol": "Ev",
            "unit": "Lux",
        },
        {
            "id": 5,
            "alias": "Acceleration",
            "name": "ADXL330",
            "symbol": "a",
            "unit": "g",
        },
        {
            "id": 6,
            "alias": "Temperature",
            "name": "BME280",
            "symbol": "T",
            "unit": "°C",
        },
        {
            "id": 7,
            "alias": "Humidity",
            "name": "BME280",
            "symbol": "Hr",
            "unit": "%",
        },
        {
            "id": 8,
            "alias": "Pressure",
            "name": "BME280",
            "symbol": "P",
            "unit": "3hPa",
        },
        {
            "id": 9,
            "alias": "Smoke",
            "name": "Optical",
            "symbol": "S",
            "unit": "",
        },
        {
            "id": 10,
            "alias": "Buzzer",
            "name": "KEYES S",
            "symbol": "B",
            "unit": "",
        },
    ]

# Samplings creation
To create the samplings in the database, the raspberry will send `POST` requests to `/api/samplgins/create` with the parameters:

    {
        "product_id": "F7E2D1B57BCB",
        "samplings": [
            {
                "generic_sensor_id": 2,
                "value": 49.72
            },
            {
                "generic_sensor_id": 3,
                "value": 104.693
            },
            {
                "generic_sensor_id": 4,
                "value": 22.1
            }
        ]
    }

* Again, the generic_sensor_id being the ids of the predefined sensors.

# Get samplings
To get the samplings in the Android or web application, we will send `GET` requests to `api/samplings/show/:productId`, with those parameters:

* None: all the samplings for the product of the current day will be returned
* `start`: period from the start date to now
* `end`: coupled with `start`, you specify a period
* `date`: samplings for the specified date
* `limit`: limit the number of returned samples
* `generic_sensor_id`: get the samples for a specific "generic" sensor.

**NOTE**: the limit of return is 1000! Even if your give a bigger `limit` parameter. (If you have anything to say about this restriction, use hipchat or create an issue)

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

If the product wouldn't be found, it's gonna return a `404 Not Found`.

### Users product
The Android application needs the informations about which products are belonging to the logged in user. To do so, they will be sending `GET` requests after to user logs in to `api/products`.

Example of response:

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

## Frontend
javascript & css /chartist scripts
manual for enduser: general structure of website
where to find what
pages map

## Conclusion