# 🔍스마트디바이스실습 NTP 서버 활용 실습

***

## 🔍NTP란

* Network Time Protocol의 약자로, 네트워크 상에서 시간 정보를 주고받아 컴퓨터나 장치의 시계를 정확하게 맞추는 역할을 함.
* 985년 David L. Mills 박사가 개발했고, 지금도 인터넷과 다양한 네트워크 환경에서 표준 시간 동기화 방식으로 널리 사용되고 있음.
 
### 1️⃣ NTP 필요성
* 보안 로그 정확성 확보
* 분산 시스템 동기화 유지
* 금융 거래 시간 신뢰성 보장

### 2️⃣ NTP 주요 서버
* `pool.ntp.org`: 전 세계 분산형 서버
* `time.nist.gov`: 미국 NIST 제공
* `time.windows.com`: Microsoft 기본 서버

***

## 🔍OLED 디스플레이란

OLED(Organic Light Emitting Diode): 전류가 흐를 때 자체적으로 빛을 내는 유기 발광 다이오드
백라이트가 필요하지 않아 더 얇고, 전력 소모가 적으며, 밝고 선명한 화질을 구현할 수 있다.
* 크기: 일반적으로 0.96인치, 1.3인치, 1.5인치
* 해상도: 128x64, 128x32 해상도
* 색상: 단색(흰색, 파랑 등) 또는 컬러 OLED가 있으며, 본 강의에서는 단색 OLED를 사용

***

## 🔍I2C 인터페이스란

I2C(Inter-Integrated Circuit): 마이크로컨트롤러(ESP32 등)와 주변 장치(OLED, 센서 등)를 연결하는 직렬 통신 프로토콜
* SDA (Serial Data): 데이터 전송 라인
* SCL (Serial Clock): 클럭 신호 라인
* 통신 속도: 표준 모드(100kHz), 패스트 모드(400kHz) 등

***

## 🔍OLED 제어를 위한 라이브러리

* Adafruit_SSD1306: OLED 드라이버 라이브러리
* Adafruit_GFX: 기본 그래픽 처리 라이브러리

> ESP32에서 OLED를 제어하려면 아래 라이브러리를 설치!

***
## 🔍NTP 서버 활용 실습
ESP32를 사용하여 NTP(Network Time Protocol) 서버에서 시간을 가져오고, OLED 디스플레이에 현재 시간을 표시하는 디지털 시계를 제작한다.

### 1️⃣ 준비물
* ESP32
* ESP32 확장 실드
* OLED 디스플레이

### 2️⃣ 회로연결

<img src="https://github.com/user-attachments/assets/ab184848-a460-4abb-b0a4-c17272ae86b3" width="400">


### 3️⃣ 아두이노 IDE 라이브러리 설치

* Adafruit_SSD1306: OLED 드라이버 라이브러리
* Adafruit_GFX: 기본 그래픽 처리 라이브러리

<img src="https://github.com/user-attachments/assets/0a81ad26-3862-4ad2-b8be-4fc024925a71" width="400">


### 4️⃣ 코드 작성 ("Hello, World!" 출력 )
```cpp

#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("OMG ~!");

  display.display();
  delay(2000);
}
```

### 5️⃣ 실습 결과

<img src="https://github.com/user-attachments/assets/af0414a6-1e9b-4bf8-b347-a6d60513bce6" width="400">


***


### 1️⃣코드 작성 ( NTP서버 활용 OLED에 실시간 시계표시 )
```cpp
#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "Your_SSID";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "Your_Password";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}

void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();

  delay(1000);
}
```

### 2️⃣ 실습 결과
<img src=" " width="400">
