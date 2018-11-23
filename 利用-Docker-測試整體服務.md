## 前情提要
我們可以在 Docker 測試 sense 的整體服務，以供開發者可以輕鬆地在本機架設所有環境。所有的部屬資料採用 Docker Composer 實作，並分離 Environment Variable，以供開發者可以輕鬆的架設整體環境。我們的環境包含著以下服務
* Database (PostgreSQL)
* Web Server (nginx)
  * 提供兩個 port 分別連接到 Backend Server 及 Frontend 靜態檔案
* Image Proxy (nginx)
* SMO
* Backend Server
* Frontend Static File (包含在 Backend Server 內)

## 系統需求
* Docker CE 18.09+
* Docker Compose 1.23+

## 安裝步驟
```
# 取得整個專案 Source Code
git clone https://github.com/SenseTW/sensetw.git

# Docker 工作目錄
cd sensetw/builder/docker

# 啟動
docker-compose up
```

## 如何存取本地端服務
* FRONT: http://localhost:8888
* API: http://localhost:9999
* SMO: http://localhost:7777
* IMAGE PROXY: http://localhost:6600

## 清理 Docker Compose 環境
```
# 關閉服務
docker-compose down --rmi 'all' -v

# 清理 Docker Image
docker rmi $(docker images -a -q)
```

## 設定細節
* Backend 服務都利用環境變數來決定服務如何串聯，僅需要修改環境變數即可。以下是環境變數的檔案清單：
  * Backend: sensemap.env
  * SMO: sensemap-smo.env
  * Database: pg.env
  * ImageProxy: nginx.imageproxy.env

* 假如需要測試 nginx 環境, 可直接修改 nginx 設定檔
  * nginx: nginx.conf
  * ImageProxy: nginx.imageproxy.conf

* Frontend 服務是在編譯時期帶入參數，Front 在修改環境變數之後 **需要重新編譯 Docker Image** 。 Frontend 的編譯參數放在 docker-compose.yaml 的 [sensemap build 區段](https://github.com/SenseTW/sensetw/blob/e1963a85568076446b6d2bbc6207aacc8d211688/builder/docker/docker-compose.yml#L47)