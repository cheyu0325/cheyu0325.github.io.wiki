## Introduce
本版的docker image引用了mysql repository的 [mysql / mysql-server](https://registry.hub.docker.com/u/mysql/mysql-server/) image, 內容經過個人需求再加以調整.

## How-To: Install and Use
1. Pull docker image of mysql 5.6. <br>
   `docker pull cheyu0325/docker-mysql-5.6`

2. Init and run the container with port 22, 3306 and 8080. <br>
   `docker run --name {your_container_name} -e MYSQL_ROOT_PASSWORD={password} -d -p 49163:22 -p 49164:3306 -p 49165:8080 cheyu0325/docker-mysql-5.6:latest`

3. Run the existed container : <br>
   `docker start {your_container_id}` <br>

4. Connect to the mysql db with following setting : <br>
   (env setting docker_host_tcp_ip = connect_ip)
   > hostname: {connect_ip} <br>
   > port: 49164 <br>
   > username: root <br>
   > password: {password} <br>