| Document status | `DRAFT`| 
| ------------- | -------------| 
| **Document owner** | Nanii Gheorghe|
| **Stakeholders** ||  
| **Designers** | Nanii Gheorghe |  

### Table of contents

   * [Functional Requirements](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#functional-requirements)
   * [Non Functional Requirements](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#non-functional-requirements)
   * [REST API](https://github.com/NaniiGheorghe/AccessControlSystem/wiki/REST-API)
   * [Viewpoint Catalog](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#viewpoint-catalog)
     * [Functional View point](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#functional-view-point)
       * [Functional system components](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#functional-system-components)
     * [Information Viewpoint](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#information-viewpoint)
       * [Class diagram](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#class-diagram)
       * [Entity relationship diagram](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#entity-relationship-diagram)
     * [Development view point](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#development-view-point)
       * [Layers](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#layers)
     * [Deployment Viewpoint](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#deployment-view-point)
       * [Deployment Viewpoint Diagram](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#deployment-view-point-diagram)
   * [Quality Attributes](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#quality-attributes)
     * [Performance](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#performance)
     * [Availability](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#availability)
     * [Usability](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#usability)
     * [Modifiability](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#modifiability)
     * [Interoperability](https://github.com/NaniiGheorghe/AccessControlSystem/wiki#interoperability)
   * [References](https://www.google.com)
https://github.com/NaniiGheorghe/AccessControlSystem/wiki/REST-API

## Functional Requirements
Given following functional requirements:

| Epic Link  | Description | 
| :-------------: | -------------| 
| [`ACSFR1`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/1) | The ability of the user/administrator to open a door lock(if has access to it) using an electronic key or fingerprint. |
| [`ACSFR2`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/2) | The ability of the user/administrator to login in the system to access his personal data(web/mobile).|
| [`ACSFR3`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/3) | The ability of the user to see all his accessible/inaccessible door locks(web/mobile). |
| [`ACSFR4`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/4) | The ability of the user to request access to a specific office room(web/mobile).|
| [`ACSFR5`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/5) | The ability of the administrator to give access to a user to a specific office room|
| [`ACSFR6`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/6) | The ability of the administrator to create a new office room.|
| [`ACSFR7`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/7) | The ability of the administrator to create a new door lock.|
| [`ACSFR8`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/8) | The ability of the administrator to link a room with a door lock.|
| [`ACSFR9`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/9) | The ability of the administrator to see all entries and exits for in a room.|
| [`ACSFR10`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/10) | The ability of the administrator to see all entries and exits for a user.|
| [`ACSFR11`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/11) | The ability of the administrator to see how much time stayed a person in the office in a specific day.|
| [`ACSFR12`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/12) | The ability of the administrator to export a statistic about how much time stayed a person in the office during a period of time. |
| [`ACSFR13`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/13) | The ability of the administrator to link a physical door look with a entity in the system.|

## Non Functional Requirements
Given following non functional requirements:

| Epic Link  | Description | 
| :-------------: | -------------| 
| [`ACSNFR1`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/14) | The ability of the system to respond to a key event in max 2 sec.|
| [`ACSNFR2`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/15) | The ability of the system to load each web page in max 2 sec.|
| [`ACSNFR3`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/16) | The ability of the system to handle more key events at ones.|
| [`ACSNFR4`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/17) | The ability of the system to recover itself if the process stopped. |
| [`ACSNFR5`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/18) | The ability of the system to notify(via email) the developer if the system stopped.|
| [`ACSNFR6`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/19) | The ability of the system to load each mobile page in max 2 sec.|
| [`ACSNFR7`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/20) | The ability of the system to unlock all the door locks if the system stopped.|
| [`ACSNFR8`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/21) | The ability of the system to export a statistic in less than 4 sec.|
| [`ACSNFR9`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/22) | They ability of the system to store user password hashed.|
| [`ACSNFR10`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/23) | They ability of the system to handle 70 requests per second (web).|

## Viewpoint Catalog
### Functional View point
##### Functional system components
![Functional system components](https://github.com/NaniiGheorghe/AccessControlSystem/blob/master/git_resources/Functional_system%20_components.jpg)

### Information Viewpoint
#### Class diagram
![Class diagram](https://github.com/NaniiGheorghe/AccessControlSystem/blob/master/git_resources/Class_diagram.jpg)
#### Entity relationship diagram
![Entity relationship diagram](https://github.com/NaniiGheorghe/AccessControlSystem/blob/master/git_resources/Screenshot_11.png)

### Development view point
#### Layers
![Layers](https://github.com/NaniiGheorghe/AccessControlSystem/blob/master/git_resources/Devepment_layers.jpg)

### Deployment view point
#### Deployment view point diagram
![Deployment view point](https://github.com/NaniiGheorghe/AccessControlSystem/blob/master/git_resources/Deployment_diagram.jpg)

### Quality Attributes

#### Performance
The below Non Functional Requirements will determine the quality attribute - performance.

| Non Functional Requirement  | Architectural Tactics Rational | 
| :-------------: | -------------| 
| [`ACSNFR1`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/14) | The ability of the system to respond to a key event in max 2 sec.|
| [`ACSNFR2`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/15) | The ability of the system to load each web page in max 2 sec.|
| [`ACSNFR6`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/19) | The ability of the system to load each mobile page in max 2 sec.|
| [`ACSNFR8`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/21) | The ability of the system to export a statistic in less than 4 sec.|
| [`ACSNFR10`](https://github.com/NaniiGheorghe/AccessControlSystem/issues/23) | They ability of the system to handle 70 requests per second (web).|

#### Availability

#### Usability

#### Modifiability

#### Interoperability

## References
