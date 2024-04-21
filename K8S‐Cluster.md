# K8S Cluster
![k8s_사진](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/287a07e7-7e0d-4367-9139-35c2199ab53a)

## 1. k8s 클러스터 구성
![system_architecture](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/062ebe41-a597-4d2a-9083-f8cf78d2f2b3)

- frontend
-- 프론트 엔드는 도커 이미지를 통해 Rolling Update 방식으로 디플로이먼트가 생성된다.
-- 프론트 엔드의 서비스 타입은 외부와 통신을 위해 LoadBalancer 타입으로 설정하였다.
-- 프론트 엔드에서 Nginx의 proxy_pass 설정으로 백엔드의 서비스 이름을 설정하였다.

- backend
-- 백 엔드는 도커 이미지를 통해 Rolling Update 방식으로 디플로이먼트가 생성된다.
-- 컨피그맵을 사용하여 환경 변수를 설정하였다.
-- DB와 연결을 위해 DB 서비스 이름을 설정하였다.
-- 카프카를 사용하기 위해 카프카 서비스 이름을 설정하였다.

- Spring Cloud Data Flow
스프링 배치 도커 이미지를 task로 등록하고 스케줄을 설정하여 일정 시간(1분)마다 크론 잡을 생성한다.

- Kafka
도커 이미지를 통해서 생성

- Zookeeper
도커 이미지를 통해서 생성

- Mariadb
-- mariadb는 도커 이미지를 통해 Rolling Update 방식으로 디플로이먼트가 생성된다.
-- PVC와 PV를 사용하여 재 생성시 데이터 휘발이 되지 않도록 설정하였다.

- 무중단 배포(Rolling Update)
무중단 배포 방식으로 Rolling Update를 사용하였다.

## 2. 주요 사용 기술 설명
- Calico

- Metallb


## 3. 모니터링 구성
![k8s_system](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/8815ba0a-1385-4117-b79b-36e9c13895e1)
- Prometheus
각 파드들의 Metric 데이터를 수집하는 도
- Grafana
![그라파나_대시보드](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/b8036d65-b2cd-4d18-8c6f-f66b71729496)
Metric 데이터를 시각화해주는 도구
- Kafka UI
카프카 메시지 브로커와 토픽을 모니터링 하기 위한 도구