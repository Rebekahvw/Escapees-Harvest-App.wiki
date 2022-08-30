This page describes the software architecture and design according to our current system and current client requirements.

## Client-Server Architecture

Our application represents a client-server architecture. 

## High-level Diagram of architecture

The following diagram shows a high-level overview of our software architecture. It demonstrates how user's interact with the app's user interface, which communicates with the Firebase database to send and retrieve data to display the requested features on the UI.


![High level overview drawio (1)](https://user-images.githubusercontent.com/101238947/187476841-23da90c9-6b8b-43b9-b4a1-727bcf32fad8.png)

## 4 + 1 Architectural View Model

Below we describe our system architecture in terms of the viewpoints that comprise the 4+1 Architecture View model.

## Logical View

The logical view supports the functionality (or services) that the system should provide to its users. It includes the decomposition of the system into key abstractions in the form of objects and classes, which make use of inheritance and encapsulation.

The actors in our system are the users of our application. 

The state diagram below depicts how the objects of the system interact to provide the account creation and login functionality to users.

![state diagram drawio (3)](https://user-images.githubusercontent.com/101238947/187484099-eb5c51aa-fbe3-4d8f-bc65-59b59da6942a.png)



