## 所需服務
* Google Kubernetes Engine (GKE)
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
```graphviz
digraph G {
    "node0" [
        label = "User"
        shape = "record"
        gradientangle="90"
    ];
    "node1" [
        label = "<f0>Cloud CDN | <f1>Cloud \lLoad Balancing"
        shape = "record"
        gradientangle="90"
    ];
    
    subgraph cluster_gke {
        label="GKE Cluster"
        labelloc="b"

        sensemap[label="Sensemap\nport/30600"]
        fileserver[label="File Server\nport/30480"]
        via[label="VIA\nport/30100"]
    }
    
    "node0" -> "node1":f0 [
        id = 0
    ];
    
    "node1":f1 -> sensemap,via,fileserver
}
```
![Network Architecture](network-arch.svg)

* GKE Cluster
   * 參考 [Firewall Rule](https://cloud.google.com/vpc/docs/firewalls) 放行 30600, 30480, 30100 三個 Port
   * 參考 [Instance Group](https://cloud.google.com/compute/docs/instance-groups/#instance_groups_and_load_balancing) 設置 Port Name Mapping 放行 30600, 30480, 30100 三個 Port
* Cloud Load Balancing / Cloud CDN
   * 參考 [Google Cloud Load Balancing](https://cloud.google.com/load-balancing/docs/) 文件，建立
      * 針對三個 Port 建立 Backend Service
      * 設定 DNS 到不同的 Backend Service
   * 參考 [Creating Health Check](https://cloud.google.com/load-balancing/docs/health-checks) 針對三個 Port 分別建立
      * Protocol: HTTP
      * Path: /health
* 設定 DNS 到 Cloud Load Balancing IP Address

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

## 附註：Cloud Build 部署流程
```graphviz
digraph G {
  "Docker Build SenseTW" -> "Commit SenseTW Docker"
  "Commit SenseTW Docker" -> "Docker Build SMO"
  "Docker Build SMO" -> "Commit SMO Docker"
  "Commit SMO Docker" -> "Generate K8s Config"
  "Generate K8s Config" -> "Deploy to GKE"
}
```
![Cloud Build Procedures](cloudbuild-prodution.svg)

## 附註：Kubernetes 架構
```graphviz
digraph G {
    "node0" [
        label = "Cloud \lLoad Balancing"
        shape = "record"
        gradientangle="90"
    ];
    subgraph cluster_kubernetes {
        label="GKE Cluster"
        labelloc="b"
    
        subgraph cluster_gkeservice {
            label="Service"
            labelloc="b"
    
            sensemapService[label="sensemap-release\nport/30600"]
            fileserverService[label="file-server\nport/30480"]
            viaService[label="viaserver\nport/30100"]
        }
        
        subgraph cluster_sensemap {
            label="Sensemap Workload (Port/6000)"
            labelloc="b"
            
            sensemapPods0
            sensemapPods1
        }
        
        subgraph cluster_via {
            label="via Workload (Port/19080)"
            labelloc="b"
            
            viaPods0
        }
    
        subgraph cluster_fileserver {
            label="File Server Workload (Port/4000)"
            labelloc="b"
            
            fileserverPods0
        }
    }

    
    node0 -> sensemapService,viaService,fileserverService
    viaService -> viaPods0
    sensemapService -> sensemapPods0,sensemapPods1
    fileserverService -> fileserverPods0
}
```
![Inside Production Architecture](k8s-production.svg)

## 附註：SenseMap 內部架構
```graphviz
digraph G {
    graph [
        rankdir = "LR"
        gradientangle = 270
    ];
    
    nginx[
        label="<f0>nginx\nport/6000 | <f1>sensemap-release-\nweb-config | <f2>front-static"
        shape = "record"
        gradientangle="90"
    ]
    sensemap[
        label="<f0>SenseMap\nport/8000 | <f1>sensemap-release-env | <f2>front-static"
        shape = "record"
        gradientangle="90"
    ]
    smo[
        label="<f0>SMO\nport/8080 | <f1>sensemap-smo-\nrelease-env"
        shape = "record"
        gradientangle="90"
    ]
    
    outside -> nginx:f0
    
    nginx:f0 -> sensemap:f0
    nginx:f0 -> smo:f0
    nginx:f2 -> sensemap:f2[
        style=dashed
        dir=both
        label="shared volumn"
    ]
}
```
![Inside SenseMap Pod](sensemap-pod-production.svg)