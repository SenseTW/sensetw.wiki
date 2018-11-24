## 所需服務
* Google Kubernetes Engine
* Google CloudSQL for PostgresSQL
* Google Memorystore for Redis
* Google Cloud Storage
* Google Cloud Build & Container Registry

## 啟用資料庫
* PostgreSQL
   * 參考 [Google CloudSQL 文件建立 instance](https://cloud.google.com/sql/docs/postgres/)
   * 需啟用 Private IPs 供服務直接存取
* Redis
   * 參考 [Google Memorystore 文件建立 instance](https://cloud.google.com/memorystore/docs/redis/)

## 啟用 Cluster
* 參考 [Google Kubernetes Engine 文件建立 Cluster](https://cloud.google.com/kubernetes-engine/docs/)

## 設定 Network

## 建立編譯環境
* 參考 [Google Cloud Build 文件建立](https://cloud.google.com/cloud-build/docs/)
* SenseTW
   * 由 tag v.* Trigger
   * Cloudbuild.yaml 位於 builder/cloudbuild/sensemap-release.yaml
   * 環境變數
      * _CLOUDSDK_COMPUTE_ZONE 為 Google Kubernetes Engine Cluster 位於的 Zone
      * _CLOUDSDK_CONTAINER_CLUSTER 為 Google Kubernetes Engine Cluster 的 Name
      * 其他環境變數參考 [[如何處理部署設定及程序#環境變數]]