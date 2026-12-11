---
title: 폴더 구조와 연결 방식
layout: default
---

[프로젝트 홈]({{ '/' | relative_url }})

## 폴더 구조

아래는 구현 구조입니다. 기능을 추가하는 시점에 해당 폴더를 만듭니다.

```text
sim/
  scenes/          Isaac Sim USD 씬
  run.py           시뮬레이션 실행 진입점
  devices/         로봇팔·카메라·가공기·컨베이어·AMR 동작과 상태
control/
  sequence.py      로컬 공정 순서와 인터록
  plc/             OpenPLC 연동과 Modbus 신호 매핑
vision/
  bin_picking/     RGB-D에서 로봇의 흡착 위치 추정
  inspection/      비전 검사 모델과 32건 로트 재생
  amr/             도킹용 적재대 검출
monitoring/
  agents/          LangGraph 진단과 복구 도구
  knowledge/       RAG용 매뉴얼과 작업표준
  dashboard/       공정 상태, 장애 이력, 월간 분석 화면
contracts/         공통 명령과 공정 이벤트 형식
docs/              구간별 설계와 주차별 계획
```

## 연결 방식

| 연결 | 첫 버전 | 확장 |
| --- | --- | --- |
| 공정 제어 → Isaac 장비 | Python에서 준비 상태를 확인한 뒤 장비 동작을 호출 | OpenPLC가 같은 단위의 시작 명령을 결정하고, Modbus 브리지가 장비에 전달 |
| 빈피킹 인지 → 로봇 제어 | 씬의 정답 좌표에서 흡착 위치를 가져옴 | RGB-D 추론 결과로 흡착 위치를 공급. 같은 로봇 동작을 호출 |
| 검사기 → 비전 검사 | 판정 구간을 모의 결과로 통과 | 카메라 프레임 또는 가상 로트의 이미지를 같은 검사 입력으로 전달 |
| 공정 제어 → 관제 | 공정 이벤트를 JSONL에 기록 | 관제 저장소에 적재해 장애 진단과 월간 집계에 사용 |

장비 명령에는 `command_id`, `part_id`, `action`을 사용하고, 장비는 `ready`, `busy`, `done`, `fault` 상태를 반환합니다. 로봇이 부품을 옮기는 단계에서는 지그 안착을 확인한 뒤 완료로 기록합니다. 공정 이벤트에는 `event_id`, `part_id`, `stage`, `status`, `timestamp`를 기록합니다. 검사 부하 테스트에서 생성하는 작업은 별도 `lot_id`로 묶습니다.

Isaac 관련 라이브러리는 `sim/`에서 사용합니다. 비전 모델과 관제는 이미지나 공통 이벤트를 받아 별도 Python 환경에서 실행할 수 있습니다. PLC 연동 이후에는 각 공정 단계의 시작 결정을 한 곳에서만 내립니다.

## 첫 실행 범위

1. `sim/scenes/`에 블록 하나, 흡착 로봇팔과 가공 지그를 배치합니다.
2. `sim/run.py`에서 흡착하고 지그에 놓는 동작을 실행합니다.
3. `control/sequence.py`에서 시작과 완료를 연결하고, 같은 `part_id`로 결과를 기록합니다.

첫 완료 기준은 리셋 후 세 번 연속으로 블록이 지그에 안착하고 완료 이벤트가 남는 것입니다.
