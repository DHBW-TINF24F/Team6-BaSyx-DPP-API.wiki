# **CUSTOMER REQUIREMENTS SPECIFICATION**

TIN24F, SWL Practice project 2025/2026

## ***BaSyx DPP API***

*Customers*: Rentschler Markus, Pawel Wojcik

*Supplier*: Team 6

| **Position**     | **Name**        | **e-Mail**                         |
|------------------|-----------------|------------------------------------|
| Project Manager  | Nataliia Chubak | <inf24271@lehre.dhbw-stuttgart.de> |
| Productmanager   | Luca Schmoll    | <inf24137@lehre.dhbw-stuttgart.de> |
| Produktmanager   | Magnus Lörcher  | <inf24155@lehre.dhbw-stuttgart.de> |
| Testmanager      | Manuel Lutz     | <inf24224@lehre.dhbw-stuttgart.de> |
| Systemarchitekt  | Noah Becker     | <inf24038@lehre.dhbw-stuttgart.de> |
| Technical writer | Fabian Steiß    | <inf24138@lehre.dhbw-stuttgart.de> |
| UI-Designer      | Felix Schulz    | <inf24075@lehre.dhbw-stuttgart.de> |

Address: Lerchenstraße 1

70178 Stuttgart

**Version Control**

| **Version** | **Date**   | **Author**      | **Comment**                         |
|---|---|---|---|
| 1.0         | 12.10.2025 | Nataliia Chubak | Initial and create the CRS          |

## Table of contents

1. Introduction
1. Scope
1. Product environment
1. Product use
1. Referenzen

## Introduction
This document defines and specifies the requirements for the implementation of a *REST-API* for the management of Digital Product Pass (DPP) acording to **DIN-EN 18222**. The implementation includes both a backend for the **REST-API** as well as a frontend for users to interact/manage DPP's with. The implementation will be built upon the BaSyx framework.\
**DIN-EN 18222** describes an API for life cycle management as well as searching within the "Product Pass" which will be the foundation of the developed solution.\
The project will be developed as an open source repo on GitHub and after the conclusion of the project merged in to the BaSyx repository.

This CRS will be foundation for the folowing documents:\
Software Requirements Specification (SRS), every other design, test and implementation document.

## Scope
The main goal of this project is the implementation of a **REST-API** for the management of DPP's with in the BaSyx framework. The folowing scopes will be **asdljasfd**.
| **Scope** | **Aim**|
| --- | --- |
| API specification (**DIN-EN 18222**) | Create an OpenAPI-Specification for the **REST-API** described by **DIN-EN 18222** |
| Backend implementation | Implementation of the DPP **REST-API** backend using the **DJANGO** framework. The backend will expose API endpoints for the frontend to provide the described DPP functionality. This includes merging existing API's of the BaSyx backend. |
| Frontend implementation | The frontend (DPP viewer) will provide a UI to the end users to interact with and manage the DPP using the DPP backend. The DPP viewer will be integrated in to the existing BaSyx frontend module. |
| Usability and workflow | Definition of a clear usability concept as well as a workflow for the DPP viewer based on existing solutions. |
| Infrastructure and Deployment | The project will be hosted on a publically available server for demonstration purposes.|
| Documentation | The enire project documentation will be hosted in the wiki of the GitHub repository. |

## Product use

## Business Processes - BP
### BP01: API implementation and infrastructure setup
|||
| --- | ---|
| ID | BP01 |
| Roles involved | System architect, Developer |
| Result | Local development platform of the DPP REST-API backend|
| Procedure | <ol> <li>Forking the BaSyx development repository.</li> <li>Understanding the BaSyx infrastructure.</li> <li>Creating the OpenAPI-specification.</li> <li>Implementing the backend API for the DPP </li></ol>|
| Checkpoints | <ul><li>Creation of the OpenAPI-specification.</li><li>Successfull local deployment.</li><li>Finish the REST-API.</li></ul>|

### BP02: Usability concept and DPP-viewer

|||
| --- | ---|
| ID | BP02 |
| Roles involved | Product manager, Developer, Tester |
| Result | The developed Usability concept has been converted in to a functional frontend for the **REST-API**. |
| Procedure | <ol><li>Analyze the existing BaSyx solution.</li><li>Define a usability concept and workflow for the DPP-viewer.</li><li>Develop the frontedn application.</li><li>Create suitable DPP examples for showcasing.</li><li>Test the solution.</li></ol>|
| Checkpoints | <ul><li>Creation of the usability concept.</li><li>First successfull display of a DPP.</li><li>Finish the DPP-viewer.</li></ul> |

### BP03: Hosting and Dokumentation
|||
| --- | ---|
| ID | BP03 |
| Roles involved | Technical writer, Project Manager, Developer |
| Result | The entire project is fully documented and publically accessable.  |
| Procedure |  <ol><li>Hosting the developed solution on a publicaly accessable demo Server</li><li>Finalize and collect the entire project documentation in the repositories wiki</li></ol>|
| Checkpoints | <ul><li>The demo server is accessable publicaly</li><li>The solution runs on the demo server</li><li>The documentation is finalized</li></ul> |

## Use cases
### UCxx develop OpenApi-specification

|||
|---|---|
| ID | UCxx|
| Description| Convert the **DIN-EN 18222** endpoint definitions in to OpenApi-specification|
| Roles involved| System architect, Developer|
| Prerequisit| A copy of **DIN-EN 18222**|
| Procedure| Convert the endpoints described by **DIN-EN 18222** in to yaml|
| Result| |

