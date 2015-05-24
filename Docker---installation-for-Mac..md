## Introduce
聽說Docker很『潮』, 所以今天就來好好體驗一下它的威力. <br>
這邊只簡略地說明如何安裝與設定, 太瑣碎的就請自行參閱[Docker官網](https://docs.docker.com/) <br>
![Docker](https://fbcdn-sphotos-e-a.akamaihd.net/hphotos-ak-xtf1/v/t1.0-9/10513521_1502254103342051_1353471172200498215_n.png?oh=a532a765e1fd8b9cdf47b57a5cdbf6f8&oe=560DBF0F&__gda__=1439060903_8b4d27305f8894455a1adf003b88e497)

## Install - Boot2Docker with PKG file :
Step 1. **_如果要在Mac上運作docker, 則必須要依賴於Boot2Docker_**, 所以我們的第一步就是先來下載[Boot2Docker](https://github.com/boot2docker/osx-installer/releases/tag/v1.6.2). <br>
Step 2. 下載並使用Boot2Docker-x.x.x.pkg, 安裝Boot2Docker與Docker. (預設安裝路徑: /usr/local/bin) <br><br>

## Install - Boot2Docker with Homebrew :
在Terminal中使用Homebrew安裝Boot2Docker與Docker. <br>
`$ brew install docker` <br>
`$ brew install boot2docker` <br><br>

## Init - Docker :
Step 1. 初始化與啟動Boot2Docker VM. <br>
`$ boot2docker init` <br>
`$ boot2docker start` <br>

`` <br>
