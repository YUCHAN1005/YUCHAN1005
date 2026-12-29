# 안녕하세요 👋

직접 만들고 움직여 본 사람만이 로봇을 제대로 이해할 수 있다고 생각합니다. 센서·모터·회로를 직접 설계해 제어하고, ROS 2로 협동로봇을 실제로 움직여 본 경험을 바탕으로, 하드웨어와 소프트웨어를 함께 이해하는 로봇 엔지니어를 지향합니다.

---

## 🚧 Projects

### 🚗 [문콕 방지 도어 제어 시스템](https://github.com/YUCHAN1005/door-ding-prevention) — 2024 DSC 지역리빙랩 지원사업
> `6인 팀` · 개폐 장치 제작·실험 총괄

ToF 센서로 옆 차량과의 거리를 인식해 일정 거리 이하에서는 문이 더 열리지 않게 멈추는 장치. 웜기어 힌지 스토퍼를 3D 모델링하고 실험용 차량·문짝을 3D 프린팅과 레이저 커팅으로 만들었습니다. 거리(ToF)와 힘(N) 로그를 시간 동기화하는 분석 코드를 작성해 예상 정지 지점과 실제 정지 지점을 비교했습니다.

### 🚙 [전방위 주행 탐사 차량](https://github.com/YUCHAN1005/mecanum-explorer-car) — 2024 Smart IT 창작물 경진대회 금상
> `2인 팀` · 섀시 제작·이동 제어

메카넘휠 4개의 회전 방향 조합으로 8방향 이동과 제자리 회전을 하고, ESP32-CAM이 Wi-Fi AP로 실시간 영상과 웹 제어 화면을 제공하는 원격 탐사 차량. MDF 섀시를 레이저 커팅으로 만들고 팬틸트 카메라를 따로 제어했습니다.

### 📱 [LLM 요금제 추천 챗봇](https://github.com/YUCHAN1005/kt-plan-recommend-chatbot) — KT K intelligence 해커톤 2025
> `Python · Flask · Gemini API`

"3만원 이하로 유튜브 많이 봐요" 같은 문장을 Gemini가 조건 JSON으로 바꾸고, SQLite 요금제 DB에서 맞는 요금제를 찾는 챗봇. 시스템 프롬프트로 출력을 단일 JSON 객체로 강제하고(`무제한 → -1` 같은 변환 규칙), 세션별 대화 기록으로 이어지는 질문에서도 조건이 누적되게 했습니다. DACON에서 열린 KT 「K intelligence 해커톤 2025」 Track 2(프롬프트 엔지니어링)에 참가해 만들었습니다.

### 🛏️ [실내 낙상·수면 모니터링](https://github.com/YUCHAN1005/fall-sleep-monitor) — AINDE 연구실 · 2025 Smart IT 창작물 경진대회 금상
> `학부연구생` · 임베디드 펌웨어

평소에는 카메라 없이 60 GHz mmWave 레이더로 낙상·수면 상태를 감지하고, 낙상이 감지될 때만 ESP32-CAM이 촬영해 Telegram으로 보내는 프라이버시 친화형 시스템. 욕실·침실 센서 유닛이 ESP-NOW로 카메라 유닛에 이벤트를 보내고, Wi-Fi·Telegram 설정은 WiFiManager 웹 페이지에서 입력해 LittleFS에 저장하도록 했습니다. 같은 저장소에 청각장애인을 위한 수어 교육 웹페이지(팀 프로젝트 중 기본 레이아웃·수어 사전) 코드가 있습니다.

### 🤟 [청각장애인을 위한 수어 교육 웹페이지](https://github.com/YUCHAN1005/sign-language-web) — AINDE 연구실 · 2025 Smart IT 창작물 경진대회 금상
> `4인 팀` · 공통 레이아웃·수어 사전 페이지 담당

수어를 배우고 싶어도 내 동작이 맞는지 확인할 도구가 없다는 문제에서 출발한 수어 학습 웹. 웹캠으로 손 모양을 확인하는 수어 배움터(자음·모음·단어 연습), 수어 사전, 텍스트↔수어 번역기, 수어 게임, 학습 나무로 구성했고, 그중 공통 레이아웃(header/footer)과 지문자·지숫자 수어 사전 페이지를 만들었습니다.

### ☕ [냉·온열 스마트 컵홀더](https://github.com/YUCHAN1005/peltier-smart-cupholder)
> `ATmega328P · KiCad`

L293D로 펠티어 소자 극성을 바꿔 버튼 하나로 냉각·가열을 전환하고, 나선형 슬롯 캠으로 3개의 암을 동시에 조이는 가변 그립을 넣은 차량용 컵홀더. INA219로 모터 전류를 재 컵에 닿으면 자동으로 멈추게 했고, 회로는 KiCad로 설계했습니다.

### 🔬 [Pico W PCB 검사 셀](https://github.com/YUCHAN1005/pcb-inspection-cell) — ROKEY 협동로봇 프로젝트
> `5인 팀` · 시스템 모니터·Isaac Sim 셀 담당

Isaac Sim 5.1 디지털 트윈으로 만든 Pico W 기판 검사·조립 자동화 셀. 2×3 패널을 검사 카메라로 촬영해 사진과 깊이 정보로 보드 6장을 정상·수리·폐기로 판정합니다. 스카라 로봇 2대가 잘라낸 보드를 분류하고, 컨베이어 위 정상 보드를 따라가며 집어 트레이에 옮깁니다. M0609가 정상 보드 3장을 Tripler에 조립하면 AMR 2대가 수리품과 완제품을 반출하고, 패널부터 조립 슬롯까지의 검사·처분 이력을 DB에 남깁니다.

### 🧱 [ROS 2 · M0609 순응제어와 알고리즘 기반 보도블록 포설·검사](https://github.com/YUCHAN1005/c1-paving-inspection) — ROKEY 협동로봇 프로젝트
> `4인 팀` · 단차 검사 ROS 2 패키지 담당

Doosan M0609와 RG2 그리퍼가 축소 모형 보도에 블록을 깐 뒤, 그리퍼 끝으로 블록 윗면을 눌러 단차를 재는 시스템. 힘 감지로 접촉 높이를 재는 `probe_z`와 교시 2점으로 작업 영역을 로봇 좌표로 바꾸는 모듈을 만들고, 4×3 칸마다 두 점을 지그재그 순서로 재 PASS·STEP_FAIL·MISSING·PROBE_TIMEOUT으로 판정하는 검사기를 구현했습니다. 결과는 작업자 HMI와 JSON 토픽으로 연동했고, 가짜 로봇 노드로 실기 없이 흐름을 시험해 실기 시간을 줄였습니다. 팀 1차 실물 시연에서 블록 24장 모두 합격(최대 높이 편차 1.17 mm).

### 🧩 그 외

| 저장소 | 내용 | 기술 |
|---|---|---|
| [voice-pick-and-place](https://github.com/YUCHAN1005/voice-pick-and-place) | 호출어 → 음성 인식 → 키워드 추출 → 물체 검출 → M0609 Pick & Place | ROS 2, YOLO, Whisper, GPT-4o, LangChain, RealSense |
| [turtlebot3-lane-follower](https://github.com/YUCHAN1005/turtlebot3-lane-follower) | HSV 차선 검출 + PD 조향, 커브가 급할수록 감속 | ROS 2 Jazzy, Gazebo, OpenCV |
| [ros2-patrol-robot](https://github.com/YUCHAN1005/ros2-patrol-robot) | 구역 순찰 액션 서버, 실행 중에도 센서 구독 처리 | ROS 2 Action, MultiThreadedExecutor |
| [rosbag-web-topic-manager](https://github.com/YUCHAN1005/rosbag-web-topic-manager) | rosbag 토픽 조회·검색 웹, 실행 중 토픽 관리 | rosbag2_py, rclpy |
| [image-chat-service](https://github.com/YUCHAN1005/image-chat-service) | 이미지 설명·채팅 웹 서비스 | FastAPI, OpenRouter 비전 모델 |
| [elephant-robot-urdf](https://github.com/YUCHAN1005/elephant-robot-urdf) | 실측 치수 4족 보행 로봇 URDF (가동 관절 23개) | URDF, RViz |

---

## 🔍 확인한 것들

프로젝트마다 "정말 그렇게 동작하는지"를 실측으로 확인하는 걸 좋아합니다.

| 프로젝트 | 확인한 것 | 방법 |
|---|---|---|
| 문콕 방지 | 맑음·어두움·비·안개 4개 환경에서 문 정지 위치의 평균 오차 0.5 cm 이하 | ToF 거리 로그와 힘 센서 로그를 시간 기준으로 맞춰 비교 (조건별 4개 케이스 × 10회) |
| 스마트 컵홀더 | 컵에 닿으면 모터 전류가 오르는 점을 이용해, 120 mA를 3회 연속 넘으면 멈추게 함 → 컵 크기와 상관없이 잡음 | INA219로 모터 전류 실시간 측정 |

---

## 🗓️ Timeline

| 시점 | 경험 | 구분 |
|---|---|---|
| 2021.06 | 국제문화기술진흥원 창업발명공모전 단체상 | 🏆 수상 |
| 2024.06 ~ 2025.12 | 백석대학교 AI 임베디드 연구실 AINDE 학부연구생 | 🔬 연구 |
| 2024.08 ~ 2024.12 | 문콕 방지 도어 제어 시스템 (DSC 지역리빙랩 지원사업) | 🚀 프로젝트 |
| 2024.11 ~ 2024.12 | 전방위 주행 탐사 차량 | 🚀 프로젝트 |
| 2024.12 | 백석대학교 Smart IT 창작물 경진대회 금상 | 🏆 수상 |
| 2025.07 | 한국융합학회 캡스톤디자인 경진대회 우수상 | 🏆 수상 |
| 2025.08 ~ 2025.09 | LLM 요금제 추천 챗봇 (KT K intelligence 해커톤 2025 Track 2) | 🚀 프로젝트 |
| 2025.10 ~ 2025.11 | 실내 낙상·수면 모니터링, 청각장애인을 위한 수어 교육 웹페이지 (AINDE) | 🚀 프로젝트 |
| 2025.12 | 백석대학교 Smart IT 창작물 경진대회 금상 (실내 낙상·수면 모니터링, 수어 교육 웹페이지) | 🏆 수상 |
| 2026.11 ~ 2026.12 | ROKEY 협동로봇 프로젝트 — Pico W PCB 검사 셀 | 🚀 프로젝트 |
| 2026.12 | ROKEY 협동로봇 프로젝트 — ROS 2 · M0609 순응제어와 알고리즘 기반 보도블록 포설·검사 | 🚀 프로젝트 |

---

## 🛠️ 기술 스택

**Robotics** · ROS 2 (Jazzy) · Doosan 협동로봇 (DSR API) · Isaac Sim · Nav2 · Gazebo · RViz · URDF<br>
**Embedded / IoT** · Arduino · ESP32 · ESP32-CAM · ATmega328P · ESP-NOW · mmWave 레이더 · ToF · INA219<br>
**Vision / AI** · OpenCV · YOLO · Whisper · Gemini API · GPT-4o · LangChain · Claude<br>
**Language** · C · C++ · Python · Java<br>
**Hardware** · KiCad · Shapr3D · 3D 모델링·프린팅 · 레이저 커팅 (xTool)<br>
**Tools** · Git · Linux<br>
**그 외** · Flask · FastAPI · rosbridge · three.js · SQLite · MySQL · HTML/CSS/JavaScript
