## 1. Network Config
[yaml config](https://github.com/Benjamin-Coombe/Tech-Journal/blob/main/yaml.config)

***

## 2. Docker Install
`sudo apt update`

`sudo apt install apt-transport-https ca-certificates curl software-properties-common`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - `

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"` 

`sudo apt install docker-ce`

`sudo usermod -aG docker michael`

`sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

`sudo chmod +x /usr/local/bin/docker-compose`


***
## 3. Configure Docker
`mkdir ~/wrdpress`

`cd ~/wrdpress`

`nano index.html`

[index.html](https://github.com/Benjamin-Coombe/Tech-Journal/blob/main/index.html)

`nano docker-compose.yml`

[docker-compose.yml](https://github.com/Benjamin-Coombe/Tech-Journal/blob/main/docker-compose.yml)

`docker-compose up -d`

`docker-compose ps`

***
## 4.Common Docker Commands
`docker-compose up -d`: Starts Docker containers defined in the docker-compose.yaml file in detached mode.

`docker run`: Runs a Docker container.

`docker-compose ps`: Lists containers managed by Docker Compose.

`docker ps`: Lists running containers.

`docker ps -a` lists all containers running or not

`docker stop [container_name]`: Stops a running container.

`docker run -d -P` training/webapp python app.py: Runs a container in detached mode and publishes exposed ports.

***
## 5. Adding a user to superuser group
The superuser group in **Centos7** is _wheel_ but for **Ubuntu** it's _sudo_ or the depreciated _adm_ group which still exists for backwards compatibility in my case I added users to both. Doing this allows a named user to use the sudo feature in Ubuntu Linux.