# Software Requirements Specification

| Metadata | Value | 
| :--- | :--- | 
| **Projectname** | Team 6 BaSyx DPP API (DIN EN 18222) | 
| **Version** | 1.2 | 
| **Date** | 2025-10-17 | 
| **Author** | Luca Schmoll, Magnus Lörcher | 

---

### **Change History**
| **Version** | **Date**   | **Author**      | **Comment**                                           |
|-------------|------------|-----------------|-------------------------------------------------------|
| 1.0         | 16.10.2025 | Luca Schmoll, Magnus Lörcher | Initial creation of the document         |
| 1.1         | 18.10.2025 | Luca Schmoll, Magnus Lörcher | Fill Point 1-6                           |
| 1.2         | 21.10.2025 | Luca Schmoll, Magnus Lörcher | Fill Point 6-9                           |

---

## Definitions, acronyms, and abbreviations

**SRS** - Software Requirements Specification\
**DPP** - Digital Product Passport\
**DIN EN 18222** - Standard for the programming interfaces (APIs) of the DPP\
**AAS** - Asset Administration Shell\
**BaSyx** - Industry 4.0 base system\
**OpenAPI** - Standard for the description of RESTful APIs\
**UI** - User Interface\
**RestAPI** - 

---

## References

| ID | Document | Description | 
| :--- | :--- | :--- | 
| *\[R1\]* | DIN EN 18222 | Primary standard for API design. | 
| *\[R2\]* | BaSyx Documentation | Official documentation of the Eclipse BaSyx framework. | 
| *\[R5\]* | HARTING DPP solution | Analysis object for UI design. |

---

 ## 1. SRS Overview
 ## 2. Purpose

The aim of this project is to develop a REST API based on **DIN EN 18222** that combines various information from the existing BaSyX Components APIs and presents it clearly in DPP format. This will then be implemented on the frontend to create a coherent overall product consisting of frontend and backend.

 ## 3. Scope
 The scope encompasses:
 1. **Backend Implementation:** A REST API according to DIN EN 18222, based on a generated OpenAPI specification.
 2. **DPP Examples:** Examples based on AAS to showcase features of the DPP.
 3. **DPP Viewer:** Frontend Implementation of the Backend API
 4. **Usability Concept:** A concept for simple, responsive, and understandable operation
 5. **Infrastructure:** Setting up a build chain, integration into the forked BaSyX repository, and hosting on a VPS server

 ## 4. Product Perspective
 The product is an extension within the BaSyx framework. It builds upon the existing AAS infrastructure (registry, server, SDK) to store and provide the DPP data, but acts as a standalone middleware facade between the UI and the core BaSyx components.

 ### 1.  System Interfaces
The product integrats into the existing decentralized basic BaSyx System.\
The following system will be interfaced with:
1. **BaSyx AAS Registry**
2. **BaSyx AAS Server**
3. **OpenAPI/Swagger**

The AAS Registry is needed to find the DPP's as an AS instance within the catalog.\
The AAS Server supplies the AAS instances.\
OpenAPI/Swagger is needed for the formal definition of the RestAPI based on DIN EN 18222

### 2  User Interfaces
The user interface must comply with the usability concept defined by our team to ensure that the interface is responsive and intuitive for end users.\
There will be following user interfaces:

1. **DPP Viewer:** DPP Viewer is a web app designed by our team to interact with the Rest API and showcase the responses.
2. **Search Field**: Centralized compontent to enter DPP ID's or Search Criteria.
3. **DPP Editor (minimal):** A simple component to demonstrate the Update Capabilitys of the DPP Life-Cycle Management.
4. **BaSyx UI Integration:** A hyperlink to the DPP Viewer, placed in the existing navigation of the BaSyx Web UI.

### 3.  Software Interfaces
1. **Backend-Interfaces:** The backend will be developed in Java Springboot.
2. **Frontend-Interfaces:** The frontend will be developed in XXXXXXXXX.
3. **API-Protocol:** https for the rest communication.
4. **Data Format:** The format for api requests and responses is json.

### 4.  Communication Interface
The communication is based on a Restful API that implements the crud operations (create, read, update, delete) for the DPP via https:
The API is defined by our generated OpenAPI Specification:

| http Method | Endpoint |
|-------------|----------|
| Post | /dpps |
| Get | /dpps/{dppID} |
| Patch | /dpps/{dppID}|
| Delete | /dpps/{dppID}|
| Get | /dppsByProductID/{productID}|
| Get | /dppsByProductIDAndDate/{productID}?date={Timestamp}|
| Post | /dppsByProductID/{productID}
| Post | /registerDPP |

### 5.  Operations
The Operation contains the local development enviroment with production-ready builds hosted publicly. There will be a docker-compose File to setup the API within the BaSyx Framework.

## 6.  Product Functions
| Product | Function |
|---|---|
|OpenAPI-Specification | Define a complete OpenAPI Specifcation based on the **DIN EN 18222** |
|Rest API & Lifecycle | Provide API calls for DPP Lifecycle Management based on OpenAPI Specification as well as existing BaSyX API Calls |
|DPP Viewer | Frontend for the RestAPI |
|Demo | Provide short illustration of DPP Lifecylce Management for Stakeholders |

## 7.  User Characteristics
There are three primary stakeholders affected by this project, each with different requirements for the project:
|Group| Requirements |
|---|---|
|End-User| Requires an intuitive, clearly structured product for a use without having knowledge about BaSyx Framework. |
|DPP-Developer| Requires a clear API definition and correct AAS semantics. |
|BaSyx-Developer| Requires high code quality and good documentation in order to be able to work with further developments and integrate them into the BaSyx Framework. |

## 8.  Limitations
The following limitations affect the project:
|Type | Restriction|
| --- | ---|
| Conformaty | The Rest API has to conform to *DIN EN 1822* which strongly defines endpoints, parameters and results|
| Existring structur | The project has to fit into the existing BaSyx project structure limiting the code structure|
| Data format | Due to *Conformaty* the Rest API has to use JSON exclusifly for API communication |

## 9.  Assumtions and Dependancies
| Assumption | Description | 
| --- | --- | 
| Availability of BaSyx| The existing BaSyx infrastructure is stable and reliable. | 
| DIN EN 18222 | The Norm is available from the beginning and is fully interpreted before OpenAPI-Specification is generated. | 
| Buildchain | The local build process for the forked Repository exists and can be used for development.|

## 10.  Specified Requirements
## 12.  Functions
## 13.  Usability Requirements
## 14.  Performance Requirements
## 15.  Logical Database Requirements
## 16.  Design Constrains
## 17.  Standard Compliance
## 18.  Software System Attributes
## 19.  Verification
## 20.  Supporting Information