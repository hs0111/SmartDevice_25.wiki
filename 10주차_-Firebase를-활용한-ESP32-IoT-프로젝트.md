## 🔍 Firebase

***

### 1️⃣Firebase란?:
* Google에서 제공하는 모바일 및 웹 애플리케이션 개발 플랫폼
* 백엔드 기능을 클라우드에서 제공해 주기 때문에, 개발자가 복잡한 서버 구축 없이도 빠르게 앱을 개발하고 배포할 수 있게 해줌

### 2️⃣주요 기능:
<html>
<body>
<!--StartFragment--><html><head></head><body>

구분 | 설명
-- | --
인증(Authentication) | 이메일/비밀번호, 구글, 페이스북, 애플 등의 SNS 계정으로 로그인 기능 제공
실시간 데이터베이스 (Realtime Database) | 실시간 동기화를 지원하는 NoSQL 데이터베이스
Cloud Firestore | 구조화된 NoSQL 데이터베이스, 더 나은 쿼리 기능과 확장성 제공
클라우드 스토리지 (Cloud Storage) | 이미지, 동영상 등 대용량 파일 저장을 위한 클라우드 저장소
Cloud Functions | 서버리스 백엔드 기능. 이벤트 기반으로 작동하는 함수(예: 사용자 가입 시 이메일 전송)
호스팅 (Hosting) | 정적 웹 사이트를 빠르게 배포할 수 있는 CDN 기반의 호스팅
분석 (Analytics) | 앱 사용자의 행동을 분석하고 사용자 그룹을 나누는 데 사용됨
Crashlytics | 실시간 오류 추적 및 디버깅 도구

</body></html><!--EndFragment-->
</body>
</html>

### 3️⃣Firebase의 장점:
* 백엔드 인프라 구축 없이 빠른 개발 가능
* 다양한 플랫폼(Android, iOS, Web)을 동시에 지원
* Cloud Firestore 및 Realtime Database를 통한 구조화된 데이터 저장
* 장기간 데이터 보존이 가능하여 사용자 행동 분석 및 이력 추적에 용이
* 실시간 데이터 동기화 기능으로, 여러 디바이스 간 실시간 데이터 공유 가능
* Google Analytics for Firebase를 통한 사용자 행동 및 앱 성능 분석
* 
* Google Cloud Platform과 통합 가능
* 무료 요금제(Spark plan)부터 시작 가능

## 🔍 NTP (Network Time Protocol)

***

### 1️⃣NTP란?:
컴퓨터 시스템들이 인터넷 또는 로컬 네트워크를 통해 정확한 시각을 동기화할 수 있도록 도와주는 통신 프로토콜
* 기준 시간: UTC (Coordinated Universal Time
* 목적: 여러 장치 간의 시각 일치 유지
* 정의 기관: IETF (Internet Engineering Task Force)
* 표준 문서: RFC 5905

### 2️⃣NTP의 필요성:
<html>
<body>
<!--StartFragment--><html><head></head><body>

문제 상황 | 해결 방법
-- | --
서버 간 로그 시간 불일치 | 정확한 시각 동기화 필요
데이터베이스 복제 오류 | 동일한 타임스탬프 유지
보안 인증서 오류 | 정확한 유효기간 비교
IoT, 금융 등 실시간 처리 | 정밀한 시계 일치 필요

</body></html><!--EndFragment-->
</body>
</html>

### 3️⃣NTP 작동 원리:

```cpp
[ESP32] ──요청──▶ [NTP 서버]
          ◀─응답──
```
* ESP32와 같은 디바이스가 인터넷상의 NTP 서버에 현재 시간을 요청
* 서버는 응답으로 정확한 UTC 시간을 전송
* ESP32는 이를 수신하여 내부 시간을 보정

## 🔍 조도 센서

***

### 1️⃣조도 센서란?:
* 조도 센서는 빛의 밝기(조도, Lux)를 측정하는 센서
* 아날로그 값 또는 디지털 값으로 주변 광량을 감지하여 기기에 전달
* 사람이 느끼는 밝기와 유사하게 반응하며, 실내외 자동 조명, 스마트 디바이스, IoT 환경 감지 등에 널리 활용

### 2️⃣조도 센서의 종류:

| 종류                  | 특징                                | 인터페이스 |
|-----------------------|-------------------------------------|-------------|
| **CDS 셀 (광저항)**    | 저렴하고 단순, 정확도 낮음            | 아날로그     |
| **Photodiode**        | 응답속도 빠름, 정밀한 측정            | 아날로그     |
| **TSL2561 / BH1750**  | 디지털 출력, 고정밀                   | I2C         |
| **APDS-9960**         | 조도 외 제스처 인식 지원              | I2C         |

## 🔍 실습1_ Firebase를 활용한 ESP32 IoT

***

### 1️⃣Firebase 프로젝트 설정



