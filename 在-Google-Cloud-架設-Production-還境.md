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

## 建立自動化編譯環境及部署
* 自動化編譯環境會監控 Git Tag 來決定是否要自動編譯
* 參考 [Google Cloud Build 文件建立](https://cloud.google.com/cloud-build/docs/)
* SenseTW
   * 由 tag v.* Trigger
   * Cloudbuild.yaml 位於 builder/cloudbuild/sensemap-release.yaml
   * 環境變數
      * _CLOUDSDK_COMPUTE_ZONE 為 Google Kubernetes Engine Cluster 位於的 Zone
      * _CLOUDSDK_CONTAINER_CLUSTER 為 Google Kubernetes Engine Cluster 的 Name
      * 其他環境變數參考 [[如何處理部署設定及程序#環境變數]]
* [Client](https://github.com/SenseTW/client)
   * 由 tag v.* Trigger
   * Cloudbuild.yaml 位於 gcloud/cloudbuild.release.yaml
* [via](https://github.com/SenseTW/via)
   * 由 tag v.* Trigger
   * Cloudbuild.yaml 位於 gcloud/cloudbuild.release.yaml

## Cloud Bild 部署流程
```graphviz
digraph G {
  "Docker Build SenseTW" -> "Commit SenseTW Docker"
  "Commit SenseTW Docker" -> "Docker Build SMO"
  "Docker Build SMO" -> "Commit SMO Docker"
  "Commit SMO Docker" -> "Generate K8s Config"
  "Generate K8s Config" -> "Deploy to GKE"
}
```
![Cloud Build Procedures](cloudbuild-production.svg)