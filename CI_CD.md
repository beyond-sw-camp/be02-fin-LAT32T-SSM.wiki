ci/cd 설명

## 1. Jenkins

![pngegg (2)](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/a3ccebff-8599-4240-8b46-17eb0450ece7)
- 젠킨스에 대한 설명
- 젠킨스는 CI/CD를 위한 오픈소스 도구이다.
- 다양한 플러그인을 통한 CI/CD 환경을 확장할 수 있다.

## 2. Jenkins vs GitHub Action

![jenkinsvsgithub](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/36d24503-ba2e-4e8e-a73f-bb1480e0034d)
- 젠킨스와 깃허브 액션 비교

- 젠킨스
- 파이프라인을 한 곳에서 관리가 가능
- UI를 통해서 관리하기 때문에 개발 용이성 증가
- 더 많은 플러그인 지원
- 처리속도가 더 빠름(빌드를 할 때 이미 내부에 파이프라인을 위한 라이브러리가 저장되어 있음)
- 따로 서버가 필요해서 그에 따른 비용이 증가

- 깃허브 액션
- 손쉬운 구성으로 빠른 CI/CD 구축이 가능
- 처리속도가 더 느림(액션을 외부에서 받아 오는 과정이 있어서 처리속도가 비교적 느림)
- 따로 서버가 필요 없어서 개발 용이성 증가

## 3. VMware vs Docker In Docker

![vmwarevsdocker](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/7b9bd682-5264-4f7b-9d60-14f044e54b7e)
- 가상 머신으로 띄우기와 도커로 띄우기 비교



## 4. Backend 파이프라인
![jenkins-backend](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/43179ab5-61d4-4a9f-b063-4a7808fb41f2)

1. 🚀 git push
    - 각 브랜치에서 작업이 끝난 후 PR을 요청하여 develop 브랜치에 push를 진행한다.
2. 🔗 webhook
    - merge가 이뤄지면 14149 포트번호로 포트포워딩 되어 있는 젠킨스 서버로 Webhook이 이뤄진다.
3. 🛠️ Project Clean ~ Project Build
    - 최초 깃허브에서 프로젝트를 clone한 뒤 backend 프로젝트로 이동한다.
    - 먼저 Spring Boot 프로젝트를 clean하여 기존에 존재했던 target 폴더를 지운다.
    - 그 다음 Spring Boot 프로젝트를 compile 하여 target 폴더를 생성한다.
    - target 폴더가 생성되고 난 뒤 mvn test를 통해 테스트를 진행한다.
    - 테스트가 완료된 Spring Boot 프로젝트를 mvn package하여 배포할 수 있는 jar 파일을 생성한다.
4. 📦 Docker Build ~ Docker Push
    - Spring Boot 프로젝트에 포함되어 있는 도커 파일을 바탕으로 docker build를 하여 새로운 버전의 도커 이미지를 생성한다.
    - 생성된 도커 이미지를 docker push 명령어를 통해서 도커 허브에 이미지를 업로드한다.
5. 🚀 Docker Image Push
    - 도커 허브에 이미지를 업로드하게 되면 새로운 버전으로 업로드 된다. ex) lat32t:backend1.x
6. ⚙️ Send Artifacts ~ Modify and Apply Deployment
    - 도커 허브에 이미지를 업로드하는 과정이 성공적으로 완료되면 k8s master 노드의 ssh 서버로 접속하여 기존의 Spring Boot 프로젝트에 있던
백엔드 메니페스트 파일을 옮긴다.
    - k8s master 노드로 옮겨진 백엔드 메니페스트 파일을 kubectl apply 명령어를 통해서 적용시킨다.
7. ⚙️ K8S Deployment Docker Image Update
    - 백엔드 메니페스트 파일이 적용되면 이전에 도커 허브로 올렸던 최신 버전의 도커 이미지를 바탕으로 새로운 Deployment를 생성하게 된다.
8. 💬 Send Slack Alert
    - 앞선 모든 과정에서 성공 및 실패할 시 slack 알림을 보낸다.

## 5. Frontend 파이프라인
![jenkins-front](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/e51a610e-6f53-4cad-ab10-36f201410c1d)

1. 🚀 git push
   - 각 브랜치에서 작업이 끝난 후 PR을 요청하여 develop 브랜치에 push를 진행한다.
2. 🔗 webhook
   - merge가 이뤄지면 14149 포트번호로 포트포워딩 되어 있는 젠킨스 서버로 Webhook이 이뤄진다.
3. 🔧 Install Dependencies
    - frontend 폴더로 이동하여 package.json 파일을 바탕으로 npm install을 진행한다.
4. 🛠️ Project Test ~ Project Build
    - npm install 과정이 정상적으로 완료된 뒤 npm run test를 통해 미리 작성한 테스트 코드를 실행한다.
    - 테스트가 정상적으로 완료되면 npm run build를 통해 dist 폴더를 생성해준다. 
5. 📦 Docker Build ~ Docker Push
   - frontend 프로젝트에 포함되어 있는 도커 파일을 바탕으로 docker build를 하여 새로운 버전의 도커 이미지를 생성한다.
   - 생성된 도커 이미지를 docker push 명령어를 통해서 도커 허브에 이미지를 업로드한다.
6. 🚀 Docker Image Push
   - 도커 허브에 이미지를 업로드하게 되면 새로운 버전으로 업로드 된다. ex) lat32t:frontend1.x
7. ⚙️ Send Artifacts ~ Modify and Apply Deployment
   - 도커 허브에 이미지를 업로드하는 과정이 성공적으로 완료되면 k8s master 노드의 ssh 서버로 접속하여 기존의 프론트엔드 프로젝트에 있던
   백엔드 메니페스트 파일을 옮긴다.
   - k8s master 노드로 옮겨진 프론트엔드 메니페스트 파일을 kubectl apply 명령어를 통해서 적용시킨다.
8. ⚙️ K8S Deployment Docker Image Update
   - 프론트엔드 메니페스트 파일이 적용되면 이전에 도커 허브로 올렸던 최신 버전의 도커 이미지를 바탕으로 새로운 Deployment를 생성하게 된다.
9. 💬 Send Slack Alert
   - 앞선 모든 과정에서 성공 및 실패할 시 slack 알림을 보낸다.

## 6. Slack Notification
- 성공과 실패 메시지에 포함되는 내용
  - 슬렉 알림 색깔 ex) Green, Red
  - 성공 및 실패 메시지 ex) SUCCESSFUL, FAILED
  - 어떤 파이프라인 stage에서 발생한 이벤트인지 ex) stage - 'Git Clone'
  - 현재 작업의 이름, 빌드 번호, 빌드 url ex) Job Info - 'frontend-pipe[100]'(http://[Jenkins_URL]) 

- ✅ 성공 메시지 <br>
  - 파이프라인이 성공적으로 완료되었을 때 발생하는 메시지<br>
![slack_success](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/3949a9fb-7021-4da3-ba81-04389d6ecaef)

- ❌ 실패 메시지 <br>
  - 파이프라인이 실패했을 때 발생하는 메시지<br>
![slack_fail](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/d73060d3-621b-4be7-99fe-e67ffa2cc406)
