##  🔍ESP32의 GPIO란
***
### 1️⃣GPIO (General Purpose Input Output) : 
* 다목적 입출력 핀으로, 디지털 신호를 입력받거나 출력할 수 있습니다. 이 핀들은 다양한 목적으로 사용될 수 있으며, ESP32의 중요한 인터페이스 기능 중 하나입니다.
* ESP32는 최대 34개의 GPIO 핀을 제공합니다.

### 2️⃣GPIO 핀의 특징
**1. 다목적 핀 (General Purpose)**
* GPIO 핀은 입력(Input) 또는 출력(Output)으로 설정할 수 있습니다.
* 외부 장치(예: 버튼, 센서 등)에서 신호를 읽거나, LED나 모터 같은 장치를 제어하는 데 사용됩니다.

**2. 고성능 디지털 I/O 핀**
* 대부분의 핀은 3.3V 로직 레벨을 사용합니다. 
* 고속 PWM (Pulse Width Modulation), SPI, I2C, UART 같은 통신 프로토콜도 GPIO를 통해 구현할 수 있습니다.

**3. ADC (Analog-to-Digital Converter) 기능**
* 일부 GPIO 핀은 아날로그 입력을 받을 수 있습니다.
* ESP32는 18개의 12비트 ADC 입력 핀을 제공합니다 (0~4095 값 범위).

**4.DAC (Digital-to-Analog Converter) 기능**
* 두 개의 DAC 핀이 있어 디지털 신호를 아날로그 신호로 변환할 수 있습니다.

### 3️⃣ESP32 GPIO 핀 구성

**1. 사용 가능한 핀 (디지털 입출력)**

* GPIO0, GPIO2, GPIO4, GPIO5, '''
* 모두 디지털 입출력으로 사용 가능.

**2. 입력 전용 핀 (아날로그 입력 전용 포함)**

* 이 핀들은 디지털 출력을 할 수 없고, 입력 기능만 가능합니다.

| 핀 번호 | 기능          | 설명                        |
|---------|---------------|---------------------------|
| GPIO34  | ADC1 입력 전용 | 아날로그 입력만 가능.      |
| GPIO35  | ADC1 입력 전용 | 아날로그 입력만 가능.      |
| GPIO36  | ADC1 입력 전용 | 아날로그 입력만 가능.      |
| GPIO39  | ADC1 입력 전용 | 아날로그 입력만 가능.      |

**3. PWM 출력 가능 핀 (LED, 모터 제어 등)**

ESP32는 16개의 PWM 채널 (0~15) 을 제공하며, 거의 모든 핀에서 PWM 신호 생성을 할 수 있습니다.

| 핀 번호(권장)             | 주의사항                   |
|--------------------------|---------------------------|
| GPIO0~GPIO19             | 문제 없이 사용 가능         |
| GPIO21~GPIO23            | 문제 없이 사용 가능         |
| GPIO25~GPIO27            | 문제 없이 사용 가능         |
| GPIO32~GPIO33            | 문제 없이 사용 가능         |
| 제한 핀: GPIO6~11        | SPI Flash 전용 (사용 불가)  |

**4. DAC 출력 가능 핀 (디지털-아날로그 변환)**

ESP32는 2개의 8비트 DAC 핀을 제공합니다.

| 핀 번호  | 기능   |
|----------|--------|
| GPIO25   | DAC1    |
| GPIO26   | DAC2    |

**5. Wi-Fi 사용 시 제한되는 핀 (ADC2 핀)**

ESP32의 ADC는 두 가지 그룹 (ADC1, ADC2) 으로 나뉩니다.
* ADC2 핀은 Wi-Fi 사용 시 비활성화됩니다.
* 따라서 Wi-Fi를 사용하면서 아날로그 입력을 처리하려면 ADC1 핀 (GPIO32~39) 을 사용해야 합니다.


## 🔍디지털 출력이란
***
디지털 출력 (Digital Output) 은 ESP32의 GPIO 핀을 사용하여 외부 장치에 전압 신호를 보내어 제어하는 방식입니다.
이 방식은 ON(1) 또는 OFF(0) 두 가지 상태만을 가질 수 있습니다.

**📌디지털 출력의 특징**

1.HIGH (1):
* 핀에 3.3V 전압이 출력됨.
* 외부 장치가 활성화되는 상태 (예: LED 켜짐).

2.LOW (0):
* 핀에 0V 전압 (GND) 이 출력됨.
* 외부 장치가 비활성화되는 상태 (예: LED 꺼짐).

3.용도:
* LED 켜기/끄기
* 릴레이 제어 (전원 ON/OFF)
* 모터 드라이버 제어
* 트랜지스터 스위치 제어 등

**💡 핵심 개념**
>  디지털 출력은 HIGH(1) 또는 LOW(0) 두 가지 상태만 존재함.

> 외부 장치를 제어할 때, 핀을 OUTPUT으로 설정하고 digitalWrite() 함수를 사용함.

> ESP32는 모든 GPIO 핀을 디지털 출력으로 사용할 수 있음 (입력 전용 핀 제외).


## 🔍ESP32 GPIO 실습
***
### 1️⃣디지털 출력 (LED 켜고 끄기)💡
ESP32의 디지털 출력 기능을 사용하여 LED 모듈을 켜고 끄는 실습

**📌준비물**
* ESP32 보드 (ESP32-WROOM-32)
* LED 모듈 (KS0232 모듈 또는 유사한 LED 모듈)
* 점퍼 와이어 (Male to Female)

**📌회로 연결 방법**

| ESP32 핀 번호 | LED 모듈 핀 |
|--------------|-------------|
| GPIO4 (D4)    | S (신호)     |
| GND           | - (GND)      |
| 3.3V          | + (전원)     |

<img src="https://github.com/user-attachments/assets/8f281485-77f6-4f5f-b194-8afb27f974ac" width="400">

* S (신호 핀): ESP32의 GPIO4 핀과 연결
* V (전원 핀): ESP32의 3.3V 핀과 연결
* G (GND 핀): ESP32의 GND 핀과 연결

**📌코드 작성 (LED 제어하기)**

```cpp
#define LED_PIN 4

void setup() {
  pinMode(LED_PIN, OUTPUT); 
}

void loop() {
  digitalWrite(LED_PIN, HIGH); 
  delay(1000);                 
  digitalWrite(LED_PIN, LOW);   
  delay(1000);                 
}
```

`#define LED_PIN 4`:
* LED 모듈의 신호 핀(S)이 연결된 ESP32의 GPIO 핀 번호를 정의함.

`pinMode(LED_PIN, OUTPUT);`:
* 설정된 핀을 출력 모드로 설정함.

`digitalWrite(LED_PIN, HIGH);`:
* GPIO4 핀에 3.3V 전압을 출력하여 LED를 킴.

`delay(1000);`:
* 1초 동안 대기함 (1000 밀리초 = 1초)

`digitalWrite(LED_PIN, LOW);`:
* GPIO4 핀을 GND로 설정하여 LED를 끔.

https://github.com/user-attachments/assets/0b7d9f5c-0b66-4397-9eff-30e63b3b8f9e

(LED 켜고 끄는 실습 실행 결과)


### 2️⃣아날로그 출력 PWM (LED 밝기 조절)💡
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


### 3️⃣디지털 입력 (버튼을 이용한 LED 제어)💡
 ESP32의 디지털 입력 기능을 사용하여 버튼을 눌렀을 때 LED가 켜지고, 버튼에서 손을 떼면 LED가 꺼지도록 만드는 실습

**🔍 1. 디지털 입력이란**

디지털 입력 (Digital Input) 은 외부 장치(버튼, 스위치 등)로부터 신호를 받아서 ESP32가 이를 인식하는 방식입니다.
* HIGH (1): 버튼이 눌렸을 때 (전압이 인가될 때).
* LOW (0): 버튼이 눌리지 않았을 때 (전압이 연결되지 않을 때).

**📌준비물**
* ESP32 보드 (ESP32-WROOM-32)
* LED 모듈 (KS0232 모듈 또는 유사한 LED 모듈)
* 버튼 모듈 (간단한 푸시 버튼)
* 점퍼 케이블 (Male to Female)

**📌회로 연결 방법**

| ESP32 핀 번호 | 모듈      | 연결 핀  |
|--------------|-----------|----------|
| GPIO4 (D4)    | LED 모듈   | S (신호)  |
| GND           | LED 모듈   | - (GND)   |
| GPIO33 (D33)  | 버튼 모듈  | S (신호)  |
| GND           | 버튼 모듈  | - (GND)   |

<img src="https://github.com/user-attachments/assets/5def3bb5-2802-4b60-96e5-a11680ec2399" width="400">


**📌코드 작성 (버튼 입력을 이용한 LED 제어)**

```cpp
#define LED_PIN 4
#define BUTTON_PIN 33

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT);
}

void loop() {
  if (digitalRead(BUTTON_PIN) == HIGH) {
    digitalWrite(LED_PIN, HIGH);
  } else {
    digitalWrite(LED_PIN, LOW);
  }
}
```
핀 설정 (`pinMode()`)
* `LED_PIN (GPIO4)` → 출력 모드 (`OUTPUT`)
* `BUTTON_PIN (GPIO33)` → 입력 모드 (`INPUT`)

디지털 입력 (`digitalRead()`)
* `digitalRead(BUTTON_PIN)` 함수를 사용하여 버튼의 상태를 읽음.
* 버튼이 눌리면 HIGH, 눌리지 않으면 LOW 값이 반환됨.

디지털 출력 (`digitalWrite()`)
* 버튼 상태가 HIGH일 때 LED를 켜고 (`digitalWrite(LED_PIN, HIGH);`),
* 버튼 상태가 LOW일 때 LED를 끄게 됨. (`digitalWrite(LED_PIN, LOW);`).

https://github.com/user-attachments/assets/19086df1-2030-494a-b47a-8deeab31bd9f

(버튼 입력을 이용한 LED 제어 실습 실행 결과)

### 4️⃣디지털 입력 (버튼을 눌렀을 때 LED가 꺼지도록 만들기)💡 - 응용

**📌준비물 및 회로 연결 방법 위 실습과 동일함**

**📌코드 작성 (버튼 눌렀을 때 LED 소등)**

```cpp
#define LED_PIN 4          // LED 모듈의 신호 핀 (GPIO4)
#define BUTTON_PIN 33       // 버튼 모듈의 신호 핀 (GPIO33)

void setup() {
  pinMode(LED_PIN, OUTPUT);            // LED 핀을 출력 모드로 설정
  pinMode(BUTTON_PIN, INPUT_PULLUP);    // 버튼 핀을 입력 모드로 설정 (내부 풀업 저항 사용)
}

void loop() {
  if (digitalRead(BUTTON_PIN) == LOW) {  // 버튼이 눌렸다면 (LOW 상태)
    digitalWrite(LED_PIN, LOW);          // LED 끄기
  } else {                                // 버튼이 눌리지 않았다면 (HIGH 상태)
    digitalWrite(LED_PIN, HIGH);         // LED 켜기
  }
}
```
핀 설정 (`pinMode()`):
* `LED_PIN (GPIO4)` → 출력 모드 (`OUTPUT`)
* `BUTTON_PIN (GPIO33)` → 입력 모드 (`INPUT_PULLUP`)
 * `INPUT_PULLUP` 설정으로 인해 내부 풀업 저항이 활성화 됨.
 * 버튼이 눌리지 않으면 HIGH, 눌리면 LOW 상태가 됨.

디지털 입력 (`digitalRead()`)
* `digitalRead(BUTTON_PIN)` 함수로 버튼의 상태를 읽음.
* 버튼이 눌리면 LOW, 눌리지 않으면 HIGH 값이 반환.

디지털 출력 (`digitalWrite()`)
* 버튼이 눌렸을 때 (LOW): LED를 끄기 (`digitalWrite(LED_PIN, LOW);`)
* 버튼이 눌리지 않았을 때 (HIGH): LED를 켜기 (`digitalWrite(LED_PIN, HIGH);`)


https://github.com/user-attachments/assets/62ac7b97-e882-4769-b7a5-304cba5a6fae

(버튼을 눌렀을 때 LED가 꺼지도록 만드는 실습 실행 결과)

## 🔍풀업 저항(Pull‐up Resistor)과 풀다운 저항(Pull‐down Resistor)
***
ESP32와 같은 디지털 회로에서 입력 신호의 안정성을 보장하기 위해 풀업 저항(Pull-up Resistor) 과 풀다운 저항(Pull-down Resistor) 이 사용됩니다.
입력 핀의 값이 불안정하게 변하는 현상(플로팅, Floating Issue) 을 방지하는 중요한 역할을 합니다.

### 1️⃣플로팅(Floating) 현상이란
* 특정 입력 핀이 어떠한 전압(VCC 또는 GND)에 연결되지 않은 상태를 의미합니다.
* 전압이 불안정하여, 0V, VCC 또는 그 사이의 값이 될 수 있어 예측 불가능한 상태가 발생합니다.

### 2️⃣풀업 저항 (Pull-up Resistor)
* 입력 핀을 기본적으로 HIGH (1, VCC) 상태로 유지하는 저항입니다.
* 버튼이 눌리지 않았을 때는 HIGH 상태를 유지하고,
버튼이 눌렸을 때는 LOW (0, GND) 상태로 전환됩니다.

### 3️⃣풀다운 저항 (Pull-down Resistor)
* 입력 핀을 기본적으로 LOW (0, GND) 상태로 유지하는 저항입니다.
* 버튼이 눌리지 않았을 때는 LOW 상태를 유지하고,
버튼이 눌렸을 때는 HIGH (1, VCC) 상태로 전환됩니다.

### 4️⃣풀업 저항과 풀다운 저항 비교 표

| 저항 종류    | 기본 상태 (버튼 OFF) | 버튼 ON 시 상태 |
|--------------|---------------------|------------------|
| 풀업 저항     | HIGH (1, VCC)        | LOW (0, GND)      |
| 풀다운 저항   | LOW (0, GND)         | HIGH (1, VCC)     |

### 5️⃣플로팅 방지 방법 (ESP32 사용 시)

`pinMode(BUTTON_PIN, INPUT_PULLUP);  // 버튼 핀을 풀업 입력으로 설정`
버튼이 눌리지 않은 상태일 때 HIGH (1) 값이 유지됩니다.

### 💡 정리:
> 풀업 저항: 기본값은 HIGH 상태로 유지하고, 버튼을 눌렀을 때 LOW 로 변환.

> 풀다운 저항: 기본값은 LOW 상태로 유지하고, 버튼을 눌렀을 때 HIGH 로 변환.

> 플로팅 현상 방지: ESP32의 INPUT_PULLUP 옵션을 사용하여 풀업 저항을 설정하면 외부 저항 없이 안정적인 신호 입력이 가능.


## 🔍옴의 법칙(Ohm's Law)
***

옴의 법칙(Ohm's Law) 은 전기 회로에서 전압(Voltage, V), 전류(Current, I), 저항(Resistance, R) 사이의 관계를 설명하는 기본적인 법칙입니다.

### 📌 옴의 법칙 공식:
* `V=I×R`

### 📌각 변수의 의미:
* V (전압, 볼트): 전자의 흐름을 밀어주는 힘.
* I (전류, 암페어): 전자의 흐름.
* R (저항, 옴): 전자의 흐름을 방해하는 요소.

[ `I = \frac{V}{R} \quad \text{(전류 구하기)} ] [ R = \frac{V}{I} \quad \text{(저항 구하기)}` ]

### 💡 정리:
> 옴의 법칙은 전압, 전류, 저항 사이의 관계를 간단하게 표현함.

> 이 공식을 변형하여 필요한 값을 쉽게 계산할 수 있음.

> 전류를 측정할 수 없지만 전압과 저항을 알고 있다면 I = V / R 공식을 사용하여 계산할 수 있음.

