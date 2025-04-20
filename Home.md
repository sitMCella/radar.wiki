# Radar Application

The Radar application consists of different components:
- Radar Hub
- Radar Backend Reactive
- Radar Frontend
- Radar Device

The following sections describe each component of the application.

## Radar Hub

The Radar Hub receives signals from the Radar Devices and stores the signals in a database.

The Radar Hub supports a high load of requests coming from the Radar Devices.

## Radar Backend Reactive

The Radar Backend Reactive is a reactive application that reads the data from the database and sends the flow of data to the frontend application.

## Radar Frontend

The Radar Frontend is a web application that shows a grid on the screen, the Radar Devices with a pulse, and the signals received from the Radar Devices.

The Radar Frontend shows always the latest available signal coming from each combination of Radar Device and objet identifier.

The Radar Frontend application deletes the old signals with a threshold of 1 second.

## Radar Device

A Radar Device is an application that must register to the Radar Hub with a unique identifier, and sends the captured signals to the Radar Hub.

Each signal is binded to one object identifier.
