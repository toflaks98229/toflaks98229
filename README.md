<!-- 프로필 README: toflaks98229/toflaks98229 리포의 README.md 는 프로필 첫 화면에 렌더링됩니다. -->

# 안녕하세요, Unity 게임 프로그래머입니다 🎮

시스템 설계와 시뮬레이션에 관심이 많습니다.
"장르를 흉내 내는 것"보다 **그 장르를 성립시키는 핵심 시스템을 직접 구현하는 것**을 좋아해서,
전장 대형 배치에 헝가리안 알고리즘을 쓰거나, 로그라이크 타일에 열전도를 시뮬레이션하는 식의 프로젝트를 만들어 왔습니다.

📄 **[전체 포트폴리오 보기 →](https://toflaks98229.github.io)**

---

## 대표 프로젝트

| 프로젝트 | 장르 | 핵심 기술 |
|---|---|---|
| **[RTXX](https://github.com/toflaks98229/RTXX)** | 실시간 전략 (Total War 계열) | **헝가리안 알고리즘** 기반 최적 대형 배치 · **DOTS/Burst** 병렬화 · 각도별 방어 판정 |
| **[ASCIIROG](https://github.com/toflaks98229/ASCIIROG)** | ASCII 로그라이크 | **타일별 물질·온도 시뮬레이션** (화재 전파 / 기름 폭발 / 결빙·증기 / BFS 번개 전도) |
| **[Sandland](https://github.com/toflaks98229/Sandland)** | 드론 지휘 | NavMesh **편대 비행** (Line/Circle/V/Diamond) + 헝가리안 슬롯 배정 · 관제 모니터 UI |
| **[MX4](https://github.com/toflaks98229/MX4)** | 청소 시뮬레이터 | **UV 공간 RenderTexture 마스크** + HLSL 브러시 셰이더 · 밉맵 리드백 진행도 · **하드웨어 햅틱 연동** |
| **[SCPPJ](https://github.com/Proj-DreamCatcher/SCPPJ)** | 액션 어드벤처 *(팀)* | **VContainer DI** · 이벤트 버스 · 단서 추론 퍼즐 · 스텔스(소음 전파) |
| **[0MOJEON](https://github.com/toflaks98229/0MOJEON)** | 부머 슈터 | 데이터 드리븐 무기 시스템 · 적 FSM · 픽셀화/팔레트 양자화 렌더러 |

<details>
<summary><b>그 외 프로젝트 더 보기</b></summary>

<br>

| 프로젝트 | 장르 | 핵심 기술 |
|---|---|---|
| **[ASCII](https://github.com/toflaks98229/ASCII)** | ASCII 로그라이크 | 섀도캐스팅 FOV · AP 턴 시스템 · 절차적 월드 생성 (고도 → 기후 → 바이옴 → 하천 침식 → 도로) |
| **[CarDrive](https://github.com/toflaks98229/CarDrive)** | 운전 서바이벌 호러 | WheelCollider 차량 물리 (토크 곡선 · 기어비 · 연료) · 무한 도로 스트리밍 |
| **[JPNGame](https://github.com/toflaks98229/JPNGame)** | 일본어 학습 퍼즐 | 조사(は/が/を) 빈칸 채우기 · 드래그&드롭 카드 · CSV → ScriptableObject 파이프라인 |
| **[runMiyabirun](https://github.com/toflaks98229/runMiyabirun)** | 엔드리스 러너 | 무한 타일 생성 · 지형 상호작용 인터페이스 · DOTween 연출 |

</details>

---

## 기술 스택

**엔진 · 언어**
`Unity 2022.3 LTS` `Unity 6` `C#` `HLSL`

**렌더링**
`URP` `커스텀 Renderer Feature` `Compute/Fragment 셰이더` `RenderTexture`

**성능 · 아키텍처**
`DOTS / Burst / Job System` `오브젝트 풀링` `공간 해시 그리드` `VContainer (DI)` `이벤트 버스`

**설계 패턴**
`FSM` `Strategy` `Pub-Sub` `MVVM` `데이터 드리븐 (ScriptableObject + CSV 임포터)`

**직접 구현한 알고리즘**
`헝가리안 알고리즘` `BSP 던전 생성` `셀룰러 오토마타` `펄린 노이즈 지형` `섀도캐스팅 FOV` `BFS 전파` `유량 누적 하천 침식`

---

## 관심사

- **창발적 시스템** — 규칙 몇 개가 상호작용해서 설계자가 의도하지 않은 상황을 만들어내는 구조. ASCIIROG의 열/물질 시뮬레이션이 그 실험이었습니다.
- **최적화** — RTXX에서 수백 유닛을 다루며 DOTS와 Job System을 적용했습니다.
- **하드웨어 인터랙션** — MX4에서 Logitech Action Ring / MX Master 4 햅틱과 게임을 TCP로 연동했습니다.
