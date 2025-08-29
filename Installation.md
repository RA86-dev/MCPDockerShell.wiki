# Installation
To install MCP Developer Server, please follow this guide. First, ensure that you have docker and the `docker-compose-plugin` installed. You can find their installation guide here: https://docs.docker.com/engine/install/.
## Presetup
First, modify the `compose.yml` file to your specifications, and depending on how you want to use it. For example, if you have an NVIDIA or AMD GPU, you can set the Docker features to use them (only if you have the toolkits installed for AMD or NVIDIA). 

If you have a Firecrawl installation or want to use Firecrawl, you can add a self-hosted firecrawl setup into the server, or use the official firecrawl API instead.
## Docker Installation
To install MCP Developer Server using Docker, follow the commands:
```
git clone https://github.com/RA86-dev/MCPDockerShell
cd MCPDockerShell
```
Depending on if you are using the official or non-official Docker compose plugin, please run:
```
docker compose up -d --build
```
or 
```
docker-compose up -d --build
```
After waiting for the installation to complete, it should give a "started" message for each of the containers. Ensure that you can access the containers.
