## 1. 백엔드 단위 테스트 결과

**사용한 백엔드 단위 테스트 도구 : Junit5**

---

**채팅 방 목록 테스트**
- 채팅방 목록을 가져오는 API 요청을 올바르게 처리하는지 확인
-  테스트는 토큰과 함께 채팅방 정보를 전달하고, "backend/chat/rooms"으로 요청을 보내 해당 요청에 대해 채팅방을 조회 하는지 검증
![채팅 리스트 테스트](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/144295389/a743a6b1-c9c8-487a-9d50-30e2f45b1b43)
![스크린샷 2024-04-11 201224](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/144295389/01aa1299-9e99-43ec-97b9-943216e1ca59)

---

**일정 목록 테스트**
- 일정 목록을 가져오는 API 요청을 올바르게 처리하는지 확인
- 테스트는 토큰과 함께 일정 4/10 ~ 4/30일을 전달하고, "/calendar/event/list"으로 요청을 보내 해당 요청에 대해 일정을 조회 하는지 검증
![일정 리스트 테스트](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/144295389/c44517f9-eaef-4759-a444-ad472bcd8dd2)
![스크린샷 2024-04-11 201207](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/144295389/dac9de45-4214-435e-bdc0-b83bcd0f520c)

---

**회의실 목록 테스트**
- 모든 회의실 목록을 가져오는 API 요청을 올바르게 처리하는지 확인
- 테스트는 가짜 회의실을 하나 전달하고, "/meetingroom/list"으로 요청을 보내 해당 요청에 대해 회의실을 조회 하는지 검증
![회의실 리스트 테스트](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/144295389/b580ff52-0ad2-4ed8-a1ca-4d9bad10175c)
![스크린샷 2024-04-11 201235](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/144295389/a773496d-cf2a-4434-89e7-29c0c4d319b4)

---

**회원가입 및 로그인 테스트**
- 회원 가입 및 로그인 API 요청을 올바르게 처리하는지 확인
- 회원 가입 테스트는 유저의 정보를 "/member/signup"으로 Json으로 전달하고 추가로 프로필 이미지를 멀티파트 폼으로 전달 후 성공을 반환하는지 검증
![스크린샷 2024-04-11 172515](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/144295389/f66b5541-383c-4c6b-91a7-ea4126f652ee)
![스크린샷 2024-04-12 091804](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/144295389/32e02d0d-f173-43ca-a51e-01647061973f)

<br>

- 로그인 테스트는 "/member/login"으로 유저의 정보를 전달하고 성공을 반환하는지 검증
![로그인 테스트](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/144295389/a094e235-f473-406f-9c29-c8b489f8a256)
![스크린샷 2024-04-11 201743](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/144295389/69a34eaf-391b-4914-a1d1-b1fa9672badb)

## 2. frontend 단위 테스트 결과

**사용한 프론트 단위 테스트 도구 : Jest**

---

![스크린샷 2024-04-11 174050](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/144295389/0fd1ef04-28c5-47ee-b4fc-26f77db5cf92)

**회원가입 페이지 랜더링 및 회원가입 테스트**

1. 컴포넌트가 회원가입 텍스트를 랜더링 하는지 확인
2. 회원가입 페이지의 입력값 설정후 테스트  'input[type="file"]'찾고, 'handleFileUpload' 가 호출되는지 확인 

---

**캘린더 컴포넌트 날짜에 따른 이벤트 색상 테스트**

1. 날짜에 따른 이벤트 색상이 다른지 확인

---

**채팅방 페이지 랜더링 및 토글테스트**

1. 컴포넌트가 채널 텍스트를 렌더링 하는지 확인
2. 화살표가 토글되면 isArrowVisible 데이터 속성이 변경되는지 확인
3. 채팅룸 목록이 숨겨지면 isChatRoomListVisible 데이터 속성이 변경되는지 확인

## 3. 통합 테스트 결과
**사용한 프론트 단위 테스트 도구 : Selenium**

---


**회원가입 테스트**
- 회원 정보를 입력 받아서 회원가입이 되는지 확인해보는 테스트 <br>
![회원가입](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/4ed44a0e-075d-413b-9057-8cfd4eb5e193) <br>

- 데이터 입력 화면 <br>
![회원가입_결과](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/5edba740-1d55-4e70-bf23-807bd99f7510)



---

**로그인 테스트**
- 생성한 회원 아이디와 비밀번호를 통해서 로그인이 되는지 확인해보는 테스트 <br>
![로그인](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/5e0700c5-fdfe-4534-83ca-00a474f45dcd)
- 데이터 입력 화면 <br>
![로그인_결과_1](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/4f615bbc-76ba-4dc0-9f8c-06fb013c95af)<br>
- 결과 화면 <br>
![로그인_결과_2](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/3a97ba6f-1b9c-4ef4-9b5a-9bb0f08106e7)


---

**채팅방 생성 테스트**
- 새로운 채팅방을 생성하는 테스트 <br>
![채팅방생성](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/5485f43b-a400-478d-8ad2-e62fd5411891)

- 채팅방 정보 입력 창 확인 <br>
![채팅방_생성_1](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/465954e9-027d-4d82-b42f-7b16c2b9c4de) <br>

- 결과 화면 <br>
![채팅방_생성_2](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/fc0b0e2e-f9bc-46c4-b138-fadbbbe83f80)


---

**채팅방 입장 테스트**
- 채팅방에 접속하는 테스트 <br>
![채팅방 접속](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/16dc286a-cc3f-40c6-9e1f-a7a7ee1d71a7)

- 결과 화면 <br>
![채팅방접속_2](https://github.com/beyond-sw-camp/be02-fin-LAT32T-SSM/assets/80888180/4bfaac65-367b-4a1b-87d6-e91d873d40b6)


