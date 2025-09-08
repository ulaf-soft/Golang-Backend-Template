 Go (Golang) Backend Architecture project with ECHO, MongoDB, JWT Authentication Middleware, SMTP Mail

### Description

This project includes a backend service application template written in Go. This application contains various folders and files to follow a clean code structure. This project is designed to create a clean and understandable backend service application. This structure makes the code easier to read and maintain.

#### Accessing Data via Terminal
  ##### Obtain MongoDB IP address
```docker inspect <mongodbContainer> | grep IPAddress ``` <br>
```mongosh mongodb://root:example@<ipAddress>:27017```

### Architecture Layers of the project
 1. Router
 2. Controller
 3. Usecase
 4. Repository
 5. Domain

### Contributing

This project is open to all kinds of contributions. You can contribute in a variety of ways, including reporting issues, suggesting features, or contributing code directly.