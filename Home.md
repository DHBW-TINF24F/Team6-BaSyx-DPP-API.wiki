![basyxLogo](https://wiki.basyx.org/en/latest/_static/basyx_logo.png)

# What Is The DPP?

The Digital Product Passport is scheduled to be introduced across the EU in 2027 and will be mandatory for all companies operating within the European Union. It represents an innovative tool designed to enhance transparency and sustainability throughout a product’s entire lifecycle. The passport collects and shares detailed information about a product’s origin, manufacturing process, use, and disposal. By providing this data, the digital document enables all stakeholders to make informed decisions and promote more sustainable practices.

# What Is BaSyx and AAS?

BaSyx (aka Eclipse BaSyx) is an open-source platform that enables the practical implementation of Industry 4.0 concepts such as the Asset Administration Shell (AAS) and digital twins. Developed by the Fraunhofer Institute and released under the Eclipse Foundation in 2017, BaSyx provides software components, interfaces, and tools for creating standardized digital representations of industrial assets. Eclipse BaSyx helps industries build smart factories and integrate both new and existing systems into connected digital production environments.

# What Is The Goal Of This Project?

Our main task is to define an API according to the DIN 18222 standard and provide it through a backend service. As a potential release, we plan to offer a new DPP “BaSyx” Docker container. 
The core idea is to call existing BaSyx APIs—particularly the “Asset Administration Shell Repository API” and map their responses to the required DIN 18222-compliant output format.

In addition, we need to develop a completely independent frontend that is not directly connected to BaSyx. This frontend should display the DPPs of uploaded shells (AASX, JSON, etc.) in a well structured and user friendly way. Possible frontend frameworks include Angular (as suggested by Herr Rentschler) or React. Currently, this visualization is handled rather poorly through the “AAS SM Visualizations” tab in the BaSyx Web UI.

Ideally, we would also add a new entry in the BaSyx UI under the “AAS SM Visualizations” section, potentially called “AAS DPP Viewer”, which would redirect users to our new frontend.
