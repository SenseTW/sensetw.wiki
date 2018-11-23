# 利用 Docker 測試整體服務
## 前情提要
我們可以在 Docker 測試 sense 的整體服務，以供開發者可以輕鬆地在本機架設所有環境。所有的部屬資料採用 Docker Composer 實作，並分離 Environment Variable，以供開發者可以輕鬆的架設整體環境

## 系統需求
* Docker CE 18.09+
* Docker Compose 1.23+

## 安裝步驟
`
# 取得整個專案 Source Code
git clone https://github.com/SenseTW/sensetw.git

# Docker 工作目錄
cd sensetw/builder/docker

# 啟動
docker-compose up
`

## 如何存取本地端服務
* FRONT: http://localhost:8888
* API: http://localhost:9999
* SMO: http://localhost:7777
* IMAGE PROXY: http://localhost:6600

## 清理 Docker Compose 環境
`
# 關閉服務
docker-compose down --rmi 'all' -v

# 清理 Docker Image
docker rmi $(docker images -a -q)
`