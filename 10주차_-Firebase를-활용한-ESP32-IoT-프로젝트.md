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

# 🔍 실습1_ Firebase를 활용한 ESP32 IoT

***

### 1️⃣Firebase 프로젝트 설정

1. https://console.firebase.google.com/ 접속

2. 로그인 첫 화면에서 "프로젝트 만들기" 를 선택

3. "빌드 > Realtime Database" 섹션으로 이동 후, "데이터베이스 만들기" 를 클릭

4. 데이터베이스서버의위치를설정하고테스트모드로사용설정

5. 데이터베이스의URL을확인하고 복사, Database의읽기, 쓰기 규칙을 설정

6. Firebase 콘솔의 “빌드 → Authentication” 섹션으로이동하여시작하기를클릭

7. 익명(Anonymous) 방식을선택하고사용설정On

8. “프로젝트설정” 으로 이동 -> 탭에서 웹 API키를 확인하고 복사

### **📌실습 준비 사항**

* ESP32 개발 보드
* ESP32 확장 쉴드
* 빛 감지 센서
* Firebase 계정 (구글 아이디 사용)

<img src="https://github.com/user-attachments/assets/3e083eb1-c4db-4db4-88d8-8a7c1f8dc307" width="400">

### **라이브러리 설치**

<img src="https://github.com/user-attachments/assets/c5fb82db-2cf1-402e-a1b1-b32a94722d22" width="400">


### **프로젝트 실습 코드**
```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.setInt(firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.getInt(firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```

### **실습 결과**

# 🔍 실습2_ ESP32 IoT_빛 감지 센서 값 수집 및 로깅(센서값 측정 코드)

***

### **📌준비물 및 회로 연결 방법 위 실습과 동일함**

### **실습 코드**
```cpp
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```

### **실습결과**

<img src="https://github.com/user-attachments/assets/70d07dc1-5ede-4b87-9a4f-156e5853d11f" width="400">


# 🔍 실습3_ESP32 IoT_빛 감지 센서 값 수집 및 로깅(타임스탬프 기반 로깅 코드)

***

### **📌준비물 및 회로 연결 방법 위 실습과 동일함**

### **실습 코드**
```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST ""
#define FIREBASE_AUTH ""
#define WIFI_SSID ""
#define WIFI_PASSWORD ""


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}

```



