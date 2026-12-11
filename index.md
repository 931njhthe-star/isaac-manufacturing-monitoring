---
title: Isaac Sim 제조라인 통합관제
layout: default
---

로봇팔 한 대가 알루미늄 블록을 집어 가공기와 검사기에 넣고, 검사 완료품은 컨베이어를 거쳐 AMR로 이송하는 8주 개인 프로젝트입니다.

![Isaac Sim 제조라인 통합관제 흐름도]({{ '/isaac-manufacturing-orchestration.png' | relative_url }})

## 설계와 진행 상황

| 문서 | 내용 |
| --- | --- |
| [공정별 설계]({{ '/docs/process.html' | relative_url }}) | 각 단계의 시작 조건, 완료 신호, 실패 처리 |
| [폴더 구조와 연결 방식]({{ '/docs/architecture.html' | relative_url }}) | Isaac, 공정 제어, 비전 모델, 관제 간 역할과 연결 |
| [8주 계획]({{ '/docs/plan.html' | relative_url }}) | 주차별 구현 목표와 검증 기준 |
| [제조 셀 배치도]({{ '/manufacturing-process-layout.png' | relative_url }}) | 로봇팔, 카메라, 검사기, 컨베이어 및 AMR 배치 |
| [12월 2주차 작업사항 발표 자료]({{ '/비전 통합관제 - 12월 2주차 작업사항.pptx' | relative_url | uri_escape }}) | 기존 기획과 작업 기록 |

## 통합관제

공정 이벤트를 부품 ID로 묶어 가공·검사·이송 이력을 추적합니다. 완료 신호가 누락되면 장비 상태와 검사 등록 여부를 확인해 복구할 수 있는지 판단하고, 근거와 조치 결과를 사건 이력에 남깁니다. 작업자 메모와 유사 장애 이력은 진단에 활용하고, 사건 이력은 교대 인계와 월간 장애 분석에 사용합니다.
