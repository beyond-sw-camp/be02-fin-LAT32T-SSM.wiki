# 0️⃣ 사용 기술 스텍
<div align="center">
<img src="https://img.shields.io/badge/linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/centos-262577?style=for-the-badge&logo=centos&logoColor=white" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" style="border-radius: 5px;">
<br>
<img src="https://img.shields.io/badge/git-F05032?style=for-the-badge&logo=git&logoColor=white" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/github-181717?style=for-the-badge&logo=github&logoColor=white" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/slack-4A154B?style=for-the-badge&logo=slack&logoColor=white" style="border-radius: 5px;">
<img src="https://img.shields.io/badge/webhook-2088FF?style=for-the-badge&logo=webhook&logoColor=white" style="border-radius: 5px;">
</div>
<br>
<details>
    <summary>
<span style="font-size:150%"> 상세 기술 스택 </span></summary>

* 💻 OS : CentOS 8, Linux
* 🏗 Container : Docker v26.0.0
* 🔄 CI/CD : Jenkins v2.440.1
* 🔔 Notification : Slack plugin
</details>

# 1️⃣ Jenkins
<p align="center">
<img width="65%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/a3ccebff-8599-4240-8b46-17eb0450ece7"></p>

* 현재 LAT32T 프로젝트에서 CI/CD 도구로 젠킨스를 사용하고 있다.
* 프론트 엔드와 백 엔드를 젠킨스 파일(파이프 라인)로 관리하고 있다.
* 깃허브 webhook을 젠킨스가 받을 수 있게 설정하였고, SSH 플러그인을 사용하여 k8s master 노드로 CD(지속적인 배포)를 할 수 있게 구성하였다.

<br>

# 2️⃣ Jenkins vs GitHub Action
<p align="center">
<img width="65%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/36d24503-ba2e-4e8e-a73f-bb1480e0034d">
<br>Jenkins VS GitHub Actions</p>

## 🥊 젠킨스와 깃허브 액션 비교
<p align="center">
<img width="90%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/14a12f44-8010-4e2c-a2fb-0b1a9a58593d">
<br>젠킨스와 깃허브 액션 비교 표</p>


### 💡 젠킨스를 선택한 이유
* 젠킨스에서는 대시보드를 제공하여 개발자가 관리할 수 있고, 하나의 파이프 라인으로 전체 CI/CD를 관리할 수 있기 때문에 LAT32T 프로젝트에 적용하였다.
* 프로젝트가 확장됨에 따라서 보다 빠른 빌드 속도가 필요했다. 깃허브 액션은 Action을 외부에서 받아 오는 과정이 필요하지만 젠킨스는 빌드를 실행할 때 이미 내부에 파이프라인을 위한 라이브러리가 저장되어 있는 것을 가져오기 때문에 젠킨스가 빌드 속도 측면에서 더 우수하다고 판단하였다.

<br>

### 😢 젠킨스를 통한 아쉬운 점
* 젠킨스를 이용하기 위해서는 따로 서버가 필요하였고, VMware로 젠킨스 전용 가상 머신(2core, 4GB)을 생성하여 구성하였다. 
* 하지만 프로젝트 초기에는 빌드하는데 있어 문제가 없었지만 프로젝트가 길어지고 빌드를 하는 횟수가 많아지니 서버의 리소스가 부족한 상황이 발생하여 최종적으로 4core와 8GB 메모리로 서버를 구성하게 되었다.

<br>

# 3️⃣ VMware vs Docker In Docker
<p align="center">
<img width="65%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/7b9bd682-5264-4f7b-9d60-14f044e54b7e">
<br>VMware vs Docker In Docker</p>

## 🥊 가상 머신으로 젠킨스 실행 vs DID(Docker In Docker)로 젠킨스 실행
### 🐳 DID(Docker In Docker)
- 젠킨스에서 도커 플러그인을 설치해도 모든 도커 명령어를 제공해주지는 않기 때문에 필요한 명령어를 직접 실행해야 되는 상황이 발생하는데 이 때 컨테이너 위에서 실행되므로 필요한 명령어가 없을 수 있다.
- 필요한 도커 명령어를 사용하기 위해 호스트의 도커 데몬과 연결이 필요하다. 이로 인해서 호스트의 권한을 사용하기 때문에 보안 문제로 직결되게 된다.
- 컨테이너 위에서 실행되기 때문에 젠킨스 프로젝트나 관련 설정들이 저장되어 있는 디렉터리를 따로 마운트하지 않으면 젠킨스가 의도치 않게 종료될 시 문제가 발생할 수 있다.
### 💻 VMware
- 가상머신으로 젠킨스를 사용하게 되면 도커를 따로 설치하여 모든 명령어들을 사용할 수 있다.
- 젠킨스가 설치된 가상머신이 의도치 않게 종료되도 관련 데이터들은 남아있다.
<br>

# 4️⃣ Backend 파이프라인
<p align="center">
<img width="100%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/43179ab5-61d4-4a9f-b063-4a7808fb41f2">
<br>Backend 파이프라인</p>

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

<br>
<p align="center">
<img width="85%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/42ef13b8-70ff-4d3d-8fcb-5d76115b9c1a">
<br>Backend 파이프라인 빌드 완료 사진</p>

<br>

# 5️⃣ Frontend 파이프라인
<p align="center">
<img width="100%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/e51a610e-6f53-4cad-ab10-36f201410c1d">
<br>Frontend 파이프라인</p>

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

<br>
<p align="center">
<img width="85%" src="https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/0500c9f6-091f-48ac-8af4-bfc70912d657">
<br>Frontend 파이프라인 빌드 완료 사진</p>

<br>

# 6️⃣ Slack Notification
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
