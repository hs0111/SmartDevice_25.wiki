## 🔍 ESP32 PWM 설정 함수 변경 (`ledcAttachPin → ledcAttach`)

***

ESP32의 PWM(Pulse Width Modulation) 설정 방식이 Arduino-ESP32 코어 버전 3.0.0부터 변경되었습니다.
기존에는 PWM 설정에 두 개의 함수 (`ledcSetup`, `ledcAttachPin`) 를 사용했지만
새로운 버전에서는 `ledcAttach()` 함수 하나로 통합되어 더 간단하게 사용할 수 있습니다.
➡️ 이 변경 사항은 기존 코드를 그대로 사용하려는 사용자에게 영향을 줄 수 있으므로 코어 버전에 맞는 코드를 사용하는 것이 중요함!

**📌 코어 버전별 함수 비교**

| Arduino-ESP32 코어 버전  | 사용 함수 구조   |
|----------|--------|
| 2.x.x 이하   | `ledcSetup(channel, freq, resolution);` `ledcAttachPin(pin, channel);` |
| 3.x.x 이상   | `ledcAttach(pin, freq, resolution);`    |

**📌사용자 대응 방법**

🔹 코어 버전 3.x.x 이상 사용자
* ledcAttach() 하나만 사용하면 PWM 설정과 핀 연결이 동시에 됩니다.
```cpp
ledcAttach(4, 5000, 8);  // GPIO4 핀에 주파수 5kHz, 해상도 8비트 PWM 설정
```

🔹 코어 버전 2.x.x 사용자
* 기존 방식 그대로 사용 가능합니다.
```cpp
ledcSetup(0, 5000, 8);   // 채널 0, 5kHz, 8비트 해상도
ledcAttachPin(4, 0);     // GPIO4를 채널 0에 연결
```

🔹 코어 버전 확인 및 변경
* Arduino IDE → 보드 매니저(Board Manager) 에서 ESP32 보드의 버전을 확인하거나, 필요한 경우 2.x.x로 다운그레이드할 수 있습니다.

**💡 정리**
> ESP32에서 PWM을 설정하는 방식은 코어 버전 3.x.x 이후부터 간소화됨

> 프로젝트에 맞는 코어 버전과 함수 구조를 사용하는 것이 중요

> 기존 코드를 그대로 사용하고 싶다면 코어 버전을 2.x.x로 유지하거나 코드를 새 방식으로 업데이트해야 함

## 🔍ADC(Analog‐to‐Digital Converter)– 아날로그 입력 기능

***

### 1️⃣ADC란? :
ADC(Analog-to-Digital Converter) 는 아날로그 신호(연속적인 전압 값) 를 디지털 값(이산적인 숫자) 으로 변환하는 기능입니다.
ESP32는 내부에 ADC 회로를 내장하고 있어서, 센서 값(가변 저항, 온도센서 등) 을 읽을 때 유용하게 사용됩니다.

### 2️⃣사용하는 이유 : 
현실의 대부분 센서들은 아날로그 값을 출력합니다.(조도 센서나 가변 저항은 전압 값으로 상태를 표현함)
➡️하지만 마이크로컨트롤러(ESP32)는 디지털 신호(0과 1) 만 이해할 수 있기 때문에
ADC를 통해 아날로그 → 디지털로 변환해야 합니다.

### 3️⃣ADC 기본 공식 및 동작 방식
ESP32는 일반적으로 12비트 해상도의 ADC를 사용하며 이는 아래와 같은 범위의 값을 가집니다 :
* 입력 전압 범위: 0V ~ 3.3V
* 출력 디지털 값 범위: 0 ~ 4095 (2¹² - 1)

| 입력 전압        | 디지털 값 (12비트 기준)  |
|-----------------|------------------|
| 0V              | 0            |
| 1.65V           | 약 2047      |
| 3.3V            | 4095         |

### 4️⃣ESP32의 ADC 핀 구성 요약

| ADC 그룹 | 핀 번호      | 주의사항  |
|--------------|-----------|----------|
| GADC1    | GPIO32 ~ GPIO39   | Wi-Fi 사용 시에도 동작 가능  |
| ADC2          | GPIO0, 2, 4, 1215, 2527  | Wi-Fi 사용 시 읽기 불가   |
 
!! 중요: Wi-Fi를 사용하는 프로젝트에서는 ADC1 핀만 사용하는 것이 안정적입니다.

### 5️⃣예제 코드 (가변 저항 값 읽기)
```cpp
#define POT_PIN 34  // 가변 저항이 연결된 ADC1 핀 (입력 전용 핀)

void setup() {
  Serial.begin(115200);
}

void loop() {
  int analogValue = analogRead(POT_PIN);  // 0~4095 범위의 값
  Serial.println(analogValue);
  delay(200);
}
```

## 🔍DAC(Digital‐to‐Analog Converter)– 아날로그 출력 기능

***

### 1️⃣DAC란? : 
DAC(Digital-to-Analog Converter) 는 디지털 값(숫자) 을 아날로그 전압(연속적인 값) 으로 변환하는 장치입니다.
ESP32는 내장 DAC 기능을 통해 특정 GPIO 핀에서 아날로그 전압을 직접 출력할 수 있습니다.

### 2️⃣사용하는 이유 :
* DAC는 디지털 값을 아날로그 전압으로 바꾸는 기능입니다.
* 볼륨 조절, 오디오 신호 생성, 센서 시뮬레이션 등에 사용됩니다.
* PWM도 유사한 아날로그 출력 효과를 만들 수 있지만 DAC은 진짜 전압 출력을 생성합니다.

### 3️⃣ ESP32 DAC 사양 요약

| 항목            | 내용       |
|----------------|-----------------|
| 출력 해상도     | 8비트 (0~255) |
| 출력 전압       | 약 0V ~ 3.3V (비례 출력)  |
| 지원 핀         | GPIO25 (DAC1), GPIO26 (DAC2)  |

### 4️⃣예제 코드(DAC을 이용한 전압 출력)
```cpp
void setup() {
  // 초기 설정 없음
}

void loop() {
  for (int i = 0; i <= 255; i++) {
    dacWrite(25, i);  // GPIO25(DAC1) 핀에 아날로그 전압 출력
    delay(10);
  }
}

```
### 5️⃣DAC vs PWM (비교)

| 항목              | DAC                         | PWM                                 |
|-------------------|------------------------------|--------------------------------------|
| 방식              | 직접 전압 출력               | 빠른 ON/OFF로 평균 전압 흉내냄         |
| 핀 제한           | GPIO25, GPIO26만 가능        | 대부분의 GPIO 사용 가능               |
| 출력 해상도       | 8비트 (0~255)                | 최대 16비트까지 가능                   |
| 정밀도 및 안정성  | 높음 (노이즈 적음)           | 비교적 노이즈 있음                     |

## 🔍PWM(Pulse Width Modulation)– 아날로그 출력처럼 사용하는 디지털 신호

***

### 1️⃣PWM란? : 
PWM(펄스 폭 변조)은 디지털 신호를 사용하여 아날로그 출력처럼 보이도록 하는 기법입니다. ESP32는 최대 16채널의 PWM 출력을 지원하며, 주로 LED 밝기 조절, 모터 속도 제어, 오디오 신호 생성 등에 활용됩니다.

### 2️⃣사용하는 이유 :
* 디지털 출력은 0V(LOW) 또는 3.3V(HIGH)만 출력할 수 있습니다.
* 조도 조절, 모터 속도 조절 등에서는 중간 전압이 필요한데, 이럴 때 PWM을 사용합니다.
* PWM은 ON 시간과 OFF 시간의 비율(Duty Cycle) 을 조절해 평균 전압을 만드는 방식입니다.

### 3️⃣ ESP32에서 PWM 사용 핀 & 특징

| 항목         | 설명                                                  |
|--------------|-------------------------------------------------------|
| PWM 핀 개수   | 최대 16채널 (채널마다 다른 GPIO에 할당 가능)           |
| 사용 가능 핀  | 대부분의 GPIO 사용 가능 (GPIO6~11 제외)               |
| 해상도       | 최대 16비트 (보통 8비트 = 0~255 사용)                 |
| 주파수       | 자유롭게 설정 가능 (보통 500Hz~20kHz 사용)            |

### 4️⃣ESP32 PWM 기본 코드 예제
```cpp
#define LED_PIN 4
#define PWM_CHANNEL 0
#define PWM_FREQ 5000
#define PWM_RESOLUTION 8

void setup() {
  ledcSetup(PWM_CHANNEL, PWM_FREQ, PWM_RESOLUTION);  // PWM 설정
  ledcAttachPin(LED_PIN, PWM_CHANNEL);               // GPIO4를 PWM 채널 0에 연결
}

void loop() {
  for (int duty = 0; duty <= 255; duty++) {
    ledcWrite(PWM_CHANNEL, duty);  // 듀티 사이클 증가 (LED 밝아짐)
    delay(10);
  }
  for (int duty = 255; duty >= 0; duty--) {
    ledcWrite(PWM_CHANNEL, duty);  // 듀티 사이클 감소 (LED 어두워짐)
    delay(10);
  }
}
```

### ⚠️ 주의 사항
* PWM은 실제 전압 출력을 생성하지 않습니다!
평균 전압을 흉내내는 디지털 신호입니다.
* GPIO6~11번 핀은 SPI 플래시 전용이므로 PWM에 사용하면 안 됩니다.

## 🔍ESP32 GPIO 입출력 실습

***

### 1️⃣아날로그 출력 PWM (LED 밝기 조절)💡
 ESP32의 PWM 기능을 사용하여 LED의 밝기를 점점 밝아졌다가 다시 어두워지게 만드는 실습

**📌준비물 및 회로 연결 방법 위 실습과 동일함**

**📌코드 작성 (LED 밝기 조절하기)**

```cpp
#define LED_PIN 4

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  for (int brightness = 0; brightness <= 255; brightness++) {
    analogWrite(LED_PIN, brightness);
    delay(10);
  }
  for (int brightness = 255; brightness >= 0; brightness--) {
    analogWrite(LED_PIN, brightness);
    delay(10);
  }
}
```

`for (int brightness = 0; brightness <= 255; brightness++) {`:
* LED 밝기를 점점 밝게 만들기

`analogWrite(LED_PIN, brightness);`:
* 밝기 값을 설정 (0~255)

`delay(10);`:
* 밝기가 변하는 속도를 조절

`for (int brightness = 255; brightness >= 0; brightness--)`:
* LED 밝기를 점점 어둡게 만들기

https://github.com/user-attachments/assets/e3d8b234-2e5c-49a9-80ff-7b71ac284eba

(LED 밝기를 조절하는 실습 실행 결과)

### 2️⃣ 아날로그 입력 실습 – 가변 저항으로 LED 밝기 조절 💡
가변 저항(Potentiometer)의 값을 ESP32의 ADC 기능으로 읽고
해당 값을 PWM 출력에 매핑하여 LED 밝기를 조절하는 방법을 실습

📌준비물
* ESP32 보드
* LED 모듈
* 가변 저항 모듈(아날로그 입력값 생성 (S, VCC, GND))
* 점퍼 케이블
* 브레드보드 (선택)

📌회로 연결 방법

| 모듈       | 핀 기능 | ESP32 핀 번호 |
|------------|---------|---------------|
| **LED 모듈**    | S       | GPIO4 (D4)     |
|            | VCC    | 3.3V          |
|            | GND    | GND           |
| **가변 저항**   | S       | GPIO34 (D34)   |
|            | VCC    | 3.3V          |
|            | GND    | GND           |

![image](https://github.com/user-attachments/assets/0a2a523b-f7be-47c7-9bb0-3916f9c7bf2b)

📌코드 작성(LED 밝기를 조절)

```cpp
const int potPin = 34;
const int ledPin = 4;
int potValue = 0;

void setup() {
  ledcSetup(0, 5000, 8);
  ledcAttachPin(ledPin, 0);
}

void loop() {
  potValue = analogRead(potPin);
  int brightness = map(potValue, 0, 4095, 0, 255);
  ledcWrite(0, brightness);
  delay(10);
}
```

* `potPin`은 ADC1 채널에 해당하며 Wi-Fi 사용 중에도 안정적으로 작동함
* `ledPin`은 PWM 출력을 위해 사용됨
* `potValue`는 `analogRead()`로 읽은 값을 저장하는 변수
* `ledcSetup()` 함수로 PWM 신호의 주파수(5000Hz) 와 해상도(8비트, 0~255) 를 설정함
* `ledcAttachPin()`은 LED가 연결된 핀(GPIO4)을 PWM 채널에 연결하여 PWM 출력이 가능함
* `analogRead(potPin)`은 0V3.3V 전압을 04095 범위의 정수 값으로 변환해 반환
* `map()` 함수는 이 값을 PWM에서 사용하는 0~255 범위의 값으로 변환
* `ledcWrite()` 함수는 PWM 채널 0에 변환된 밝기 값을 출력하여 LED 밝기를 조절
* `delay(10)`은 루프 사이에 잠깐 멈춤을 줘서 LED 밝기 변화가 부드럽게 보이도록 함.