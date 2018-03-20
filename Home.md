# Architecture Diagram 
![image](https://s3.ap-south-1.amazonaws.com/assignment-diagrams/architecture-diagram_1.jpeg)


# Design Considerations
## Why AngularJS?
### Easy to connect with REST services
AngularJS is a complete mature solution for rapid front-end development. When designing the application, web service was developed as a REST API. AngularJS provides good support to communicate with RESTful services.

### MVC, DI and its built-in services
MVC architecture allows to manage the application easily. AngularJS provide built-in services to run scheduled functions which is a main consideration of the application. These built-in services can be easily accessed with DI feature provided by AngularJS.

## Why NodeJS?

### ExpressJS
Express simplifies the process of writing an HTTP server in Node.js and also provides extremely simple routing mechanism.

## Why JSON?
Since the application is using NodeJs, JSON format is the ideal solution for handling data in the server. REST APIs also support JSON data transferring via HTTP protocol.

# Scaling the back-end server - Application architecture
![aws](https://s3.ap-south-1.amazonaws.com/assignment-diagrams/scalling.png)

Since it's required to serve more than one million users it's always better to use cloud based solution. AWS provides a lot of rich features that we can use directly with pay-as-you-go basis.

## Route 53
This the AWS DNS service and we can configure it with Geolocation routing policy(Use when you want to route traffic based on the location of your users) to route users to nearest server to provide with better performance.

## ELB
Load balancer is used to balance the load among application server cluster and mitigate risk of server failures.

## Auto scaling groups
This is used to reduce the cost of over provisioning.


# Cross platform support
![cross-platform](https://s3.ap-south-1.amazonaws.com/assignment-diagrams/cross-platform.PNG)

Since we developed the application using AngularJS this can be easily used with Electron and Ionic to provide cross platform support.
