Server: <br/>
http://ricardokanazawa.eastus2.cloudapp.azure.com:8080/business-central


Docker commands:
```cmd
docker run -p 8080:8080 -p 8001:8001 -d --name drools-wb jboss/drools-workbench:latest
docker run -p 8180:8080 -d --name kie-server --link drools-wb:kie-wb jboss/kie-server-showcase:latest


sudo systemctl start docker
docker start b
docker start f

docker exec -i -t f /bin/bash
```
