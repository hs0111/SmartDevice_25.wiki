# 🔍 Node-RED 란

***

Node-RED는 JavaScript 기반의 플로우(Flow)-기반 개발 도구로, 데이터를 처리하고 외부 시스템과 연동할 수 있는 애플리케이션을 브라우저에서 블록처럼 드래그앤드롭하여 구성할 수 있습니다.

## 🔍 주요 특징

기능 | 설명
-- | --
 플로우 기반 UI | 복잡한 로직을 시각적으로 설계 가능 (드래그 & 드롭 방식)
 수많은 노드(Node) | HTTP, MQTT, WebSocket, Database, GPIO 등 다양한 입출력 노드
 로직 처리 가능 | 조건문, 함수(JavaScript 코드), 반복 등 로직 처리 가능
 확장성 | npm을 통해 커스텀 노드 추가 가능
 웹 기반 편집기 | 로컬 또는 원격에서 웹 브라우저로 접근 가능

## 🔍 Node-RED는 어떤 데서 쓰이나?

1. IoT 시스템 구축: 센서 데이터를 받아서 분석/저장하거나 자동화 제어

2. 홈 오토메이션: 스마트 홈 기기 연동 (예: 온도센서 → 에어컨 제어)

3. 웹 서비스 중개: API 데이터 가공, API 게이트웨이 역할

4. 모니터링 시스템: 서버 상태, 기기 상태 실시간 시각화



# 🔍 실습 Node-RED
1. https://nodejs.org/en/download Node.js 다운로드 및 설치

<img src="https://github.com/user-attachments/assets/2852fde7-3bbd-46ab-a341-6c585fe34bff" width="600">

2. cmd에 `npm install -g --unsafe-perm node-red` 입력 후 `node-red` 작성 http://127.0.0.1:1880/ <-- URL 실습 페이지 실행

<img src="https://github.com/user-attachments/assets/6d76e59c-e44f-4c66-95f0-e68a1baa865c" width="600">

<img src="https://github.com/user-attachments/assets/a5be2b06-7aa0-4f28-a416-58b6817bc721" width="600">

## 1. inject 노드 값 설정

**현재 시간 확인하기**

<img src="https://github.com/user-attachments/assets/847cdc91-fd4e-4dcf-a7a1-4e4dcacc2d70" width="600">

<img src="https://github.com/user-attachments/assets/a5a1530f-890e-4abe-8eb2-b785f6ddf59f" width="600">

<img src="https://github.com/user-attachments/assets/ba59fede-31e3-46ce-a5e8-ce8961d88869" width="600">

**'안녕하세요' 출력**

<img src="https://github.com/user-attachments/assets/55cf756b-6faf-408d-931c-56db35f7d0db" width="600">

<img src="https://github.com/user-attachments/assets/681f551e-8dff-4171-8104-e65610e15534" width="600">

## 2. 메시지 객체 출력

<img src="https://github.com/user-attachments/assets/fd214bfb-2ed1-42a1-9e7c-dcf2fb1b4489" width="600">

<img src="https://github.com/user-attachments/assets/22587c5a-8872-4d28-a143-38fa0fcd1f93" width="600">

### **실습 결과**

<img src="https://github.com/user-attachments/assets/d838f494-7bb2-4e95-9ade-382fca46178e" width="600">

## 3. 메시지 객체 속성 출력

<img src="https://github.com/user-attachments/assets/38dd9620-8342-4787-ab8a-e21187390b77" width="600">

<img src="https://github.com/user-attachments/assets/10014b34-bafc-45ae-a9c8-8baf86a89325" width="600">

<img src="https://github.com/user-attachments/assets/c4ca8f5d-c0dd-48cd-8254-457f0d3bf703" width="600">

### **실습 결과**

<img src="https://github.com/user-attachments/assets/ab264e0e-dab7-470a-8b3f-8221a0822f19" width="600">

## 4. function 노드

<img src="https://github.com/user-attachments/assets/2782c9e8-976b-444d-b4c4-4b7f6dfa2060" width="600">

<img src="https://github.com/user-attachments/assets/3757f111-04dc-48c5-8e77-d286c05caf7f" width="600">

 ### **실습 결과**

<img src="https://github.com/user-attachments/assets/9450c7d0-08bb-46e2-8f37-e6614bf22c17" width="600">

## 5. 덧셈처리 function

<img src="https://github.com/user-attachments/assets/9fa2d822-5e9e-4ace-9eec-a4e44d45b33e" width="600">

<img src="https://github.com/user-attachments/assets/2b82727f-b1db-453e-bee4-c89cd6e4bf8e" width="600">

<img src="https://github.com/user-attachments/assets/cc1afc8c-23ef-43f2-bb31-4c9bfb1c3d65" width="600">

 ### **실습 결과**

<img src="https://github.com/user-attachments/assets/e16aa74b-4b61-48ba-b2b1-85a790ddfdd7" width="600">


