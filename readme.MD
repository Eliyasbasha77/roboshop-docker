### RoboShop Microservices Application using Docker and Docker Compose

```
This project sets up the RoboShop microservices application using Docker and Docker Compose. It includes multiple services like frontend, catalogue, user, cart, shipping, payment, and supporting databases/message brokers.

```

### Architecture Overview
```
The application follows a microservices architecture with the following components:
```
### Services Included

```
•	Frontend – User interface (Nginx)
•	Catalogue – Product catalogue service
•	User – User management service
•	Cart – Shopping cart service
•	Shipping – Shipping service
•	Payment – Payment processing service
```

### Databases & Messaging

```
•	MongoDB – Used by Catalogue & User services
•	MySQL – Used by Shipping service
•	Redis – Used by User & Cart services (caching)
•	RabbitMQ – Used by Payment service (message broker)
```
### Docker Compose

``` 
Docker Compose is used to run multi-container applications