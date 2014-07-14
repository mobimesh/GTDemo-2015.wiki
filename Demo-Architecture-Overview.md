## GT Demonstration Architecture Overview

![Demo Architecture Overview](images/demo_architecture_overview.png)

## Backend Architecture

![Backend Architecture](images/controller_architecture.png)


The backend consists of three main parts: API Server, Controller, and AccessPoint power control. 

The API server offers a RESTful API which is available over Internet and local WiFi. This interface is used by the Demonstration GUI, location service, and user equipment:

* Demo GUI: Polls the system state (e.g. power state of APs)
* Location Service: Periodically updates (1 update/s) the current location of the users (user equipment) 
* User equipment (UE): Updates its state (e.g. active application, traffic demand, ...) when something changes. It al