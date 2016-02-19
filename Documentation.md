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

Our API isn't really big, we only have to register the products, save the samplings from the sensors. After we just have to serve them samplings, first of all in our Android and web applications.

## Frontend
javascript & css /chartist scripts
manual for enduser: general structure of website
where to find what
pages map

## Conclusion
