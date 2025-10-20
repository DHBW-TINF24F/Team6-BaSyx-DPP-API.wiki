# Software Requirements Specification

| Metadaten | Wert | 
| :--- | :--- | 
| **Projektname** | Team 6 BaSyx DPP API (DIN EN 18222) | 
| **Version** | 1.0 | 
| **Datum** | 2025-10-17 | 
| **Autor** | Luca Schmoll, Magnus Lörcher | 
| **Klassifikation** | Intern / Vertraulich | 
---

**CHANGE HISTORY**

| **Version** | **Date**   | **Author**      | **Comment**                                           |
|-------------|------------|-----------------|-------------------------------------------------------|
| 1.0         | 16.10.2025 | Luca Schmoll, Magnus Lörcher | Initial creation of the document         |
| 1.1         | 18.10.2025 | Luca Schmoll, Magnus Lörcher | Fill Point 1-6                           |
| 1.2         | XX.XX.2025 | Luca Schmoll, Magnus Lörcher | -                                        |

 ## 1. SRS Overview
 ## 2. Purpose

The aim of this project is to develop a REST API based on DIN EN 18222 that combines various information from the existing BaSyX Components APIs and presents it clearly in DPP format. This will then be implemented on the frontend to create a coherent overall product consisting of frontend and backend.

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

1. BaSyx AAS Registry
2. BaSyx AAS Server
3. OpenAPI/Swagger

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

<div style="text-align: center;">

| Produkt | Preis |
| :---: | :---: |
| Laptop | 1200 |
| Monitor | 300 |

</div>

### 7.  Operations
The Operation contains the local development enviroment with production-ready builds hosted publicly.
### 8.  Site Adaptation Requirements
### 9.  Interfaces with Services
## 5.  Product Functions
## 6.  User Characteristics
## 7.  Limitations
## 8.  Assumtions and Dependancies
## 9.  Apportioning of Requirements
## 10.  Specified Requirements
## 11.  External Interfaces
## 12.  Functions
## 13.  Usability Requirements
## 14.  Performance Requirements
## 15.  Logical Database Requirements
## 16.  Design Constrains
## 17.  Standard Compliance
## 18.  Software System Attributes
## 19.  Verification
## 20.  Supporting Information