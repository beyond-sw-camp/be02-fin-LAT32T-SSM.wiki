## 프로젝트 주제 : Smart Scheduler Manger

**기업의 업무효율 증대를 일정관리 협업툴 개발**

##### 핵심주제 목표
 - **회의실 예약을 통한 실시간 협업공간 생성**
 - **일정 부여 기능을 통한 명확한 업무지시 가능**
 - **동료의 일정 확인을 통한 정확한 업무 이해 증가**
 - **채팅방을 활용한 손쉬운 의견 교환**

---

### 공통 사항
#### 커밋컨벤션
:ballot_box_with_check: Feat: 기능 (새로운 기능)  
:ballot_box_with_check: Fix: 버그 (버그 수정)  
:ballot_box_with_check: Refactor: 리팩토링  
:ballot_box_with_check: Design: CSS 등 사용자 UI 디자인 변경  
:ballot_box_with_check: Comment: 필요한 주석 추가 및 변경  
:ballot_box_with_check: Style: 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)  
:ballot_box_with_check: Docs: 문서 수정 (문서 추가, 수정, 삭제, README)  
:ballot_box_with_check: Test: 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)  
:ballot_box_with_check: Chore: 기타 변경사항 (빌드 스크립트 수정, assets, 패키지 매니저 등)  
:ballot_box_with_check: Init: 초기 생성  
:ballot_box_with_check: Rename: 파일 혹은 폴더명을 수정하거나 옮기는 작업만 한 경우  
:ballot_box_with_check: Remove: 파일을 삭제하는 작업만 수행한 경우  
:ballot_box_with_check: 제목 끝에 마침표(.) 금지하고 제목과 본문을 한 줄 띄워 분리하기  
:ballot_box_with_check: 본문은 "어떻게" 보다 "무엇을", "왜"를 설명하고 본문에 여러줄의 메시지를 작성할 땐 "-"로 구분한다.  
:white_check_mark: 꼬리말은 선택적으로 사용한다.  
:white_check_mark: Fixes: 이슈 수정중 (아직 해결되지 않은 경우)  
:white_check_mark: Resolves: 이슈 해결했을 때 사용  
:white_check_mark: Ref: 참고할 이슈가 있을 때 사용  
:white_check_mark: Related to: 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)  

***사용 예시***
```
# 제목은 최대 50글자까지 아래에 작성: ex) [Feat] Upload 기능 추가 (#123)
# 본문은 아래에 작성  ex) 이미지 업로드 기능을 이러이러한 이유로 추가 
# 꼬릿말은 아래에 작성: ex) Resolves: #123 Related to: #32, #21
``` 

#### Git 브랜치 전략

<img src='https://drive.google.com/uc?id=1Zzdfj0PwP8-icrCwGIwuNb8K52qotaEi'/><br>

:ballot_box_with_check: main: 배포 단계의 출시될 수 있는 브랜치  
:ballot_box_with_check: develop: 개발이 끝난 버전을 개발하는 브랜치   
:ballot_box_with_check: feature: 기능을 개발하는 브랜치  

---
## SSM Server Architecture
<img src='https://drive.google.com/uc?id=1deTB8WkCQe9UTjqvRUI8vCK26Ljy5sHG'/><br>

**1. Kafka**  
부하 분사을 위해서 서버 Scale out 시 websocket 및 SseEmitter의 세션 동기화 문제를 해결하기 위해 메세지를 주고 받을 수 있는 kafka broker 사용

**2. SCDF Batch**  
일정 알람을 위해 주기적으로 일정 조회하는 기능을 메인서버에서 분리 K8S의 SCDF를 활용해서 1분에 한번씩 Spring Batch를 실행

**3. AWS S3**  
SSM에서 사용하는 프로필 이미지를 저장 및 로드 하기 위해 AWS S3 활용

**4. WAS**  
kafka 외부브로커를 통해 두개 이상의 서버에서도 작동하게 설계 됐으며 본 프로젝트는 K8S의 LoadBalance 서비스에 의해 부하분산된다. 














