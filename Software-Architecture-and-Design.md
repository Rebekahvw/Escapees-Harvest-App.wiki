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

The main actors in our system are the users of our application. 

The state diagram below depicts how the objects of the system interact to provide the account creation and login functionality to users.

![state diagram drawio (3)](https://user-images.githubusercontent.com/101238947/187484099-eb5c51aa-fbe3-4d8f-bc65-59b59da6942a.png)

## Deployment View

The development view is concerned with how the software is connected from the programmer's point of view. Independent systems are represented as components in a component diagram, such as the one below. Component diagrams place emphasis on components and how they interface with the rest of the system.

![component diagram drawio](https://user-images.githubusercontent.com/101238947/188937093-8227fc25-1f0e-42ad-887b-ee41cc6c13f3.png)


## Process view

Process views provide information on system processes and how they communicate. This includes some non-functional requirements, as the process view is concerned with how the system behaves when running. The following activity diagrams depicts a process view of the system. They depict what actions the Harvest user, Firebase/Firestore and the Android application itself take when the app runs. Activity diagrams are behavioural diagrams. 

### Register and Log in

Our users fill in their details, to be validated by firebase and stored in firebase. The app will display login, register and profile activities as required.

![Register and Log In Activity diagram drawio](https://user-images.githubusercontent.com/101238947/188878188-ceb97526-9f2d-4de7-8d5e-92fb607a8abb.png)

### Create logs and log entries

Users use the UI to fill in the details of a new log, and when they opt to add the log, it is saved in Firestore and displayed on the user's profile page.


## Scenarios or Use Case view

This view represents the way that roles interact with the system to achieve goals. Use case diagrams, which are behavioural diagrams, are used to represent the use case view. The use case diagram below depicts the goals of our users, which is to add logs and add log entries to those logs. The diagram also depicts the use cases that are required for those base cases to be complete.

![use case diagram drawio (1)](https://user-images.githubusercontent.com/101238947/188766369-6e15f370-18de-48c3-9d11-dcc5fbe3fdb4.png)

