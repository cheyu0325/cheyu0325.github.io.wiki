## Introduce
本版的docker image引用了alexeiled的 [docker-oracle-xe-11g](https://registry.hub.docker.com/u/alexeiled/docker-oracle-xe-11g/) image, 內容經過個人需求再加以調整.

## How-To: Install and Use
1. Pull docker image of oracle-xe-11g. <br>
   `docker pull cheyu0325/docker-oracle-xe-11g`

2. Init and run the container with port 49160, 49161 and 49162. <br>
   `docker run -d -p 49160:22 -p 49161:1521 -p 49162:8080 cheyu0325/docker-oracle-xe-11g`