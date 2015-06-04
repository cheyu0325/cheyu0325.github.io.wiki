## Introduce
本版的docker image引用了mysql repository的 [mysql / mysql-server](https://registry.hub.docker.com/u/mysql/mysql-server/) image, 內容經過個人需求再加以調整.

## How-To: Install and Use
1. Pull docker image of oracle-xe-11g. <br>
   `docker pull cheyu0325/docker-mysql-5.6`

2. Init and run the container with port 22, 3306 and 8080. <br>
   `docker run -d -p 49163:22 -p 49164:3306 -p 49165:8080 cheyu0325/docker-mysql-5.6`

3. Connect to the mysql db with following setting : <br>
   (env setting docker_host_tcp_ip = localhost)


6. Login by SSH : <br>
   > ssh root@localhost -p 49163 <br>
   > password: <br> 