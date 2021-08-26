# Introduction

This project is a smart heating system for a house. It has two sensors (temperature and humidity) and one actuator (radiators); many may be deployed into the house. Moreover, it has a cloud application that interacts with the IoT devices to offer certain functionalities, in particular:
* Show the system's status, i.e., temperature, humidity and radiator status of each device.
* Two modalities: auto and manual. Manual mode lets set the radiator status (off, on, comfort); only in this mode is it possible to set the radiator status. Auto mode let set the desired temperature; each radiator automatically set its status based on the difference between the temperature registered and the desired one.
* Assign a room to each sensor/radiator.

At the cloud application startup, the CoAP discovery starts to discover deployed sensors and radiators.