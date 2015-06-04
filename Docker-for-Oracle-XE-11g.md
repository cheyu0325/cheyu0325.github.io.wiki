## Introduce
本版的docker image引用了alexeiled的 [docker-oracle-xe-11g](https://registry.hub.docker.com/u/alexeiled/docker-oracle-xe-11g/) image, 內容經過個人需求再加以調整.

## How-To: Install and Use
1. Pull docker image of oracle-xe-11g. <br>
   `docker pull cheyu0325/docker-oracle-xe-11g`

2. Init and run the container with port 49160, 49161 and 49162. <br>
   `docker run --name {your_container_name} -d -p 49160:22 -p 49161:1521 -p 49162:8080 cheyu0325/docker-oracle-xe-11g:latest`

3. Connect to the oracle db with following setting : <br>
   (env setting docker_host_tcp_ip = connect_ip)
   > hostname: {connect_ip} <br>
   > port: 49161 <br>
   > sid: xe <br>
   > username: system <br>
   > password: oracle <br>

4. Password for SYS <br> 
   > oracle <br>

5. Connect to Oracle Application Express web management console with following settings : <br>
   > url: http://{connect_ip}:49162/apex  <br> 
   > workspace: INTERNAL  <br> 
   > user: ADMIN  <br> 
   > password: oracle  <br> 

6. Login by SSH : <br>
   > ssh root@{connect_ip} -p 49160 <br>
   > password: admin <br> 