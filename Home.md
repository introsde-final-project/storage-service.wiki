# Storage Service

Storage Service integrates the Data Service and the External Adapter Service. Thus, it is based on [SOAP Protocol](https://github.com/introsde-final-project/storage-service/wiki/SOAP-Operations) as well as [RESTful APIs](https://github.com/introsde-final-project/storage-service/wiki/Supported-APIs). It basically implements SOAP web services using JAX-WS, adding JPA to access databases for integration with Data Service. On the other hand it uses RESTful APIs to communicate with External Adapter Service. After the integration, it interacts with Business Logic Service and Process Centric Service in REST.

#### Structure

**Source Folder (src)**

Possess source code files utilized in this application. Since this service interacts with service based on SOAP and the service based on REST, the arrangement of folder is separated as Data and Storage respectively.

#### DATA

*WEB SERVICES (WS)*

This folder consists of the java classes which are responsible to implement the body of the SOAP message. The class in this folder are responsible to perform various operations like `read`, `write`, `update` and `delete` as well as pass the parameters for querying and give the output in appropriate parameters. `DataService.java` is responsible to make communication with the server. Similarly, `package-info.java` gives the information on `namespace` and `packages`.

*UserImplementation.java*

Implements various methods that send requests dealing with `User` model in the server.

*GoalImplementation.java*

Implements various methods that send requests dealing with `Goal` model in the server.

*ActivityImplementation.java*

Implements various methods that send requests dealing with `Activity` model in the server.

#### STORAGE

*ENDPOINT*

`FoodRecommendation.java`

Sends request to the External Adapter Service and obtains various information about the food our system is looking for in `JSON` format. Our application supplies `foodType` which could be `high-protein`, `low-carb`, `balanced`, `low-fat`, `low-fat-abs` and so on and obtains the food and the associated information about food in that category. This class also filters out only those information which is required in our application.

`Quote.java`

Sends request to the External Adapter Service and obtains the associated information about daily quotes in `JSON` format. This class also filters out only those information which is required in our application.

*MODEL*

In this folder we have java classes which defines various operations that we can perform. This project mainly consists of `DailyQuote.java` and `FoodSuggestion.java`.

*RESOURCES*

Consists of the java classes which are responsible to interact with the API requests sent by the client applications. It mainly consists of `UserResource.java`, `HealthMeasureHistoryResource.java`, `GoalResource.java`, `ActivityResource.java`, `FoodRecommResource.java` and `QuoteResource.java`.

*Documentation*

Consists API Documentation files.

*App.java*

Responsible to establish server.

*ApplicationConfig.java*

Configures the application.

*ExceptionListener.java*

Used for Exception Handling.

*WebContent*

Consists the files that are required for setup.

`web.xml`

Required to set up server.

*Procfile*

Required to run command in Heroku.

*App.json*

Consists Heroku setups.

*build.xml*

It is a low-level mechanism to package. It compiles and archives source code into a single `jar` file.

*ivy.xml*

Contains description of the dependencies of a module, its published artifacts and its configurations.

#### Program Execution

To Execute Server:

1. Open the terminal.

2. Go to the root directory of the program.

3. Run `ant start`

To View API Documentation:

1. Go to the folder named `Documentation`.

2. Run `index.html`.