# USA project 서론

## 프로젝트 요약

&#x20;USA(Unity SRPG with AI) project는 Unity 기반 SRPG 프레임워크 위에, 플레이어의 행동 로그를 반영해 NPC 전략과 내러티브/컨텐츠를 동적으로 변화시키는 생성형 AI 연동 프로젝트이다.

&#x20;즉, 탐험형 SRPG + PvE + 행동 축적 → 세계 변화를 기반으로 일반적인 분기 선택지 중심이 아니라 플레이어의 플레이 로그를 기반으로 진행하는 방식을 목표로 한다. 프로젝트 구현의 중점은 전투가 아니라

* (A) 플레이어 행동 관측(로그/태그화)
* (B) 성향/상태 추정(예: Moral/Benefit/Freedom, TRIANGLE STRATEGY 참조)
* (C) Director가 이벤트/NPC 반응/적 행동 파라미터를 결정
* (D) 그 결과가 다음 탐험/거점 대사/난이도에 반영

&#x20;참고 작품은 **TRIANGLE STRATEGY**, **Escape from Duckov** 이다.

## 시스템 구성

* **Action Logger**: 전투/탐험 행동 로그 수집
* **Conviction Estimator**: 로그 → 성향점수 업데이트
* **Event Director**: 현재 상태 + 성향점수 → 다음 이벤트 타입/반응 선택(가중치)
* **LLM Text Generator(추가 과제)**: 선택된 이벤트 타입을 바탕으로 텍스트/대사 변형 생성(표현 계층)
* **World State**: 결과를 거점 NPC 반응/적 AI 파라미터/다음 탐험 조건에 반영

## 구현 범위

* 씬 3개: Boot / Hub(거점) / Expedition(탐험)
* 탐험은 12×12 그리드 적당한 맵, 턴제 이동
* 상호작용 2종(NPC 대화, 파밍)
* 전투는 같은 맵에서 간단 해결(인접 공격)로 축소(추후 고도화)
* 로그 기반 성향 변화 + 이벤트 카드 + 디버그 UI(선택 이유 표시)

## 평가 방법

* 동일 목표(목적지 도달)에서
  * A 플레이: 불필요 처치↑
  * B 플레이: 회피/대화↑\
    두 플레이를 비교해서
  1. 이벤트/대사/적 파라미터가 실제로 다르게 나오는지 ¿
  2. 사건 다양성(이벤트 타입 분포 차이) 간단 지표로 제시

## 환경 설정

* Unity 6.3 LTS (6000.3.2f1)
* Libraries
  * TMP Essential Resources
