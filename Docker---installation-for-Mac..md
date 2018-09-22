## Introduce
聽說Docker很『潮』, 所以今天就來好好體驗一下它的威力. <br>
這邊只簡略地說明如何安裝與設定, 太瑣碎的就請自行參閱[Docker官網](https://docs.docker.com/) <br>
![Docker](https://fbcdn-sphotos-e-a.akamaihd.net/hphotos-ak-xtf1/v/t1.0-9/10513521_1502254103342051_1353471172200498215_n.png?oh=a532a765e1fd8b9cdf47b57a5cdbf6f8&oe=560DBF0F&__gda__=1439060903_8b4d27305f8894455a1adf003b88e497)


## Docker常用指令
   * 初始化並執行Docker Image : `docker run ubuntu:12.04` <br>
   * 檢查目前有多少Images存在系統中 : `docker images` <br>
   * 執行docker image, 並初始化一個全新的container, 進入內部的bash : <br>
     `docker run -t -i {image_repository:image_tag} bash` <br>
   * 移除docker image : `docker rmi {image_id}` <br>
   * 檢查目前系統中全部container的狀態 : `docker ps -a` <br>
   * 檢查目前系統中正在運行的container : `docker ps` <br>
   * 啟動docker container : `docker start {container_id}` <br>
   * 指定守護狀態下背景啟動docker container : <br>
`docker run -d {image_repository} /bin/sh -c "while true; do sleep 1; done"`
   * 停止docker container : `docker stop {container_id}` <br>
   * 進入docker container : `docker attach {container_id}` <br>
   * 離開docker container : 先[Ctrl + P], 再[Ctrl + Q] <br>
   * 離開docker container : exit (關閉Container, 捨棄當下所有的修改)<br>
   * 移除docker container : `docker rm {container_id}` <br>
   * 轉換container 成為image : <br>
     `docker commit -m="message" -a="author" {container_id}  {new_image_repository}` <br>
   * 將image 另存成file : `docker save -o {save_path}{image_name}` <br>
   * 將image 載入container : `docker load -i {path_of_file}{file_name}` <br>