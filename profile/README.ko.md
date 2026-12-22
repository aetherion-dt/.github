<p align="center">
  <a href="https://atrn.ai/"><img src="https://atrn.ai/img/og-ko.jpg" alt="에테리온 — 건물을 소프트웨어처럼 운영합니다." width="100%"></a>
</p>

<p align="center"><a href="https://github.com/aetherion-dt">English</a> · <b>한국어</b> · <a href="https://github.com/aetherion-dt/.github/blob/main/profile/README.ja.md">日本語</a></p>

<p align="center">
  <b>BIM · 에너지 시뮬레이션 · 디지털 트윈</b><br>
  에테리온(Aetherion)은 빌딩 디지털 트윈 플랫폼 <b>FACADE</b>를 만들고, 정밀 BIM 제작과 EnergyPlus 기반 에너지 시뮬레이션을 한 팀으로 수행합니다. 서울.
</p>

<p align="center">
  <a href="https://atrn.ai/">홈페이지</a> ·
  <a href="https://www.youtube.com/watch?v=nLpeEEp38Qw">제품 투어 영상</a> ·
  <a href="https://www.linkedin.com/company/aetherion-dt">LinkedIn</a> ·
  <a href="https://www.youtube.com/@aetherion-dt">YouTube</a> ·
  <a href="mailto:atrn@atrn.ai">atrn@atrn.ai</a>
</p>

---

## Aetherion Open Source

모의 운영 체험 · [세계 10곳 조명 비교](https://labs.atrn.ai/demo/building-gym/lighting/studio.html?site=sg) · [100층 환기 장애 대응](https://labs.atrn.ai/demo/building-failure-lab/campus/campus.html) · [재실 신호 누락 찾기](https://labs.atrn.ai/demo/occupancy-engine/campus/scale.html?role=desk) · [회의실 600개 검색](https://labs.atrn.ai/demo/room-intelligence/campus/campus.html?role=staff) · [고층 출근 피크](https://labs.atrn.ai/demo/elevator-lab/campus/peak.html) · [공간별 소음 비교](https://acoustic.atrn.ai/rooms/?scale=campus&role=desk) · [단지 운영과 현장 점검](https://city.atrn.ai/?role=desk&scale=100)


**[에테리온 오픈소스 둘러보기 ↗](https://labs.atrn.ai/ko/)**

브라우저에서 오픈소스 실험 8개를 실행해 보세요. 각 실험에는 재현 예시와 모델의 한계를 담았습니다.

### 01　Acoustic Studio

<a href="https://acoustic.atrn.ai/"><img width="100%" src="https://raw.githubusercontent.com/aetherion-dt/acoustic-studio/main/acoustic-v26.png" alt="Acoustic Studio · V26"></a>

**내 방의 울림을 바꾸기 전과 후로 비교하세요.** 휴대폰을 고정하고 세 번 측정한 결과를 저장하세요. 커튼을 닫고 다시 확인한 뒤, 3D에서 스피커 위치와 흡음 패널 배치를 비교해 보세요.

<b><a href="https://acoustic.atrn.ai/">웹에서 바로 체험 ↗</a></b> · <a href="https://github.com/aetherion-dt/acoustic-studio">코드</a><br> <a href="https://github.com/aetherion-dt/acoustic-studio#korean-guide">휴대폰 사용법</a>

<sub>측정 → 휴대폰만을 선택하세요. 같은 기기에서의 상대 비교용입니다.</sub>

### 02　Edge Vision

<a href="https://vision.atrn.ai/watch.html?lang=ko"><img width="100%" src="https://raw.githubusercontent.com/aetherion-dt/aetherion-edge-vision/main/docs/images/watch.ko.jpg" alt="주차장 영상에서 두 모델의 사람 검출 결과 비교"></a>

<p>같은 영상에서 두 AI 모델이 찾은 사람 수를 비교하고, 결과가 달라지는 다음 장면으로 이동해 보세요.</p>

<b><a href="https://vision.atrn.ai/watch.html?lang=ko">네 장면 비교하기 ↗</a></b> · <a href="https://github.com/aetherion-dt/aetherion-edge-vision">코드</a><br>

<sub><a href="https://github.com/aetherion-dt/aetherion-edge-vision/blob/main/media/SOURCES.ko.md">영상 출처</a> · MEVA KF1 · Kitware / IARPA · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></sub>

### 03　Open City

버스 노선을 바꿔 상점과 공공시설이 모두 가까운 정류장을 찾아보세요. 모의실험에서 거리 조건을 비교할 수 있으며 실제 횡단 안전성은 별도로 확인해야 합니다.

**[도시 시뮬레이션 열기 ↗](https://city.atrn.ai/)** · [소스 코드](https://github.com/aetherion-dt/open-city-oss) · [지도·사진 출처](https://github.com/aetherion-dt/open-city-oss/blob/main/docs/notices/README.md)

### 04　Elevator Lab

[승강기 배차 방식별 대기열 재생](https://labs.atrn.ai/demo/elevator-lab/?lang=ko)

[![어느 배차 방식이 긴 대기를 줄일까요?](https://labs.atrn.ai/elevator-lab.png)](https://labs.atrn.ai/demo/elevator-lab/)

**어느 배차 방식이 긴 대기를 줄일까요?** 과부하 900명을 선택하고 운행 설정에서 잔여 승객 처리를 켠 뒤 10분 시점을 누르세요. 10분까지 탑승한 사람의 대기시간 95백분위는 도착순이 5초 짧지만, 전원을 포함하면 도착순 2,405초, 구역 우선 2,357초로 순위가 바뀝니다.

**[데모 열기 ↗](https://labs.atrn.ai/demo/elevator-lab/)** · [실험 방법](https://labs.atrn.ai/ko/elevator-lab/) · [소스 코드](https://github.com/aetherion-dt/elevator-lab) · MIT

### 05　Building Failure Lab

[![예비 팬 한 대로 어느 방부터 복구할까요?](https://labs.atrn.ai/building-failure-lab.png)](https://labs.atrn.ai/demo/building-failure-lab/)

**예비 팬 한 대로 어느 방부터 복구할까요?** 3D 모형을 돌려 강당을 선택해 보세요. 25분에 예비 팬이 북측 급기를 복구합니다. 이때 기동 실패를 선택하면 급기가 끊긴 방의 인원이 32명에서 72명으로 늘어납니다.

**[데모 열기 ↗](https://labs.atrn.ai/demo/building-failure-lab/)** · [실험 방법](https://labs.atrn.ai/ko/building-failure-lab/) · [소스 코드](https://github.com/aetherion-dt/building-failure-lab) · MIT

[Air Quality Replay · 조리실 후드를 늦게 켜면?](https://labs.atrn.ai/demo/building-failure-lab/air-replay/) · [GitHub](https://github.com/aetherion-dt/building-failure-lab/tree/main/air-replay)

### 06　Building Gym

[주말·공휴일 전력 예측 검증](https://labs.atrn.ai/demo/building-gym/operations/?lang=ko&role=year#calendarReview) · [냉난방 장애와 정상 기간의 실측 비교](https://labs.atrn.ai/demo/building-gym/operations/?lang=ko&role=portfolio&review=hvac)

[건물별 점검](https://labs.atrn.ai/demo/building-gym/operations/?lang=ko&role=portfolio) · 사무용 건물의 야간 전력 기록과 모의 단지의 조명 장애 우선순위를 각각 확인하세요.

[빈방 점등 점검](https://labs.atrn.ai/demo/building-gym/operations/?lang=ko&role=owner#idlePanel) · 3D에서 소등 대기 시간을 바꿔 조명과 냉난방 전력량을 비교하세요.

[계절별 전력량과 예측 오차 보기](https://labs.atrn.ai/demo/building-gym/operations/?lang=ko&role=year). 2025년 기상 기록을 3D로 재생하고, 누적 전력량을 비교하세요. 별도의 탈린공대 계량기와 포르투갈 전력 소비 기록으로 하루 사용량 예측 오차도 확인할 수 있습니다.

[24개 공간의 조명·냉난방 전력량을 비교해 보세요.](https://labs.atrn.ai/demo/building-gym/operations/?lang=ko&role=owner) 시간별 막대를 누르면 최대 전력 시점에 가장 많이 사용한 공간을 3D로 볼 수 있습니다. 모의 운영 결과입니다.

[![사람이 올 때 냉방을 켜면 얼마나 절약할까요?](https://labs.atrn.ai/building-gym.png)](https://labs.atrn.ai/demo/building-gym/)

**사람이 올 때 냉방을 켜면 얼마나 절약할까요?** 여름, 시드 42, 용량 6kW 조건에서 재실 기반 냉방은 전력량을 106.27kWh에서 70.57kWh로 줄입니다. 쾌적 범위를 벗어난 재실 시간은 0시간에서 6시간으로 늘어납니다. 온도 센서를 Offline으로 바꿔 보세요.

[무선 조명 시뮬레이션 · 3D](https://labs.atrn.ai/demo/building-gym/lighting/twin.html) · [48,000](https://labs.atrn.ai/demo/building-gym/lighting/)

**[데모 열기 ↗](https://labs.atrn.ai/demo/building-gym/)** · [실험 방법](https://labs.atrn.ai/ko/building-gym/) · [소스 코드](https://github.com/aetherion-dt/building-gym) · MIT

### 07　Occupancy Engine

[![공실일까요, 센서 결측일까요?](https://labs.atrn.ai/occupancy-engine.png)](https://labs.atrn.ai/demo/occupancy-engine/)

**공실일까요, 센서 결측일까요?** 5개 층의 15분 단위 재실 추정값과 신호 누락 구간을 확인합니다.

[Demo](https://labs.atrn.ai/demo/occupancy-engine/) · [Labs](https://labs.atrn.ai/ko/occupancy-engine/) · [GitHub](https://github.com/aetherion-dt/occupancy-engine) · MIT

### 08　Room Intelligence

[![7명이 화상 회의를 하려면?](https://labs.atrn.ai/room-intelligence.png)](https://labs.atrn.ai/demo/room-intelligence/visitor.html)

**7명이 화상 회의를 하려면?** 인원과 설비, 시작 시간을 바꿔 가능한 회의실을 찾습니다.

[Demo](https://labs.atrn.ai/demo/room-intelligence/visitor.html) · [Labs](https://labs.atrn.ai/ko/room-intelligence/) · [GitHub](https://github.com/aetherion-dt/room-intelligence) · MIT

### 하는 일
- **설계 파일에서 운영 화면까지.** BIM 모델이 실시간 운영 화면이 됩니다. 설비·센서·알림 위치를 3D로 보여 줍니다.
- **건물에 묻습니다.** AI가 건물에 관한 질문에 답하고, 답의 근거가 된 설비와 데이터를 3D로 보여 줍니다.
- **계획할 수 있는 에너지.** EnergyPlus 기반 시뮬레이션으로 리모델링과 운영 결정을 돕습니다.
- **기존 건물에 그대로.** 건물이 이미 쓰는 BACnet/IP·Modbus로 연결하고, 클라우드나 보안 폐쇄망에 설치합니다.

### 적용 현장
- **팩토리얼 성수, 서울** — 국내 건물 최초로 SmartScore Gold를 받은 건물입니다. 디지털 트윈 영역을 삼성전자 b.IoT와 공동 수행했고, 통합 제어점 1,000점 이상을 한 플랫폼에서 다룹니다. ([레퍼런스](https://atrn.ai/reference/))
- **광화문 이화빌딩, 서울** — 에테리온 사무실이 있는 건물로, FACADE 디지털 트윈으로 구현했습니다. ([사례 글](https://atrn.ai/insights/ehwa-building-digital-twin/) · [영상](https://www.youtube.com/watch?v=rLwOPrdK5wM))

### CES 2027에서 만나요
국토교통부 AX-Sprint 공동관, **부스 36111**, LVCC South Hall 2, 라스베이거스 · 2027년 1월 6~9일 ([자세히](https://atrn.ai/insights/ces-2027/))

### 더 읽기
[BIM 디지털 트윈 구축](https://atrn.ai/insights/bim-to-digital-twin/) · [디지털 트윈 도입 체크리스트](https://atrn.ai/insights/digital-twin-checklist/) · [빌딩 데이터 용어 10개](https://atrn.ai/insights/building-data-glossary/)
