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
1. 일정 알람을 구현한 스프링 배치 도커 이미지를 application으로 등록했다.
    <p align="center">
    <br><img width="80%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/149076608/e6801044-13ad-40b4-bb97-c7ac526e747a"><br>SCDF 어플리케이션 생성</p>
2. 일정 알람 기능에 맞게 start 포인트와 end 포인트 사이에 등록한 application을 배치한 후 task를 생성했다.
    <p align="center">
    <br><img width="80%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/149076608/0f36da7d-ce44-49f5-be23-389ef9004d00"><br>SCDF 태스크 생성</p>
3. 일정 시간(1분)마다 스프링 배치가 실행이 되도록 스케줄을 설정했다.
    <p align="center">
    <br><img width="80%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/149076608/85c4b758-9132-482d-9a21-b6ae696b8406"><br>SCDF 스케쥴 생성</p>
➡️ K8S에 크론잡이 생성되며 SSM에 등록된 일정을 1분마다 조회하고 시작 10분 전인 일정을 가진 사용자에게 알람을 보낸다.

### ✅ Cronjob
* 정해진 시간에 자동으로 실행되어야 할 작업을 스케줄링하기 위해 사용
    1. 크론잡
    * SCDF로 K8S에 크론잡이 생성
    * *****(크론표현식) : 1분에 한번 작업 실행
    * 잡을 생성
    <p align="center">
    <br><img width="80%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/149076608/56e6ab57-a162-4040-b001-4443efb3198a"><br>크론잡 생성</p>
  2. 잡
    * 크론잡에 포함된 템플릿을 기반으로 파드를 생성
    <p align="center">
    <br><img width="80%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/149076608/ed184ece-a98a-40a5-9ac6-9792697d51df"><br>잡 생성</p>
  3. 파드
    * 실제 작업을 수행
    * 작업이 완료되면 파드 종료
    <p align="center">
    <br><img width="80%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/149076608/422cf91b-5c79-4af9-a7d0-c5b42c9e0b8a"><br>파드 생성</p>

* 문제 상황
> 크론잡으로 생성된 파드들이 작업 완료 후 종료되지 않아 히카리 풀에 있는 모든 커넥션을 소모.
> ➡️ 데이터베이스와의 연결이 끊어져 SSM이 제대로 동작하지 않는다.

<p align="center">
<br><img width="80%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/149076608/89e64e0f-bb04-44cc-b32b-8d069adc7b94"><br>mariaDB 파드 로그</p>

* 문제 원인
> pom.xml에 spring-boot-starter-web 의존성이 포함
1. 스프링 부트는 내장된 톰캣서버를 사용하여 웹 서버를 시작하고 웹 서버는 HTTP 요청을 처리하기 위해 계속 실행 상태를 유지
   ➡️ 애플리케이션이 특정 작업을 완료한 후에도 내장 서버가 계속 실행 상태에 있기 때문에 잡이 자동으로 종료되지 않음
2. 잡이 종료되지 않고 계속 실행되면서 모든 데이터베이스 커넥션을 소모

* 문제 해결
> pom.xml에 있는 스프링 부트 웹 라이브러리를 삭제 후 다시 스케줄링 작업을 진행한다.

### ✅ Kafka
도커 이미지를 통해서 생성

### ✅ Zookeeper
도커 이미지를 통해서 생성

### ✅ Mariadb
* mariadb는 도커 이미지를 통해 Rolling Update 방식으로 디플로이먼트가 생성된다.
* PVC와 PV를 사용하여 재 생성시 데이터 휘발이 되지 않도록 설정하였다.


### ✅ Calico

### ✅ Metallb
<br>

## 2️⃣ 무중단 배포 방식
### ✅ Rolling Update
무중단 배포 방식으로 Rolling Update를 사용하였다.

<br>

## 3️⃣ 모니터링 구성
<p align="center">
<img width="100%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/8815ba0a-1385-4117-b79b-36e9c13895e1">
<br>k8s 모니터링 구성 사진</p>

### 🖥 Prometheus
* Prometheus는 각 파드들의 Metric 데이터를 수집하는 도구로 k8s 클러스터 구성에서 monitoring 네임스페이스로 구분하여 사용하고 있다.
* Prometheus는 마스터 노드와 각 워커 노드에 있는 Node-Exporter를 통해 노드의 Metric 데이터를 수집한다.
* Prometheus는 해당 데이터들을 수집하여 저장하고 해당 데이터를 그라파나 서버에서 시각화하기 위해 그라파나에서 접근이 가능하도록 NodePort 서비스 타입을 사용하였다.

<br>

### 🖥 Grafana
<p style="font-size: 10px" align="center">
<img width="100%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/b8036d65-b2cd-4d18-8c6f-f66b71729496">
<br>그라파나 모니터링 사진</p>

* Grafana는 Prometheus에서 전달해준 Metric 데이터를 시각화해주는 도구이다.
* k8s 클러스터 구성에서 monitoring 네임스페이스로 구분하여 사용하고 있다.
* Grafana에서는 마스터 노드와 각 워커 노드들의 metric 데이터를 시각화하여 대시보드를 통해 관리자에게 보여준다.

<br>

### 🖥 Kafka Dashboard
<p style='font-size:10px' align="center">
<img width="100%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/c8130f64-5a32-48dd-94de-f5549508f826">
<br>Kafka UI 사진</p>

* 카프카 대시보드로 UI for Apache Kafka를 사용하였다.
* 주로 카프카 브로커의 상태, 토픽의 상태, 메시지의 상태를 모니터링 하기 위해 사용하였다.
