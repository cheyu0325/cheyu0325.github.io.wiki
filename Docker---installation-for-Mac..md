## Introduce
聽說Docker很『潮』, 所以今天就來好好體驗一下它的威力. <br>
這邊只簡略地說明如何安裝與設定, 太瑣碎的就請自行參閱[Docker官網](https://docs.docker.com/) <br>
![Docker](https://fbcdn-sphotos-e-a.akamaihd.net/hphotos-ak-xtf1/v/t1.0-9/10513521_1502254103342051_1353471172200498215_n.png?oh=a532a765e1fd8b9cdf47b57a5cdbf6f8&oe=560DBF0F&__gda__=1439060903_8b4d27305f8894455a1adf003b88e497)

## Install - Boot2Docker with PKG file :
1. **_如果要在Mac上運作docker, 則必須要依賴於Boot2Docker_**, 所以我們的第一步就是先來下載[Boot2Docker](https://github.com/boot2docker/osx-installer/releases/tag/v1.6.2). <br>
2. 下載並使用Boot2Docker-x.x.x.pkg, 安裝Boot2Docker與Docker. <br>
   (預設安裝路徑: /usr/local/bin) <br><br>

## Install - Boot2Docker with Homebrew :
1. 在Terminal中使用Homebrew安裝Boot2Docker與Docker. <br>
   `$ brew install docker` <br>
   `$ brew install boot2docker` <br><br>

## Init - Docker :
1. 初始化與啟動Boot2Docker VM. <br>
   `$ boot2docker init` <br>
   `$ boot2docker start` <br>
   
2. **通常第一次會看到以下訊息, 這表示環境變量裡面缺少了Docker所必要的設定, 把下列三個export的環境變量加入就行了.** <br>
   `To connect the Docker client to the Docker daemon, please set:` <br>
   `   export DOCKER_HOST=tcp://192.168.59.103:2376` <br>
   `   export DOCKER_CERT_PATH=/Users/Ray/.boot2docker/certs/boot2docker-vm` <br>
   `   export DOCKER_TLS_VERIFY=1` <br>

3. 使用command `$ docker version`去檢查是否可看到Docker的版本資訊, 若有出現以下訊息, 即表示安裝完成. 接下來就可以使用docker command去下載Image 與操作Container. <br>
   `Client version: 1.5.0` <br>
   `Client API version: 1.17` <br>
   `Go version (client): go1.4.1` <br>
   `......` <br><br>


## Docker常用指令
   * 初始化執行Docker Image : `docker run ubuntu:12.04` <br>
   * 檢查目前有多少Images存在系統中 : `docker images` <br>
   * 執行docker image, 並terminal進入container內的bash : <br>
     `docker run -t -i {image_repository:image_tag} bash` <br>
   * 移除docker image : `docker rmi {image_id}` <br>
   * 檢查目前系統中全部container的狀態 : `docker ps -a` <br>
   * 檢查目前系統中正在運行的container : `docker ps` <br>
   * 啟動docker container : `docker start {container_id}` <br>
   * 指定守護狀態下背景啟動docker container : <br>
`docker run -d {image_repository:image_tag} /bin/sh -c "while true; do echo hello world; sleep 1; done"`
   * 停止docker container : `docker stop {container_id}` <br>
   * 進入docker container : `docker attach {container_id}` <br>
   * 離開docker container : 先[Ctrl + P], 再[Ctrl + Q] <br>
   * 離開docker container : exit (關閉Container, 捨棄當下所有的修改)<br>
   * 移除docker container : `docker rm {container_id}` <br>
   * 轉換container 成為image : <br>
     `docker commit -m="message" -a="author" {container_id}  {new_image_repository}` <br>
   * 將image 另存成file : `docker save -o {save_path}{image_name}` <br>
   * 將image 載入container : `docker load -i {path_of_file}{file_name}` <br>