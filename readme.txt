React 기반 에이전트 시뮬레이터 생성 프롬프트 (KOR)

제목:
React와 HTML5 Canvas를 결합한 실시간 소매 매장 동선 시뮬레이션 대시보드 개발

기술 스택:
React (Functional Components), Hooks (useRef, useEffect, useState), HTML5 Canvas API, Lucide-react (아이콘용)

구조 및 설계 요구사항

1. 하이브리드 아키텍처
React:
사이드바 제어판, 실시간 통계 수치(현재 인원, 혼잡도), 이벤트 버튼(세일 시작 등)을 관리
Canvas:
별도의 StoreCanvas 컴포넌트를 생성하여 useRef를 통해 캔버스 컨텍스트에 접근하고,
requestAnimationFrame으로 초당 60프레임의 에이전트 이동을 렌더링

2. 데이터 모델 및 알고리즘
에이전트 객체:
각 고객(점)은 x, y, targetX, targetY, velocity, state(이동/쇼핑/계산) 데이터를 가짐
Pathfinding:
매장 진열대(장애물)를 피해 목적지까지 가는 최단 경로 알고리즘을 JS 클래스로 구현
Steering Behaviors:
에이전트 간의 Separation(충돌 방지)과 Arrive(목적지 감속) 로직을 벡터 연산으로 구현하여 부드러운 움직임 제공

3. UI 구성
좌측: 시뮬레이션 설정 (고객 유입 속도 조절, 히트맵 On/Off, 리셋 버튼)
중앙: 800x600 크기의 메인 시뮬레이션 Canvas
우측: 실시간 분석 (가장 붐비는 코너 Top 3, 시간당 예상 매출 등)
프롬프트 핵심 명령

React 환경에서 useRef를 사용하여 Canvas 애니메이션 루프가 React의 리렌더링과 독립적으로 부드럽게 작동하도록 코드를 작성해줘. 
모든 에이전트 로직은 클래스나 커스텀 훅으로 분리하여 유지보수가 가능하게 구성해줘.