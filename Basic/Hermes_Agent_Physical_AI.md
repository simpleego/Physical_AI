# Hermes Agent와 피지컬 AI

> 피지컬 AI의 상위 작업 계획, 도구 실행, 경험 관리 및 로봇 시스템 연동을 중심으로 Hermes Agent의 역할을 학습하는 강의교안

- **교육 대상:** Python, LLM, Function Calling, AI Agent의 기초를 학습한 개발자
- **권장 학습 시간:** 16시간(8시간 × 2일)
- **권장 개발 환경:** Windows WSL2 또는 Ubuntu, Python
- **작성 기준:** 2026년 12월 22일

## 목차

1. [Hermes Agent의 기본 개념](#1-hermes-agent의-기본-개념)
2. [피지컬 AI에서 Hermes Agent의 역할](#2-피지컬-ai에서-hermes-agent의-역할)
3. [Hermes Agent의 학습과 로봇 행동 학습의 차이](#3-hermes-agent의-학습과-로봇-행동-학습의-차이)
4. [ROS 2 연동과 적용 사례](#4-ros-2-연동과-적용-사례)
5. [기존 AI Agent 기술과 비교](#5-기존-ai-agent-기술과-비교)
6. [피지컬 AI 교육과정 재구성](#6-피지컬-ai-교육과정-재구성)
7. [Hermes Agent 16시간 교육과정](#7-hermes-agent-16시간-교육과정)
8. [종합 의견](#8-종합-의견)
9. [참고 자료](#9-참고-자료)

---

## 1. Hermes Agent의 기본 개념

### 1.1 Hermes Agent란?

Hermes Agent는 Nous Research에서 개발한 오픈소스 AI Agent이다. LLM의 추론 능력에 도구 실행, 지속적인 메모리, 스킬 관리 및 작업 경험의 재활용 기능을 결합한다.

일반적인 LLM이 사용자의 질문을 이해하고 응답을 생성하는 데 집중한다면, Hermes Agent는 필요한 도구를 선택하고 작업을 수행하며 실행 결과와 작업 경험을 이후에 활용할 수 있다.

여러 LLM 제공자 및 외부 시스템과 연동할 수 있으며, MCP(Model Context Protocol), 코드 실행, 도구 호출 등을 활용할 수 있다.

**피지컬 AI에서 Hermes Agent는 로봇의 움직임을 직접 학습하는 VLA 모델이 아니라 상위 작업 관리 및 실행을 담당하는 AI Agent로 활용하는 것이 적절하다.**

### 1.2 핵심 기능

| 핵심 기능 | 기능 설명 | 피지컬 AI 활용 예시 |
| --- | --- | --- |
| Reasoning | 상황 이해 및 추론 | 센서 관측 결과에 따른 작업 판단 |
| Planning | 목표를 여러 작업으로 분해 | 물체 집기와 이동 과정 계획 |
| Tool Calling | 정의된 외부 도구 호출 | 로봇 제어 API 호출 |
| Memory | 필요한 정보를 지속적으로 기억 | 이전 작업 결과 및 실패 원인 기억 |
| Skills | 반복적으로 활용할 지식과 작업 절차 관리 | 물체 분류 및 이동 절차 재사용 |
| Self-improvement | 경험에 기반한 스킬과 절차 개선 | 실패한 작업 방식 분석 및 개선 |
| MCP | 외부 도구 및 시스템 연결 | 센서 조회, 로봇 API 연동 |
| Code Execution | 코드 기반 작업 수행 | Python으로 관측값 분석 및 시뮬레이션 실행 |

### 1.3 일반 LLM과 Hermes Agent 비교

| 구분 | 일반 LLM | Hermes Agent |
| --- | --- | --- |
| 핵심 목적 | 언어 이해 및 응답 생성 | 목표 기반의 작업 수행 |
| 외부 실행 | API 및 도구 연동 필요 | 도구 사용을 에이전트 작업에 통합 |
| 기억 | 전달된 대화 및 문맥 중심 | 지속적인 메모리 및 과거 작업 참고 |
| 스킬 관리 | 별도 구현 가능 | 작업 지식과 절차의 저장 및 개선 지원 |
| 피지컬 AI 역할 | 명령 해석, 상황 판단 | 작업 계획, 실행 요청, 결과 관리 |

---

## 2. 피지컬 AI에서 Hermes Agent의 역할

### 2.1 피지컬 AI의 전체 구조

다음 구조는 Hermes Agent, 영상 인식, 로봇 행동 모델 및 로봇 제어기를 결합하는 교육용 개념 아키텍처이다. 모든 시스템이 반드시 이 구성 요소를 전부 필요로 하는 것은 아니다.

```mermaid
flowchart TD
    U["사용자 명령"]

    subgraph H["Hermes Agent - 상위 작업 관리"]
        P["상황 판단 및 작업 계획"]
        M["Memory - 작업 경험"]
        S["Skills - 작업 절차"]
        T["Tool Calling - 도구 실행"]
        P --> T
        M -.-> P
        S -.-> P
        T -.-> M
    end

    B["MCP / API / Function Calling"]
    V["OpenCV / VLM - 환경 인식"]
    A["SmolVLA / OpenVLA / GR00T - 행동 생성"]
    R["ROS 2 / 로봇 제어기 - 안전 검증 및 실행"]

    subgraph E["실행 환경"]
        SIM["MuJoCo / Isaac Lab - 시뮬레이션"]
        ROBOT["실제 로봇 - 모터 및 센서"]
    end

    U --> P
    T --> B
    B --> V
    B --> A
    V -.-> P
    A --> R
    B --> R
    R --> SIM
    R --> ROBOT
    SIM -.-> V
    ROBOT -.-> V
```

| 계층 | 주요 기술 | 담당 역할 |
| --- | --- | --- |
| 상위 지능 | GPT, Hermes Agent | 목표 해석, 추론, 계획, 도구 선택 |
| 외부 도구 연결 | MCP, API, Function Calling | 센서 및 제어 시스템과의 연결 |
| 환경 인식 | OpenCV, VLM | 영상 및 센서 정보 해석 |
| 행동 생성 | SmolVLA, OpenVLA, GR00T | 관측 정보를 바탕으로 행동값 예측 |
| 실행 및 안전 | ROS 2, 독립 제어기 | 명령 실행, 상태 확인, 안전 제약 적용 |
| 물리적 환경 | 실제 로봇, MuJoCo, Isaac Lab | 행동 수행 및 새로운 관측 제공 |

### 2.2 예시: 빨간색 블록을 상자에 넣는 로봇

사용자 명령: **"책상 위의 빨간색 블록을 상자에 담아 줘."**

```mermaid
sequenceDiagram
    actor User as 사용자
    participant Agent as Hermes Agent
    participant Vision as OpenCV / VLM
    participant Policy as VLA 행동 모델
    participant Control as 로봇 제어기
    participant World as 실제 또는 가상 환경

    User->>Agent: 빨간색 블록을 상자에 넣어 줘
    Agent->>Vision: 블록과 상자의 위치 확인 요청
    Vision-->>Agent: 물체 정보 및 위치 반환
    Agent->>Policy: 블록 이동 작업 요청
    Policy->>Control: 행동값 생성 및 전달
    Control->>Control: 허용 범위와 안전 조건 검증
    Control->>World: 검증된 행동 실행
    World-->>Vision: 실행 후 관측 정보
    Vision-->>Agent: 결과 확인 정보
    Agent->>Agent: 작업 결과와 개선점 기록
    Agent-->>User: 완료 또는 실패 상태 안내
```

이 과정에서 VLA의 빠른 행동 생성과 실제 로봇의 제어 루프는 상위 LLM 호출과 독립적으로 동작할 수 있어야 한다.

### 2.3 인간의 신체와 비교

| 인간의 기능 | 해당 기술 | 역할 |
| --- | --- | --- |
| 사고 및 판단 | GPT, Hermes Agent | 목표 해석과 계획 |
| 경험과 기억 | Hermes Memory, Skills | 작업 지식의 저장 및 재사용 |
| 시각 | OpenCV, VLM | 물체 및 환경 인식 |
| 감각에 따른 행동 결정 | SmolVLA, OpenVLA, GR00T | 구체적인 행동 생성 |
| 신경 전달 | ROS 2 | 구성 요소 간 메시지 전달 |
| 근육과 관절 | 모터, 액추에이터 | 물리적 움직임 구현 |
| 가상 훈련 공간 | MuJoCo, Isaac Lab | 다양한 환경에서 제어 및 학습 |

위 비교는 기술의 역할을 직관적으로 설명하기 위한 비유이며, 생물학적 인간의 학습 구조와 동일하다는 뜻은 아니다.

---

## 3. Hermes Agent의 학습과 로봇 행동 학습의 차이

### 3.1 Hermes Agent의 경험 기반 개선

Hermes Agent의 일반적인 자체 개선은 작업 결과로부터 유용한 정보를 기억하고, 반복 작업에 활용할 스킬이나 절차를 작성·개선하는 방식이다.

```mermaid
flowchart LR
    A["작업 수행"] --> B["결과 및 실패 분석"]
    B --> C["Memory 및 Skills 갱신"]
    C --> D["다음 작업에 활용"]
    D --> A
```

이 과정만으로 기본 LLM의 신경망 가중치가 변경되는 것은 아니다. 따라서 Hermes Agent의 경험 기반 개선과 딥러닝 파인튜닝은 구분해야 한다.

### 3.2 VLA 모델의 행동 학습

VLA(Vision-Language-Action) 모델은 영상, 자연어, 로봇 상태 등의 관측 정보에서 적절한 행동을 생성하도록 학습한다.

```mermaid
flowchart LR
    A["로봇 행동 데이터 수집"] --> B["행동값 예측"]
    B --> C["학습 목표에 따른 손실 계산"]
    C --> D["역전파 및 가중치 업데이트"]
    D --> B
    D --> E["학습된 행동 정책 평가"]
```

### 3.3 학습 방식 비교

| 구분 | Hermes Agent | VLA 모델 |
| --- | --- | --- |
| 핵심 학습 대상 | 작업 경험, 지식, 절차 | 관측과 로봇 행동의 관계 |
| 저장 대상 | 메모리, 스킬, 작업 기록 | 학습된 신경망 가중치 |
| 개선 방식 | 작업 경험의 기록 및 재활용 | 손실 계산, 역전파 등 모델 학습 |
| 기본 모델 가중치 | 일반적인 스킬 개선에서 변경하지 않음 | 학습 설정에 따라 업데이트 |
| 출력 | 작업 계획, 도구 실행 요청 | 행동값 또는 행동 시퀀스 |
| 예시 | 작업 순서를 개선 | 집게와 관절의 움직임을 개선 |

### 3.4 컵을 옮기는 작업에 적용

- **Hermes Agent:** 컵 위치를 먼저 확인하고 이동 경로를 검증해야 한다는 작업 절차를 기억하거나 개선한다.
- **SmolVLA:** 컵을 잡고 옮길 때 관절 및 집게를 어떻게 움직여야 하는지 행동 데이터로 학습한다.
- **로봇 제어기:** 해당 행동이 허용 범위 내에 있는지 확인하고 실행한다.

두 가지 학습 방식은 서로 대체하는 관계가 아니라 보완하는 관계이다.

---

## 4. ROS 2 연동과 적용 사례

### 4.1 ROS 2란?

ROS 2(Robot Operating System 2)는 로봇 소프트웨어 구성 요소 사이의 통신 및 개발을 지원하는 프레임워크이다. 센서, 제어기, 인식 및 행동 시스템을 분리된 구성 요소로 개발하고 연결할 수 있다.

| 핵심 개념 | 설명 |
| --- | --- |
| Node | 기능별로 동작하는 로봇 소프트웨어 구성 요소 |
| Topic | 지속적으로 발행·구독하는 메시지 통신 |
| Service | 요청 및 응답 기반 통신 |
| Action | 시간이 걸리는 작업의 목표, 진행 상황, 결과 등을 관리 |
| rosbridge | 웹소켓 등을 통해 ROS 시스템과 외부 프로그램을 연결하는 방식 |

### 4.2 Hermes Agent와 ROS 2 연결 개념

```mermaid
flowchart TD
    H["Hermes Agent"]
    T["로봇 전용 Tool / MCP"]
    G["명령 검증 및 안전 제한"]
    B["ROS Bridge 또는 사용자 정의 API"]
    R["ROS 2"]
    S["카메라 및 센서"]
    C["로봇 제어기"]
    E["가상 또는 실제 로봇"]

    H --> T --> G --> B --> R
    R --> C --> E
    S --> R
    E --> S
    R -.-> B
    B -.-> T
    T -.-> H
```

실제 로봇에는 언어 모델이나 에이전트의 판단에만 의존하지 않는 안전 제어가 필요하다. 속도 및 작업 범위 제한, 충돌 방지, 비상정지 등의 기능은 독립적으로 검증해야 한다.

### 4.3 적용 사례: hermes-ros

`hermes-ros`는 Hermes Agent와 ROS/ROS 2를 연결하기 위해 공개된 서드파티 플러그인이다.

2026년 12월 기준 공개 설명에 따르면 다음 기능을 제공한다.

- 로봇 위치 및 이동 상태 조회
- 카메라 영상 수집
- ROS Topic 및 Service 조회와 통신
- 로봇 이동 요청
- 속도, 이동 지속 시간 및 허용 영역 제한
- 비상정지 상태 관리
- 차단된 요청 기록
- 실제 장비 없이 시험할 수 있는 2D 모의 로봇

공개 플러그인: [hermes-ros](https://hermesagent.com/marketplace/hermes-ros)

> **주의:** hermes-ros는 서드파티 플러그인이며, 설치 환경과 버전, 로봇 종류에 따라 동작이 다를 수 있다. 플러그인의 소프트웨어 안전 기능이 실제 장비의 독립적인 안전 장치나 인증을 대체하는 것은 아니다. 교육에서는 모의 로봇 환경부터 사용한다.

### 4.4 가상 로봇 기초 실습 설계

실습 목표는 Hermes Agent가 자연어 명령을 이해한 후 외부 도구를 호출하여 가상의 로봇 상태를 변경하고 결과를 확인하는 것이다.

| 도구 이름(교육용 예시) | 역할 |
| --- | --- |
| `get_robot_state()` | 현재 위치 및 상태 조회 |
| `detect_target()` | 목표 물체의 위치 조회 |
| `request_move(target)` | 목표 위치 이동 요청 |
| `check_result()` | 작업 결과 확인 |

위 함수들은 교육용 인터페이스 예시이며, hermes-ros 플러그인의 실제 함수 이름이나 바로 실행 가능한 API 명세가 아니다.

**실습 순서**

1. Python으로 가상 로봇의 위치와 상태를 정의한다.
2. 상태 조회 및 이동 요청 함수를 작성한다.
3. 허용된 좌표와 명령만 처리하는 검증 로직을 구현한다.
4. 함수를 Hermes Agent의 도구 또는 MCP 서버와 연결한다.
5. 자연어 명령을 입력하고 도구 실행 결과를 확인한다.
6. 허용 범위를 벗어난 요청이 실제로 차단되는지 테스트한다.
7. 성공 및 실패의 원인을 기록하고 재사용할 작업 스킬을 작성한다.

---

## 5. 기존 AI Agent 기술과 비교

| 기술 | 핵심 역할 | 피지컬 AI 활용 |
| --- | --- | --- |
| GPT | 언어 이해 및 추론 | 사용자 명령 해석 |
| LangGraph | 상태 기반 그래프 워크플로우 | 작업 순서, 상태 전이 및 실패 처리 |
| CrewAI | 역할 기반 에이전트 협업 | 여러 작업 담당 에이전트 구성 |
| smolagents | 코드 및 도구 중심 에이전트 | 센서 분석 및 제어 함수 실행 |
| n8n | 워크플로우 자동화 | 작업 예약 및 모니터링 |
| MCP | 외부 도구 연결 표준 | 센서 조회 및 외부 로봇 API 연결 |
| Hermes Agent | 기억, 도구 실행, 스킬 관리 | 경험을 축적하는 상위 로봇 에이전트 |
| ROS 2 | 로봇 소프트웨어 통신 | 센서 및 제어 관련 메시지 전달 |
| SmolVLA / OpenVLA | 로봇 행동 생성 모델 | 환경에 적합한 움직임 예측 |

Hermes Agent는 LangGraph, CrewAI, MCP 등을 모두 대체하는 기술이 아니다. 각 기술은 작업 실행 흐름, 협업, 도구 연결 또는 경험 관리 등 서로 다른 목적을 가진다.

---

## 6. 피지컬 AI 교육과정 재구성

기존의 피지컬 AI 교육과정에 Hermes Agent 및 ROS 2를 추가한 학습 순서이다.

| 단계 | 학습 기술 | 학습 목적 |
| ---: | --- | --- |
| 1 | GPT, Function Calling | 외부 시스템 제어의 기본 원리 |
| 2 | MCP | 외부 도구 및 API 연결 |
| 3 | **Hermes Agent** | 자율 판단, 작업 계획, 메모리, 스킬 관리 |
| 4 | OpenCV, VLM | 물리적 환경 및 물체 인식 |
| 5 | ROS 2 | 로봇 구성 요소 간 통신 |
| 6 | MuJoCo | 가상 로봇 제어 및 물리 시뮬레이션 |
| 7 | LeRobot | 로봇 데이터 수집 및 학습 |
| 8 | SmolVLA | 경량 로봇 행동 모델 파인튜닝 |
| 9 | OpenVLA | 언어 모델 기반 행동 생성 |
| 10 | Isaac Lab | 대규모 시뮬레이션 및 강화학습 |
| 11 | NVIDIA GR00T | 범용 로봇 파운데이션 모델 |

```mermaid
flowchart TD
    A["GPT 및 Function Calling"] --> B["MCP"]
    B --> C["Hermes Agent"]
    C --> D["OpenCV 및 VLM"]
    D --> E["ROS 2"]
    E --> F["MuJoCo"]
    F --> G["LeRobot"]
    G --> H["SmolVLA"]
    H --> I["OpenVLA"]
    I --> J["Isaac Lab"]
    J --> K["NVIDIA GR00T"]
```

위 학습 순서는 입문 개발자를 대상으로 제안한 교육적 순서이다. 모든 기술이 뒤에 나오는 기술의 필수 선행조건이라는 뜻은 아니다.

---

## 7. Hermes Agent 16시간 교육과정

### 7.1 1일차: Hermes Agent 기본 기능 (8시간)

| 세부 주제 | 시간 | 학습 내용 및 실습 |
| --- | ---: | --- |
| 개념 및 설치 | 1H | AI Agent 기본 구조, 환경 준비 |
| LLM 연결 | 1H | 모델 설정, 기본 명령 입력 |
| Tools 및 Function Calling | 2H | 외부 함수 호출, 입력과 결과 확인 |
| Memory 및 Skills | 2H | 작업 경험 저장, 스킬 작성 및 재사용 |
| 경험 기반 개선 | 2H | 성공·실패 사례 분석, 작업 절차 개선 |
| **합계** | **8H** | |

### 7.2 2일차: 피지컬 AI 및 가상 로봇 연동 (8시간)

| 세부 주제 | 시간 | 학습 내용 및 실습 |
| --- | ---: | --- |
| MCP 서버 연동 | 2H | 외부 도구 등록 및 호출 |
| Python 가상 로봇 | 2H | 로봇 상태 정의 및 안전한 이동 함수 |
| ROS 2 연동 구조 | 2H | Node, Topic, Service, Action 이해 및 모의 환경 |
| 종합 미니 프로젝트 | 2H | 자연어 기반 가상 로봇 제어 |
| **합계** | **8H** | |

### 7.3 추천 개발 환경

| 환경 | 활용 방식 |
| --- | --- |
| Windows WSL2 | Ubuntu 기반 Hermes Agent CLI 실습 |
| Ubuntu | 에이전트, MCP, ROS 2 개발 및 실습 |
| Google Colab | Python, OpenCV 및 개별 모델 원리 학습 |
| 가상 로봇 | 도구 호출 및 로봇 작업 제어 시험 |
| 실제 로봇 또는 GPU 시스템 | 고급 행동 학습과 배포(선택) |

Hermes Agent의 설치 및 모델 인증은 릴리스별 공식 가이드에 따라 진행한다. ROS 2 연동, 소프트웨어 의존성, GPU 환경 및 추가 플러그인 설치는 사전에 준비하는 것을 권장한다.

### 7.4 종합 미니 프로젝트

**프로젝트명:** 자연어 기반 가상 로봇 작업 관리 에이전트

**목표:** Hermes Agent가 자연어 명령을 바탕으로 작업을 계획하고, 허용된 도구를 호출하여 가상 로봇의 상태를 변경하며, 실행 결과를 검증하고 기록한다.

| 단계 | 구현 내용 |
| ---: | --- |
| 1 | 사용자 자연어 입력 |
| 2 | Hermes Agent의 명령 해석 및 계획 |
| 3 | 가상 로봇 상태 조회 |
| 4 | 허용 범위 내의 이동 요청 |
| 5 | 실행 결과 확인 |
| 6 | 실패 원인 및 작업 결과 기록 |
| 7 | 반복 작업에 사용할 스킬 작성 |

**평가 체크리스트**

- [ ] 자연어 명령이 작업 계획으로 변환된다.
- [ ] 등록된 도구만 호출한다.
- [ ] 가상 로봇의 상태를 조회할 수 있다.
- [ ] 이동 명령 및 결과가 검증된다.
- [ ] 잘못된 요청과 허용 범위를 벗어난 요청은 차단된다.
- [ ] 성공 및 실패 사례를 기록한다.
- [ ] 이전 작업 경험을 스킬로 재사용할 수 있다.
- [ ] Hermes Agent의 스킬 개선과 VLA 파인튜닝의 차이를 설명할 수 있다.

16시간은 Hermes Agent와 가상 로봇 연동에 집중한 입문 과정의 제안이다. ROS 2 전체 개발, VLA 파인튜닝 및 실제 로봇 배포까지 숙달하는 과정은 아니다.

---

## 8. 종합 의견

향후 피지컬 AI 개발 역량은 크게 다음 세 영역으로 구분하여 교육할 수 있다.

| 영역 | 핵심 기술 | 개발 역량 |
| --- | --- | --- |
| AI Agent 개발 | GPT, Hermes Agent, MCP | 판단, 작업 계획, 도구 실행, 경험 관리 |
| 로봇 모델 학습 | LeRobot, SmolVLA, OpenVLA, GR00T | 행동 데이터 수집, 모델 학습 및 추론 |
| 로봇 시스템 제어 | ROS 2, MuJoCo, Isaac Lab | 물리적 실행, 시뮬레이션, 안전한 제어 |

```mermaid
flowchart TD
    PA["피지컬 AI 개발 역량"]
    PA --> AG["AI Agent 개발"]
    PA --> VL["로봇 행동 모델 학습"]
    PA --> RC["로봇 시스템 제어"]
    AG --> A1["Hermes Agent / GPT / MCP"]
    VL --> B1["LeRobot / SmolVLA / GR00T"]
    RC --> C1["ROS 2 / MuJoCo / Isaac Lab"]
```

기존 Python 및 AI Agent 개발자를 대상으로 한다면 **Hermes Agent + MCP + 가상 로봇 제어**를 통해 피지컬 AI를 체험한 뒤 LeRobot과 VLA 모델 학습, 로봇 시뮬레이션으로 확장하는 것을 권장한다.

**핵심 정리**

- Hermes Agent는 목표와 작업 순서를 관리하는 상위 에이전트이다.
- VLA와 WAM은 로봇의 행동 및 물리적 환경의 관계를 학습한다.
- ROS 2와 로봇 제어기는 실제 또는 가상 환경에서 안전하게 명령을 실행하도록 연결한다.
- Hermes Agent의 메모리와 스킬 개선은 신경망 가중치 학습과 구분해야 한다.
- 실제 로봇에 적용하기 전 가상 환경에서 충분히 테스트해야 한다.

---

## 9. 참고 자료

| 기술 | 공식 문서 및 프로젝트 |
| --- | --- |
| Hermes Agent | [GitHub (Nous Research)](https://github.com/NousResearch/hermes-agent) |
| Hermes Agent | [공식 문서](https://hermesagent.com/docs) |
| Hermes Agent 학습 | [Learning Path](https://hermesagent.com/docs/getting-started/learning-path) |
| Hermes Agent 도구 | [Tools and Toolsets](https://hermesagent.com/docs/user-guide/features/tools) |
| Hermes Agent 이벤트 훅 | [Observer Hooks](https://hermesagent.com/docs/developer-guide/observer-hooks) |
| Hermes ROS 연동 | [hermes-ros 서드파티 플러그인](https://hermesagent.com/marketplace/hermes-ros) |
| Function Calling | [OpenAI Function Calling](https://developers.openai.com/api/docs/guides/function-calling) |
| ROS 2 | [ROS 공식 문서](https://docs.ros.org/) |
| LeRobot | [Hugging Face LeRobot](https://huggingface.co/docs/lerobot) |
| SmolVLA | [SmolVLA 공식 가이드](https://huggingface.co/docs/lerobot/en/smolvla) |
| OpenVLA | [OpenVLA 프로젝트](https://openvla.github.io/) |
| MuJoCo | [MuJoCo 공식 문서](https://mujoco.readthedocs.io/) |
| Isaac Lab | [Isaac Lab 공식 문서](https://isaac-sim.github.io/IsaacLab/) |
| NVIDIA GR00T | [Isaac-GR00T GitHub](https://github.com/NVIDIA/Isaac-GR00T) |
| NVIDIA GR00T 2 | [GR00T 2 연구 자료](https://research.nvidia.com/labs/gear/gr00t-2/) |

> 기술 기능, 설치 방법 및 모델 지원 범위는 업데이트될 수 있으므로 실습 전 각 공식 문서의 현재 버전을 확인한다.
