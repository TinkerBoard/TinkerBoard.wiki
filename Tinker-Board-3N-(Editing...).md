# 1. Linux Development

## 1.1 Build image

* Source code:    
   https://github.com/TinkerBoard3N/kernel (Debian)

### 1.1.1 Kernel 5.10  
  1. **Install Docker environment**  

      * Uninstall old versions
      ````
      $ sudo apt-get remove docker docker-engine docker.io containerd runc
      ````

      * Install Docker Engine – Community
      ````
      $ sudo apt-get update
      $ sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
      $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
      $ sudo apt-key fingerprint 0EBFCD88
      $ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
      $ sudo apt-get update
      $ sudo apt-get install docker-ce docker-ce-cli containerd.io
      $ sudo docker run hello-world
      ````
       **Reference: https://docs.docker.com/engine/install/ubuntu/**

      * Manage Docker as a non-root user
      ````
      $ sudo groupadd docker
      $ sudo usermod -aG docker $USER
      $ newgrp docker
      $ docker run hello-world
      ````
       **Reference: https://docs.docker.com/engine/install/linux-postinstall/**

&nbsp;

## 1.2 Flash image

&nbsp; 

# 2. Android Development

## 2.1 Build image

* Source code:    
   https://github.com/TinkerBoard3N-Android/kernel (Debian)

&nbsp; 

## 2.2 Flash image