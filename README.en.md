<img src="docs/readme/banner_en.png" width="100%" alt="SchoolbusRFID — school bus drop-off check app. Live boarding count, left-behind check, a 3-role app rebuilt in 4 weeks">

<div align="center">

![Java](https://img.shields.io/badge/Java-007396?logo=openjdk&logoColor=white) ![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white) ![ESP8266](https://img.shields.io/badge/ESP8266_·_RFID-00979D?logo=arduino&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB-DD2C00?logo=firebase&logoColor=white) ![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?logo=googlemaps&logoColor=white)

[한국어](README.md) | **English**

</div>

> [!IMPORTANT]
> An undergraduate course team assignment. The task was to analyze a senior team's work and rebuild it within 4 weeks; this repository keeps the code as it was at the September 2024 presentation.

## At a glance

<table>
<tr><th width="130" align="left">Intent</th><td>Check school bus boarding with RFID tags so that no child is left on the bus</td></tr>
<tr><th align="left">Period · Team</th><td>Aug 26 – Sep 24, 2024 (4 weeks) · team of 4 · Konyang University, Dept. of Medical IT Engineering, Design and Project Basics II</td></tr>
<tr><th align="left">Stack</th><td>Java (Android) · ESP8266 · RFID reader (MFRC522) · Firebase Realtime Database · Google Maps</td></tr>
<tr><th align="left">My role</th><td><b>ENG — Android app logic (log-in · sign-up · main for the 3 roles) · live boarding count · left-behind check when the trip ends</b></td></tr>
<tr><th align="left">Key results</th><td>Completed, in 4 weeks, an app where <b>the on · off counts on the teacher screen change as soon as a card is tapped</b>, recorded in a demo video<br>When the trip ends, <b>a dialog appears if riders remain</b></td></tr>
</table>

<p align="center">
<a href="#1-why-we-built-it">Why we built it</a> ·
<a href="#2-what-it-does">What it does</a> ·
<a href="#3-how-we-built-it">How we built it</a> ·
<a href="#4-results-and-limits">Results and limits</a> ·
<a href="#5-review">Review</a> ·
<a href="#code-and-running-it">Code and running it</a>
</p>

## 1. Why we built it

Even on school buses with an escort on board, children keep getting locked inside (Daejeon Ilbo, Aug 11, 2022). For children, who are sensitive to body temperature, even a short time is dangerous.

| Problem | Today | This project |
|---|---|---|
| **Left&nbsp;behind** | If a person misses the check of the bus before leaving, the trip simply ends | A dialog appears at trip end if riders remain |
| **Rider&nbsp;count** | Nothing counts exactly who got on and off | Each card tap records on · off and counts riders |
| **Parents** | Hard to know whether the child got on and where the bus is | The parent screen shows the child's boarding status and the bus location |

## 2. What it does

After choosing a role on the first screen, the driver, teacher and parent each see what they need.

<img src="docs/readme/flow_en.png" width="100%" alt="Five app screens. 1 Pick a role (parent, teacher, driver). 2 Driver: 6 riders and a start-trip button. 3 Teacher: on 1, off 5 and an end-trip button. 4 Parent: my child shown as not on board. 5 Parent: the bus location on a map">

| User | What they can do |
|---|---|
| **Driver** | Check the number of riders → start the trip (the phone's location goes on the map) |
| **Teacher** | See on · off counts in real time and end the trip when no one remains |
| **Parent** | See whether the child is on board, using the card registered at sign-up, and see the bus on a map |

## 3. How we built it

An ESP8266 board with an RFID reader writes card status straight to Firebase, and the app screens for the 3 roles receive and show that value. My part is shown below.

```mermaid
flowchart LR
    C[RFID card] --> B[ESP8266 + RFID reader<br/>flips on ↔ off and records]
    B --> DB[(Firebase<br/>Realtime DB)]
    G[Driver phone location] --> DB
    L[Log-in · sign-up for 3 roles<br/>main screens] --> DB
    DB --> T[Teacher screen<br/>boarding count<br/>left-behind check]
    DB --> P[Parent screen<br/>my child on board?]
    DB --> M[Parent map<br/>bus location]
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef shared fill:#FFFFFF,stroke:#C8322B,stroke-width:2px,stroke-dasharray:5 3,color:#2B3038
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class L,T,P mine
    class G,M,DB shared
    class C,B plain
```

<p align="center"><sub>Thick red border = my part · dashed red = shared with teammates · gray = teammates' parts</sub></p>

**What I did**

- **Log-in · sign-up · main for the 3 roles** — Split the flow into the driver, teacher and parent log-in · sign-up screens by the role chosen on the first screen, and wrote the logic behind them. Sign-up details are saved to Firebase for all 3 roles; only the parent log-in checks the ID and password.
- **Live boarding count** — Made the teacher screen watch the card values in Firebase and recount on · off from zero whenever they change.
- **Left-behind check** — When the end-trip button is pressed and "on" is not 0, a dialog says riders remain and asks to check again.
- **Parent screen** — Shows, in real time, whether the card registered at sign-up is on or off the bus.

The screen layouts, the 2 map screens and the initial Firebase setup were built together with teammates.

<img src="docs/readme/count_en.png" width="100%" alt="Left: two teacher screens. The screen showing on 5, off 1 changes to on 4, off 2 after one card tap (demo video). Right: three steps. 1 A child taps the card and the board flips that card between on and off and writes it to Firebase (teammate firmware). 2 The teacher screen recounts on and off from zero whenever the Firebase value changes (my part). 3 At trip end, if on is not 0, a dialog says riders remain (my part)">

<p align="center"><sub>Boarding count — one card tap and the numbers on the teacher screen change at once.</sub></p>

<table>
<tr><th width="90" align="left">Situation</th><td>We had to analyze a boarding management system built by a senior team and rebuild it, hardware and app, within 4 weeks.</td></tr>
<tr><th align="left">Action</th><td>I first read the screen flow split into 3 roles and the structure of the values stored in Firebase, then took on and built the log-in · sign-up logic and the teacher · parent screens.</td></tr>
<tr><th align="left">Result</th><td>We recorded in a demo video that <b>the on · off counts on the teacher screen change as soon as a card is tapped</b>.</td></tr>
</table>

## 4. Results and limits

| Item | Result |
|---|---|
| App | **Completed as an Android app**, from log-in · sign-up · main to the map screens for the 3 roles |
| Live count | Tapping a card **changes the on · off counts on the teacher screen at once** |
| Left behind | At trip end, **a dialog appears if riders remain** |
| Hardware | An ESP8266 board and RFID reader read the card and record it in Firebase |
| Records | 2 demo videos (1 min 28 s · 48 s) · 26 presentation slides · 4 code snapshots from the 4 weeks |

> [!WARNING]
> **Limits** — Each card's on · off state is kept only in the board's memory, so it is lost when the board is powered off. The left-behind dialog also appears only when the teacher presses end trip. The bus location is the driver's phone location, not a device mounted on the bus.

## 5. Review

By analyzing and rebuilding existing work and connecting it to hardware, I learned **how to read and understand a system someone else built**.

**If I did it again**, I would keep card status in Firebase instead of the board, and send an alert automatically if a trip ends with riders still on board.

## Code and running it

| Location | Contents |
|---|---|
| [`src/android/`](src/android/) | Android app (Java) — the teacher screen is `OperationStartActivity.java`, the parent screen `ParentsActivity.java` |
| [`src/firmware/`](src/firmware/) | ESP8266 firmware (Arduino) — the final version is `RFIDv.0.3.0.ino` |
| [`docs/_archive/iterations/`](docs/_archive/iterations/) | 4 Android code snapshots from the 4 weeks |

This is the code as of the September 2024 presentation, with the Firebase · Google Maps keys and Wi-Fi details replaced by placeholders. Running it needs your own Firebase project and Maps key plus the board · RFID reader; the wiring is in the [firmware guide](src/firmware/README.md). I have not checked whether it builds in a current environment.

## More

| Document | Contents |
|---|---|
| [Full&nbsp;project&nbsp;notes](docs/project-notes.en.md) | The entire previous README (problem analysis · technology Q&A · system structure · schedule · references) |
| [Demo&nbsp;video](assets/videos/software_demo.mp4) · [App&nbsp;recording](assets/videos/software_execution.mov) | 1 min 28 s · 48 s |
| [Slides](docs/presentation_final_redacted.pptx) | 26 slides (in Korean) |

## Team

| Role | Work |
|---|---|
| **ENG Taekyoung Kim** | **Log-in · sign-up · main for the 3 roles, live boarding count, left-behind check, parent screen** |
| 3 teammates (PM · build · ENG) | Project management, ESP8266 board · RFID firmware |
| Together | Screen layouts, 2 map screens (driver location · bus location), initial Firebase setup |
