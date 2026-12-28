<img src="docs/readme/banner.png" width="100%" alt="SchoolbusRFID — 어린이 통학버스 하차 확인 앱. 승하차 실시간 집계, 남은 아이 확인 창, 세 역할 앱을 4주에 다시 만듦">

<div align="center">

![Java](https://img.shields.io/badge/Java-007396?logo=openjdk&logoColor=white) ![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white) ![ESP8266](https://img.shields.io/badge/ESP8266_·_RFID-00979D?logo=arduino&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB-DD2C00?logo=firebase&logoColor=white) ![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?logo=googlemaps&logoColor=white)

**한국어** | [English](README.en.md)

</div>

> [!IMPORTANT]
> 학부 수업 팀 과제입니다. 선배 팀의 결과물을 분석해 4주 안에 다시 만드는 과제였고, 2024년 9월 발표 시점의 코드를 그대로 보관한 저장소입니다.

## 한눈에 보기

<table>
<tr><th width="110" align="left">기획 의도</th><td>RFID 태그로 통학버스 승하차를 확인해 차 안에 남는 아이가 없게 하자</td></tr>
<tr><th align="left">기간 · 인원</th><td>2024.08.26 ~ 09.24 (4주) · 4인 팀 · 건양대학교 의료IT공학과 설계및프로젝트기본Ⅱ</td></tr>
<tr><th align="left">기술</th><td>Java(Android) · ESP8266 · RFID 리더(MFRC522) · Firebase Realtime Database · Google Maps</td></tr>
<tr><th align="left">내 역할</th><td><b>ENG — Android 앱 동작 로직 (세 역할 로그인 · 가입 · 메인) · 승하차 인원 실시간 집계 · 운행 종료 때 남은 아이 확인 창</b></td></tr>
<tr><th align="left">주요 결과</th><td>카드를 찍으면 <b>선생님 화면의 탑승 · 하차 수가 바로 바뀌는 앱</b>을 4주에 완성하고 시연 영상으로 남김<br>운행을 끝낼 때 <b>탑승자가 남아 있으면 확인 창</b>이 뜸</td></tr>
</table>

<p align="center">
<a href="#1-왜-만들었나">왜 만들었나</a> ·
<a href="#2-무엇을-하나">무엇을 하나</a> ·
<a href="#3-어떻게-만들었나">어떻게 만들었나</a> ·
<a href="#4-결과와-한계">결과와 한계</a> ·
<a href="#5-리뷰">리뷰</a> ·
<a href="#코드와-실행">코드와 실행</a>
</p>

## 1. 왜 만들었나

동승보호자가 있는 통학버스에서도 아이가 차 안에 갇히는 사고가 되풀이됩니다(대전일보, 2022.08.11). 체온에 예민한 어린이에게는 짧은 시간도 위험합니다.

| 문제 | 지금은 | 이 프로젝트는 |
|---|---|---|
| **남은&nbsp;아이** | 내리기 전 차 안 확인을 사람이 놓치면 그대로 운행이 끝남 | 운행 종료 때 탑승자가 남아 있으면 확인 창을 띄움 |
| **승하차&nbsp;인원** | 누가 타고 내렸는지 정확히 세는 장치가 없음 | 카드를 찍을 때마다 탑승 · 하차를 기록하고 인원을 셈 |
| **학부모** | 아이가 탔는지, 버스가 어디쯤인지 알기 어려움 | 학부모 화면에서 아이의 탑승 여부와 버스 위치를 확인 |

## 2. 무엇을 하나

첫 화면에서 역할을 고르면, 운전자 · 선생님 · 학부모가 각자에게 필요한 정보를 봅니다.

<img src="docs/readme/flow.png" width="100%" alt="앱 화면 다섯 장. 1 역할 고르기(학부모, 교사, 운전자). 2 운전자: 탑승 인원 6명과 운행 시작 버튼. 3 선생님: 탑승 1, 하차 5와 운행 종료 버튼. 4 학부모: 내 아이 미탑승 표시. 5 학부모: 지도 위 버스 위치">

| 쓰는 사람 | 할 수 있는 일 |
|---|---|
| **운전자** | 탑승 인원 확인 → 운행 시작 (휴대폰 위치를 지도에 올림) |
| **선생님** | 탑승 · 하차 수를 실시간으로 보고, 아무도 남지 않았을 때 운행 종료 |
| **학부모** | 가입할 때 등록한 아이 카드로 탑승 여부 확인, 지도에서 버스 위치 확인 |

## 3. 어떻게 만들었나

RFID 리더를 단 ESP8266 보드가 카드 상태를 Firebase에 바로 쓰고, 세 역할의 앱 화면이 그 값을 받아 보여 줍니다. 그중 내가 맡은 부분은 아래와 같습니다.

```mermaid
flowchart LR
    C[RFID 카드] --> B[ESP8266 + RFID 리더<br/>탑승 ↔ 하차 바꿔 기록]
    B --> DB[(Firebase<br/>실시간 DB)]
    G[운전자 휴대폰 위치] --> DB
    L[세 역할 로그인 · 가입<br/>메인 화면] --> DB
    DB --> T[선생님 화면<br/>승하차 집계<br/>남은 아이 확인 창]
    DB --> P[학부모 화면<br/>내 아이 탑승 여부]
    DB --> M[학부모 지도<br/>버스 위치]
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef shared fill:#FFFFFF,stroke:#C8322B,stroke-width:2px,stroke-dasharray:5 3,color:#2B3038
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class L,T,P mine
    class G,M,DB shared
    class C,B plain
```

<p align="center"><sub>빨간 굵은 테두리 = 내가 맡은 부분 · 빨간 점선 = 팀원과 함께 한 부분 · 회색 = 팀원이 맡은 부분</sub></p>

**내가 한 일**

- **세 역할 로그인 · 가입 · 메인** — 첫 화면에서 고른 역할에 따라 운전자 · 선생님 · 학부모의 로그인 · 가입 화면으로 나누고, 그 동작을 짰습니다. 가입 정보는 세 역할 모두 Firebase에 저장하고, 로그인할 때 아이디와 비밀번호를 확인하는 것은 학부모만 됩니다.
- **승하차 실시간 집계** — 선생님 화면이 Firebase의 카드 값을 지켜보다가, 바뀔 때마다 탑승 · 하차 수를 처음부터 다시 세도록 만들었습니다.
- **남은 아이 확인 창** — 운행 종료를 누를 때 탑승이 0이 아니면 "탑승자가 남아있습니다. 다시 한 번 확인해주세요" 창을 띄웁니다.
- **학부모 화면** — 가입 때 등록한 아이 카드 번호로 그 카드의 탑승 · 미탑승을 실시간으로 보여 줍니다.

화면 배치, 지도 화면 2개, Firebase 초기 설정은 팀원과 함께 만들었습니다.

<img src="docs/readme/count.png" width="100%" alt="왼쪽은 선생님 화면 두 장. 탑승 5, 하차 1이던 화면이 카드 태그 한 번 뒤 탑승 4, 하차 2로 바뀐다(시연 영상). 오른쪽은 세 단계. 1 아이가 카드를 찍으면 보드가 그 카드의 탑승과 하차를 바꿔 Firebase에 기록(팀원 펌웨어). 2 선생님 화면이 Firebase 값이 바뀔 때마다 탑승과 하차 수를 처음부터 다시 셈(내가 맡음). 3 운행 종료 때 탑승이 0이 아니면 탑승자가 남아있다는 확인 창(내가 맡음)">

<p align="center"><sub>승하차 집계 — 카드를 한 번 찍자 선생님 화면의 숫자가 바로 바뀝니다.</sub></p>

<table>
<tr><th width="70" align="left">상황</th><td>선배 팀이 만든 승하차 관리 시스템을 분석해, 4주 안에 하드웨어와 앱까지 다시 만들어야 했습니다.</td></tr>
<tr><th align="left">한 일</th><td>세 역할로 나뉜 화면 흐름과 Firebase에 쌓이는 값의 구조를 먼저 읽고, 그중 로그인 · 가입과 선생님 · 학부모 화면의 동작을 맡아 만들었습니다.</td></tr>
<tr><th align="left">결과</th><td>카드를 찍으면 <b>선생님 화면의 탑승 · 하차 수가 바로 바뀌는 것</b>을 시연 영상으로 남겼습니다.</td></tr>
</table>

## 4. 결과와 한계

| 항목 | 결과 |
|---|---|
| 앱 | 세 역할의 로그인 · 가입 · 메인 · 지도 화면까지 **Android 앱으로 완성** |
| 실시간 집계 | 카드를 찍으면 선생님 화면의 **탑승 · 하차 수가 바로 바뀜** |
| 남은 아이 | 운행 종료 때 **탑승자가 남아 있으면 확인 창** |
| 하드웨어 | ESP8266 보드와 RFID 리더로 카드를 읽어 Firebase에 기록 |
| 기록 | 시연 영상 2개 (1분 28초 · 48초) · 발표 자료 26장 · 4주 동안의 코드 스냅샷 4개 |

> [!WARNING]
> **한계** — 보드가 카드의 탑승 · 하차를 자기 메모리로만 기억하고 Firebase의 값을 다시 읽어 오지 않아서, 전원이 꺼졌다 켜지면 내리면서 찍은 카드도 탑승으로 적힙니다. 남은 아이 확인 창도 선생님이 운행 종료를 눌러야만 뜹니다. 버스 위치는 버스에 단 장치가 아니라 운전자 휴대폰의 위치입니다.

## 5. 리뷰

기존 결과물을 분석해 다시 만들고 하드웨어와 연결해 보며, **남이 만든 시스템을 읽고 이해하는 법**을 익혔습니다.

**다시 한다면** 보드는 카드가 찍혔다는 것만 알리고 탑승 · 하차는 Firebase에 적힌 값을 보고 바꾸게 하고, 탑승자가 남은 채로 운행이 끝나면 누르지 않아도 알림이 가도록 만들겠습니다.

## 코드와 실행

| 위치 | 내용 |
|---|---|
| [`src/android/`](src/android/) | Android 앱 (Java) — 선생님 화면은 `OperationStartActivity.java`, 학부모 화면은 `ParentsActivity.java` |
| [`src/firmware/`](src/firmware/) | ESP8266 펌웨어 (Arduino) — 최종본은 `RFIDv.0.3.0.ino` |
| [`docs/_archive/iterations/`](docs/_archive/iterations/) | 4주 동안의 Android 코드 스냅샷 4개 |

2024년 9월 발표 시점의 코드이고, Firebase · Google Maps 키와 Wi-Fi 정보는 자리표시자로 바꿔 두었습니다. 실행하려면 본인 Firebase 프로젝트와 Maps 키, 보드 · RFID 리더가 필요하며, 보드 연결은 [펌웨어 안내](src/firmware/README.md)에 있습니다. 지금 환경에서 빌드되는지는 확인하지 못했습니다.

## 더 보기

| 문서 | 내용 |
|---|---|
| [프로젝트&nbsp;기록&nbsp;전체](docs/프로젝트_기록.md) | 이전 README 전체 (문제 분석 · 기술 선택 Q&A · 시스템 구조 · 일정 · 참고 자료) |
| [시연&nbsp;영상](assets/videos/software_demo.mp4) · [실행&nbsp;화면](assets/videos/software_execution.mov) | 1분 28초 · 48초 |
| [발표&nbsp;자료](docs/presentation_final_redacted.pptx) | 26장 |

## 팀

| 역할 | 맡은 일 |
|---|---|
| **ENG 김태경** | **세 역할 로그인 · 가입 · 메인, 승하차 실시간 집계, 남은 아이 확인 창, 학부모 화면** |
| 팀원 3명 (PM · 제작 · ENG) | 프로젝트 관리, ESP8266 보드 · RFID 펌웨어 |
| 함께 | 화면 배치, 지도 화면 2개 (운전자 위치 · 버스 위치), Firebase 초기 설정 |
