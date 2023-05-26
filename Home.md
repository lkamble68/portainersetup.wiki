Welcome to the portainersetup wiki!

**Portainer ( Docker UI ) Setup **

docker volume  create  portainer_data

docker container  run -d --name portainer -p 8080:9000 --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer

Now login with PublibIP:port 
Now give password 
