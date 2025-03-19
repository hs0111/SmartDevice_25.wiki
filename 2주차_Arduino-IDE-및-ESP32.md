******IDE******
***

**1.IDE란?**

* IDE(Integrated Development Environment)는 소프트웨어 개발을 위한 도구들을 하나의 인터페이스에서 제공하는 소프트웨어입니다.
* 코드 편집기, 컴파일러, 디버거, 빌드 자동화 도구, 버전 관리 도구 등이 포함됩니다.
* ✅ 쉽게 말하면, 프로그래밍을 하기 위한 "올인원" 도구라고 보면 됩니다.

**2. IDE를 왜 사용할까?**

* ✔ 코드 작성이 편리함 → 코드 자동 완성, 문법 강조 기능 제공
* ✔ 컴파일과 실행이 간편함 → 한 번의 클릭으로 프로그램 실행 가능
* ✔ 디버깅(오류 수정)이 쉬움 → 오류를 바로 표시하고 해결 방법도 제안해 줌
* ✔ 여러 도구를 한 곳에서 사용 가능 → 빌드, 테스트, 배포 기능까지 지원
* ✔ 협업이 쉬움 → Git 같은 버전 관리 시스템과 연동 가능
즉, 개발 속도를 높이고, 실수를 줄이며, 효율적인 작업이 가능해집니다.

**3. IDE의 종류**

| IDE 이름           | 주로 사용하는 언어    | 특징 |
|-------------------|-----------------|------------------------------------------------|
| **Visual Studio** | Python, JavaScript, C++, Java 등   | 가볍고 확장성이 뛰어난 오픈소스 IDE |
| **Eclipse**       | Java            | 오랜 역사를 가진 Java 기반의 IDE, 플러그인을 통해 다양한 언어 지원 |
| **IntelliJ IDEA** | Java, Kotlin    | 스마트 코드 완성 기능, JVM 기반 언어에 최적 |
| **PyCharm**       | Python          | Python 개발을 위한 최적화된 환경,강력한 디버깅 및 코드 분석 기능 제공 |
| **Android Studio** | Java, Kotlin   | Android 앱 개발을 위한 Google 공식 IDE, 다양한 에뮬레이터 및 UI 디자인 기능 제공 |
| **Xcode**         | Swift, Objective-C | macOS 및 iOS 개발을 위한 Apple 공식 IDE, UI 디자인 및 시뮬레이터 기능 제공 |



******Arduino IDE 2.0 설치방법 및 설정,실행******
***
Arduino IDE 2.0 설치
1. Arduino 사이트에 들어갑니다.
* [Arduino 공식 사이트](https://www.arduino.cc/en/software)

![image](https://github.com/user-attachments/assets/0920b565-8c2f-488c-a2c1-d193b11b40c0)

![image](https://github.com/user-attachments/assets/45935088-4ed7-4a7d-ba9a-cfd53055b25f)

![image](https://github.com/user-attachments/assets/69408639-c398-4824-a47d-80a3f9e57caa)
다운로드 완료!


2. ESP32 개발환경 설정
* ESP32 보드를 Arduino IDE에서 인식하고 프로그래밍할 수 있도록 설정해야 합니다.

![image](https://github.com/user-attachments/assets/2ac46148-09f8-42f4-9dc3-59a9a1080ce4)

![image](https://github.com/user-attachments/assets/4f997fa7-e78d-44c7-b5bf-b793ea9f2559)
* 파일을 누르고 기본설정으로 들어갑니다.

![image](https://github.com/user-attachments/assets/76afb8a9-5816-47ea-adcd-fe6020b5d310)
* Additional boards URLs에 https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json 를 추가합니다.

![image](https://github.com/user-attachments/assets/02394879-e261-416a-8048-26c90e0a60ac)
* 그 다음 보드매니저에서 esp32 by Espressif Systemsf 를 다운로드 해줍니다

![image](https://github.com/user-attachments/assets/01e55a63-c2e3-40e1-8216-a8dbcb6f0a0e)
* 시리얼 드라이버(CP210x) 설치하고 장치관리자에서 포트가 정상적으로 연결이 되었는지 확인합니다.
* 그리고 드라이버 업데이트를 시켜줍니다.

![image](https://github.com/user-attachments/assets/3145a3cb-3d0d-4893-84bb-e17f88db6ef2)

![image](https://github.com/user-attachments/assets/1c2b7c3d-f9b6-44d8-81ac-6d1c998779c4)
* 보드 및 포트를 선택해줍니다.(미리 ESP32장치를 컴퓨터에 연결해 놓아야 합니다.)

![image](https://github.com/user-attachments/assets/937e0a55-a80b-4bb5-85bf-e77c692aa1a0)
* file - examples - Basics - Blink 순으로 눌러준 뒤 화살표 버튼을 눌러주면 esp32보드의 LED가 깜빡이는 것을 볼 수 있습니다.

![image](https://github.com/user-attachments/assets/bcadb1fc-abf0-41cd-88de-e175984fa041)


**결론**

***

* IDE는 프로그래밍을 더 편하게 사용할 수 있도록 도와주는 개발 도구입니다.
어떤 IDE를 사용할지는 개발하려는 프로그램과 사용하는 언어에 따라 달라질 수 있습니다.😊


