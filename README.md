# 스마트팜 컨트롤 앱 (Android)

블루투스로 스마트팜 키트와 연결해 **센서 값을 실시간으로 보고, 식물 생장 LED와 RGB 조명을 제어**하는 안드로이드 앱입니다.
펌웨어는 [smartfarmUno](https://github.com/ewan1998/smartfarmUno) 저장소에 있습니다.

> 팀 프로젝트 · 제작: 박태웅, 김현우

## 주요 기능

| 화면 | 기능 |
|---|---|
| **Home** | 조도, 토양 습도, 주변 온도, 주변 습도를 실시간으로 표시 |
| **Control** | Auto Mode 켜기/끄기, 식물 LED 수동 ON/OFF, RGB(빨강·초록·파랑) 조명 밝기 조절 |
| **Setting** | 펌웨어 버전 확인, 보드 재시작(RESTART) |

- 앱 하단 알림 바에서 블루투스 **연결/해제** 상태를 확인하고 바로 연결하거나 끊을 수 있음
- 연결이 끊기면 안내 화면을 띄움

## 동작 방식

```
[스마트팜 키트]  센서 값  ──(블루투스 HC-06 / Firmata)──▶  [앱] 화면 표시
[스마트팜 키트]  ◀──(Firmata SysEx 명령)──  [앱] LED·RGB 제어
```

앱과 보드는 **Firmata 프로토콜**로 통신합니다. 앱에서 보내는 사용자 정의 명령(SysEx)은 아래와 같습니다.

| 명령 | 코드 | 설명 |
|---|---|---|
| AUTO START | `0x11` | 조도에 따라 생장 LED 자동 제어 시작 |
| AUTO STOP | `0x12` | 자동 제어 중지 (수동 모드) |
| LED ON | `0x21` | 수동 모드에서 생장 LED 켜기 |
| LED OFF | `0x22` | 수동 모드에서 생장 LED 끄기 |

## 개발 환경

- 언어: Java
- Android: compileSdk 33 / minSdk 29 (Android 10 이상)
- 구조: Navigation Drawer + Fragment(Home, Control, Setting), ViewModel·LiveData
- 라이브러리: [me.aflak:bluetooth](https://github.com/OmarAflak/Bluetooth-Library) 1.3.9 (블루투스 연결), Firmata 통신 클래스 직접 포함(`util/`)

## 실행 방법

1. Android Studio로 프로젝트를 엽니다.
2. 스마트팜 보드의 블루투스 모듈(HC-06)을 휴대폰과 미리 페어링합니다.
3. 앱을 실행하고 하단 바에서 **연결**을 누릅니다.
   - 앱은 블루투스 이름 `HC-06-TW`인 기기에 연결합니다. 이름이 다르면 `MainActivity.java`에서 바꿔 주세요.
