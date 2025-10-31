# This Page is about development


## Setup for Local development
> [!NOTE]
> PowerShell scripts should be running on your device, if not please follow [this](#running-without-powershell-scripts) workflow.

> [!WARNING]
> The PowerShell scripts are running/downloading Docker Containers. Please ensure, that you have Docker installed on your device and have the Docker Daemon running. Also, make sure that you have enough space.

### BaSyx WebUI
To start the local BaSyx development environment, run the following command (assuming that you are in the main repo folder):
```
./run_basyx-webui.ps1
```
> [!CAUTION]
> The BaSyx WebUI needs several services as dependencies, which will also be installed during the process. - The whole installing will take around **5GB of space**.

**The BaSyx WebUI is now available on `http://localhost:3000`**<br>
*The initialization of all background BaSyx services can take up to 1-2 minutes. Till the services aren't running, the WebUI won't be available.*

### Swagger Editor
To start the Swagger Editor, run the following command (assuming that you are in the main repo folder):
```
./run_swagger-editor.ps1
```

> [!TIP]
> If you are getting an "Permission denied"-error, please run **`chmod +x ./run_basyx-webui.ps1`** or **`chmod +x ./run_swagger-editor.ps1`** and then try running the start scripts again.

#### Running without PowerShell scripts
**BaSyx WebUI**
```
docker compose -f ./docker-compose.webui.yml up -d
```

**Swagger Editor**
```
docker compose -f ./docker-compose.swagger.yml up -d
```