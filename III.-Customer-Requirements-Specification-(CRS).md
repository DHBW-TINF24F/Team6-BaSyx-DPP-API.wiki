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
| 1.1         | 17.10.2025 | Magnus Lörcher ||
| 1.2         | 18.10.2025 | Magnus Lörcher ||
| 1.3         | 27.10.2025 | Magnus Lörcher ||
| 1.3         | 31.10.2025 | Magnus Lörcher ||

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
| Procedure| Convert the endpoints and methods described by **DIN-EN 18222** in an OpenApi-Specification as yaml|
| Result| A full OpenAPI-Specification based on **DIN-EN 18222** is available.|


### UCxx Usability workflow definition
|||
|---|---|
| ID | UCxx|
| Description| Define a Usability concept / workflow for the DPP-viewer.|
| Roles involved| Projectmanager,Developer|
| Prerequisit| Analysis of the existing BaSyx solution|
| Procedure| Analyse existing UI solutions. Identify the best practices of BaSyx to keep the UI coherent and intuitive for the user. Define workflows for every user action such as: update Dpp or find Dpp.|
| Result| There are workflows for all user Interactions. As well as a usability concept for the UI|


### UCxx Implementation and Testing
|||
|---|---|
| ID | UCxx|
| Description| Implementing the back and frontend as defined. Test the implemented solutions.|
| Roles involved| Developer, Tester|
| Prerequisit| Usability concept, OpenAPI-Specification|
| Procedure| Implement the defined backend and frontend. Continually test their interaction and integrity with module, system and integration tests.|
| Result| A fully tested and functional implementation of all requirements.|


### UCxx User and Developer documentation
|||
|---|---|
| ID | UCxx|
| Description| A user documentation on how to use the Dpp-viewer. A developer Documentation to enable continues development after the projects conclusion.|
| Roles involved| Projectmanager, Technical Writer|
| Prerequisit| The solution is implemented|
| Procedure| Document the developed solution for future users. Every user action should be explained in the wiki of the repository. To enshure the project and be expanded on in the future the development Documentation should inclued instructions on the setup used as well as explenations for the developed features.|
| Result| The project is fully documented|


### UCxx understanding the BaSyx-Infrastructure
|||
|---|---|
| ID | UCxx|
| Description| Successfully understand the BaSyx build chain|
| Roles involved| Software Architect, Developer|
| Prerequisit| The BaSyx repository is forked|
| Procedure| Use the available Documentation of BaSyx|
| Result| |


## Functional Requirements

### FR OpenAPI-Specification
|||
|---|---|
| ID | FR01|
| Description| The REST-API for the Dpp is described in an OPEN-API-Specification based on the **DIN-EN 18222** |
| Fit Criterion| |

### FR Bachend implementation
|||
|---|---|
| ID | FR02|
| Description| The REST-API defined by FR01 is developed |
| Fit Criterion| |

### FR Dpp-viewer/frontend
|||
|---|---|
| ID | FR03|
| Description| A webbased frontend where users can use the REST-API backend for their Dpp lifecycle management|
| Fit Criterion| |

### FR Usability concept and workflow definition
|||
|---|---|
| ID | FR04|
| Description| A usability concept and workflows for all possible user interactions in the Dpp-viewer are defined to enshure optimal user guidance|
| Fit Criterion| |

### FR Creation of Dpp examples
|||
|---|---|
| ID | FR05|
| Description| To demonstrate the capabilities of the Dpp viewer a few example Dpps are created / chosen.|
| Fit Criterion| |

### FR Documentation creation
|||
|---|---|
| ID | FR06|
| Description| The project documentation allows future users or developers to continue the project|
| Fit Criterion| |

## Nonfunctional Requirements

### NFR Familiarizing
|||
|---|---|
| ID | NFR01|
| Description| The team has to familiarize them selfes with the BaSyx infrastructure and best practices|
| Fit Criterion| |

### NFR Local build-chain
|||
|---|---|
| ID | NFR02|
| Description| A local build chain for the BaSyx solution is setup for future development and testing|
| Fit Criterion| |

### NFR Hosting on Demoserver
|||
|---|---|
| ID | NFR03|
| Description| The project is hosted on a publically accessible demo server for presentation, testing and development|
| Fit Criterion| |

### NFR BaSyx UI analysis
|||
|---|---|
| ID | NFR04|
| Description| An existing BaSyx UI needs to be anylised to help with the Usability concept and workflows|
| Fit Criterion| |

### NFR Code Quality
|||
|---|---|
| ID | NFR05|
| Description| The implemented code should be self documenting and adhere to clean code principals|
| Fit Criterion| |