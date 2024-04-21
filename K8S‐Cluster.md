# 0️⃣ 사용 기술 스텍
<div align="center">
<img src="https://img.shields.io/badge/linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/centos-262577?style=for-the-badge&logo=centos&logoColor=white" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/kafka ui-231F20?style=for-the-badge&logo=apachekafka&logoColor=white style="border-radius: 5px;"> 
</div>
<br>
<details>
    <summary>
<span style="font-size:150%"> 상세 기술 스택 </span></summary>

* 💻 OS : CentOS 8, Linux
* 🏗 Container : Docker v26.0.0
* ☸ Orchestration : Kubernetes v1.27.12
* 📡 CNI : Calico v3.27.0
* 🖥 Monitoring : Grafana(Dashboard-ID - 315), Prometheus, Kafka UI(UI For Apache Kafka)

</details>

# 1️⃣ k8s 클러스터 구성
<p align="center">
<img width="100%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/062ebe41-a597-4d2a-9083-f8cf78d2f2b3">
<br>k8s 전체 시스템 아키텍처 사진</p>


### ✅ Frontend
* 프론트 엔드는 도커 이미지를 통해 Rolling Update 방식으로 디플로이먼트가 생성된다.
* 프론트 엔드의 서비스 타입은 외부와 통신을 위해 LoadBalancer 타입으로 설정하였다.
* 프론트 엔드에서 Nginx의 proxy_pass 설정으로 백엔드의 서비스 이름을 설정하였다.

### ✅ Backend
* 백 엔드는 도커 이미지를 통해 Rolling Update 방식으로 디플로이먼트가 생성된다.
* 컨피그맵을 사용하여 환경 변수를 설정하였다.
* DB와 연결을 위해 DB 서비스 이름을 설정하였다.
* 카프카를 사용하기 위해 카프카 서비스 이름을 설정하였다.

### ✅ Spring Cloud Data Flow
스프링 배치 도커 이미지를 task로 등록하고 스케줄을 설정하여 일정 시간(1분)마다 크론 잡을 생성한다.

### ✅ Kafka
도커 이미지를 통해서 생성

### ✅ Zookeeper
도커 이미지를 통해서 생성

### ✅ Mariadb
* mariadb는 도커 이미지를 통해 Rolling Update 방식으로 디플로이먼트가 생성된다.
* PVC와 PV를 사용하여 재 생성시 데이터 휘발이 되지 않도록 설정하였다.

### ✅ 무중단 배포(Rolling Update)
무중단 배포 방식으로 Rolling Update를 사용하였다.

<br>

## 2️⃣ 주요 사용 기술 설명
### ✅ Calico

### ✅ Metallb

<br>

## 3️⃣ 모니터링 구성
<p align="center">
<img width="100%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/8815ba0a-1385-4117-b79b-36e9c13895e1">
<br>k8s 모니터링 구성 사진</p>

### Prometheus
각 파드들의 Metric 데이터를 수집하는 도구

<br>

### Grafana
<p align="center">
<img width="100%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/b8036d65-b2cd-4d18-8c6f-f66b71729496">
<br>그라파나 모니터링 사진</p>

Metric 데이터를 시각화해주는 도구

<br>

### Kafka UI
<p align="center">
<img width="100%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/c8130f64-5a32-48dd-94de-f5549508f826">
<br>Kafka UI 사진</p>

카프카 메시지 브로커와 토픽을 모니터링 하기 위한 도구