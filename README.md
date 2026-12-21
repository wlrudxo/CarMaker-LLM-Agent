# CarMaker LLM Agent

IPG CarMaker 자율주행 시뮬레이션에 LLM Agent를 연결해, 주행 중 상황을 판단하고 차량을 제어하는 연구용 애플리케이션입니다.

![CarMaker 수동 작업의 병목과 CarMaker Agent 루프](docs/images/concept.png)

## 동작 구조

![CarMaker telemetry에서 trigger, LLM 판단, 명령 실행, 결과 환류로 이어지는 루프](docs/images/loop_overview.png)

1. 백엔드가 CarMaker 차량 상태를 읽어 활성 트리거의 조건을 검사합니다. 검사 사이에 0.1초씩 기다립니다.
2. 조건이 맞으면 시뮬레이션을 0.0001배속으로 늦추고 현재 차량 상태와 트리거 메시지를 LLM에 보냅니다.
3. 응답을 받으면 1배속으로 복귀한 뒤 응답에서 제어 명령을 추출해 실행합니다.
4. 명령 실행이 끝나면 감시를 재개합니다. 다음 트리거가 발동하면 제어 이후의 차량 상태가 새 판단의 입력이 됩니다.

규칙 모드에서 실행할 명령을 지정하면 LLM 호출을 건너뛰고 해당 명령을 실행합니다.

## 예시: 보행자 긴급 회피

버스 뒤에서 보행자가 뛰어드는 시나리오(약 65 km/h, 제동만으로는 회피 불가)에서 세 방식을 비교했습니다.

| 이미지 | 결과 |
|---|---|
| ![보행자 긴급 회피 장면](docs/images/pedestrian_scene.png) | **Rule-based (AEB)**: 보행자 충돌<br>**LLM Single-shot**: 과조향으로 건물 충돌<br>**LLM Feedback Loop**: 실패 결과로 조향, 제동을 보정해 회피 |

![제어 방식별 차량 궤적 비교](docs/images/trajectory_comparison.png)

## 주요 기능

- LLM 채팅으로 시뮬레이션 조작
- 조건식 기반 trigger 등록(아래 예시)
- 시나리오별 프롬프트 템플릿
- 실시간 telemetry 확인
- 독립 실행 Python 도구(제어, 모니터링, 실험)

![trigger 조건 설정 화면](docs/images/trigger_examples.png)

## 구성

```text
SvelteKit UI ── HTTP ── FastAPI backend ── Claude CLI
                              │
                        TCP command
                              │
                      IPG CarMaker
```

| 구성 요소 | 역할 |
|---|---|
| [웹 UI](v3/apps/frontend/src/routes/) | 채팅, 차량 제어, 트리거 설정 |
| [데스크톱 셸](v3/apps/desktop-electron/src/main.js) | Electron 창과 백엔드 연결 |
| [API](v3/services/python-api/app/main.py) | [요청 처리](v3/services/python-api/app/api/routes/), [명령 실행과 트리거 감시](v3/services/python-api/app/services/) |
| [독립 실행 도구](workspace/carmaker_llm_scenario_skill/agent/) | Python으로 시나리오 실행 및 차량 상태 조회 |
| [지도 검색](MapGenerator/) | 지도 임베딩 생성과 검색(선택) |

## 요구사항

- Windows, Python 3.11 이상, Node.js(20.19 이상인 20.x 또는 22.12 이상)와 npm
- IPG CarMaker(별도 라이선스, 저장소에 포함하지 않음)와 TCP command interface
- 인증된 Claude CLI

## 실행과 연결

저장소 루트에서 PowerShell로 [시작 파일](v3/start_v3_dev.bat)을 실행합니다.

```powershell
.\v3\start_v3_dev.bat
```

[실행 스크립트](v3/scripts/dev-windows.ps1)는 첫 실행 때 Python 가상환경을 만들고 Python과 npm 패키지를 설치합니다. 프런트엔드 주소는 `http://127.0.0.1:4173`입니다. 스크립트는 8000, 8010, 18000 중 처음 비어 있는 포트를 백엔드에 할당하고 Electron에 주소를 전달합니다. 실행 창 세 개 중 하나를 닫으면 나머지도 종료됩니다.

1. 실행 창에 표시된 백엔드 주소에 `/health`를 붙여 열고 `"status":"ok"`를 확인합니다. 이 응답은 API가 준비됐다는 뜻입니다.
2. **앱 설정 → Claude 실행 폴더**에서 전용 폴더를 지정하고 저장합니다. [Claude 호출 코드](v3/services/python-api/app/services/chat.py)는 권한 확인을 생략하므로 신뢰하는 시나리오만 사용하고 민감한 파일은 실행 폴더에 두지 마세요.
3. CarMaker에서 TCP 명령 인터페이스를 준비합니다. **자율주행 → 설정**에서 Host와 Port(기본값 `localhost:16660`)를 맞추고 **Connect**를 눌러 **Connected**를 확인합니다.
4. **자율주행 → 트리거 설정**에서 조건을 등록하고 활성화합니다. **차량 제어**에서 **Start Monitor**를 누른 뒤 **Start Trigger**를 누릅니다.

백엔드 설정은 [환경 변수 예시](v3/services/python-api/.env.example)를 참고하세요. [현재 작업 상태](STATUS.md)와 [기여 지침](AGENTS.md)도 확인할 수 있습니다.

## 인용

지경태, 원동열, 고찬혁, 한경석. "LLM 에이전트를 활용한 CarMaker 기반 자율주행 시뮬레이션 의사결정 시스템." 한국자동차공학회 2026 춘계학술대회.

## 사사

이 연구는 2025년도 정부(과학기술정보통신부)의 재원으로 정보통신기획평가원의 지원을 받아 수행된 연구임 (No.RS-2025-25422680, Meta cognitive AGI Framework and its Applications)

## 라이선스

[MIT License](LICENSE), VOICE Lab, Hanyang University
