1. docker pull cheyu0325/jenkins-latest

## Introduce


## How-To: Install and Use
1. Pull Docker Jenkins 1.6.X image. <br>
   `docker pull cheyu0325/jenkins-latest`

2. Init and run the container with port 49165 and 50000. <br>
   `docker run --name {your_container_name} -d -p 49165:8080 -p 50000:50000 cheyu0325/jenkins:latest`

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