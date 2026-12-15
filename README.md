# Operation Kivotos — 포트폴리오 제출 시점 코드 (2026-11)

> ### 저작권 및 저장소 안내
>
> 본 저장소는 **소스 코드와 설계 문서만 포함**합니다.
> 캐릭터 · 배경 · 음원 등 모든 아트 에셋의 저작권은 **NEXON Games / Blue Archive**에 있으며,
> 본 저장소에는 포함되어 있지 않습니다.
>
> 비상업 개인 학습 목적의 프로젝트이며, 배포 및 상업적 이용 계획이 없습니다.
> 에셋이 제외되어 있어 Unity에서 바로 실행되지 않습니다 — 플레이 화면은 아래 **시연 영상**을 참고해 주세요.

> ### 이 저장소에 대하여
>
> 포트폴리오 PDF에 실린 코드와 **같은 시점(2026-11)** 의 스냅샷입니다.
> 이후 개발은 다른 저장소에서 계속되며, 이 저장소는 PDF와 내용이 어긋나지 않도록 고정해 둡니다.
> 아래 표의 링크를 누르면 PDF 각 쪽의 코드가 있는 파일 · 줄로 바로 이동합니다.

---

## 1. 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| **장르** | 3D 쿼터뷰 액션 RPG (4인 파티 태그) |
| **엔진** | Unity 6.3 LTS |
| **개발 기간** | 2026.01 ~ 2026.11 (1인 개발) |
| **주요 기술** | C# · UniTask · Addressables · NPOI |

**코어 루프** — 탐험 / 전투 → 재화 획득 → 장비 / 스탯 강화 → 상위 던전 공략

- **시연 영상:** [YouTube](https://www.youtube.com/watch?v=0MZD8OYk_so)

---

## 2. PDF 쪽 → 코드 위치

PDF의 코드 상자는 가드 · 로그 줄만 빼고 저장소 코드를 옮긴 것입니다.

### ① 필드 몬스터 관리 (PDF 24 ~ 27쪽)

구역(Sector) 단위로 켜고 끄던 방식을 **거리 기반 활성화**로 바꿨습니다.
반경 두 개(켜기 20m · 끄기 25m)로 경계 깜빡임을 없애고, 지난 프레임과 달라진 스포너만 켜고 끕니다.

| PDF | 내용 | 코드 |
| --- | --- | --- |
| 26쪽 ① | 켜져 있으면 25m, 꺼져 있으면 20m | [`DistanceActivation.IsWanted`](Assets/Scripts/Managers/Activation/DistanceActivation.cs#L43) |
| 26쪽 ② | 바뀐 스포너만 켜고 끄기 · 집합 교체 | [`ActivationManager.Step`](Assets/Scripts/Managers/Activation/ActivationManager.cs#L113) |
| 26쪽 ③ | 교전 중인 몬스터는 회수를 미룸 | [`SpawnerManager.DeActivate`](Assets/Scripts/Managers/Core/Field/SpawnerManager.cs#L108) |

결과: 가장 느린 1% 프레임(p99) 4.68 → 2.50ms (▼47%) · 한 번에 생기는 몬스터 최대 119 → 17 · 경계 왕복 깜빡임 136 → 0

### ② 전투 행동 설계 (PDF 28 ~ 30쪽)

'입력 → 발동 → 끝' 단발형 구조를, 패턴 하나를 처음부터 끝까지 맡는 **Runner** 구조로 바꿨습니다.
플레이어 · 일반 몬스터 · 보스가 같은 `SkillSystem`을 쓰고, 패턴을 고르는 곳(선택기)만 다릅니다.

| PDF | 내용 | 코드 |
| --- | --- | --- |
| 29쪽 ① | 패턴 시작 · 패턴마다 칠판(PatternMemo) 비움 | [`PatternRunner.Start`](Assets/Scripts/SkillSystem/PatternRunner.cs#L16) |
| 29쪽 ② | Action을 차례로 실행 | [`PatternRunner.Tick`](Assets/Scripts/SkillSystem/PatternRunner.cs#L31) |
| 29쪽 ③ | 마지막 Action이 끝나면 한 곳에서 알림 | [`SkillSystem.Update`](Assets/Scripts/SkillSystem/SkillSystem.cs#L42) |
| 30쪽 | 신호(태그)가 오면 조건이 맞는 Task만 실행 | [`PatternRunner.OnEvent`](Assets/Scripts/SkillSystem/PatternRunner.cs#L56) |
| 30쪽 ① | 고른 값을 패턴 안 칠판에 저장 | [`ChooseEvent`](Assets/Scripts/Pattern/Event/ChooseEvent.cs#L14) |
| 30쪽 ② | 고른 값과 비교 = 분기 | [`PatternTask.Matches`](Assets/Scripts/SkillSystem/PatternTask.cs#L19) |

관련 구조: [`Pattern`](Assets/Scripts/SkillSystem/Pattern.cs) · [`PatternAction`](Assets/Scripts/SkillSystem/PatternAction.cs) · [`PatternMemo`](Assets/Scripts/SkillSystem/PatternMemo.cs) · 행동 부품 [`Pattern/Event/`](Assets/Scripts/Pattern/Event) · 배치 [`Pattern/Placement/`](Assets/Scripts/Pattern/Placement)

### ③ 리소스 수명 관리 (PDF 31 ~ 33쪽)

Global / Scene 2버킷이던 구조를 **수명 스코프**로 바꿨습니다.
스코프는 자기가 쥔 키만 기록하고, 사라질 때 그 키만 정산합니다 — 호출부에서 직접 Release 하는 줄은 0입니다.

| PDF | 내용 | 코드 |
| --- | --- | --- |
| 32쪽 ① | 이 스코프가 처음 쥘 때만 기록 | [`ResourceScope.LoadAsync`](Assets/Scripts/Managers/Core/Resource/ResourceScope.cs#L27) |
| 32쪽 ② | 사라질 때 쥔 키만 −1 | [`ResourceScope.Dispose`](Assets/Scripts/Managers/Core/Resource/ResourceScope.cs#L68) |
| 32쪽 ② | 팝업 스택 0 → 1 이면 생성 | [`UIManager.ShowPopupUIAsync`](Assets/Scripts/Managers/Core/UIManager.cs#L135) |
| 32쪽 ② | 팝업 스택 1 → 0 이면 정산 | [`UIManager.ClosePopupUI`](Assets/Scripts/Managers/Core/UIManager.cs#L203) |

관련 구조: [`ResourceRegistry`](Assets/Scripts/Managers/Core/Resource/ResourceRegistry.cs) · [`ResourceManager`](Assets/Scripts/Managers/Core/Resource/ResourceManager.cs)

결과: Global 상주 메모리 513 → 205MB (▼60%) · 던전 왕복 후 남는 메모리 +18.7 → ≈0MB

---

## 3. 설계 문서

구현 배경과 측정 기록은 `docs/`에 있습니다.

- **필드 몬스터 관리** — [`docs/FieldEntity/`](docs/FieldEntity/README.md) · 7가지 방식 비교 [`Policy_Result.pdf`](docs/FieldEntity/Policy_Result.pdf) · Sector → 거리 결과 [`After_Result.pdf`](docs/FieldEntity/After_Result.pdf)
- **전투 행동 설계** — [`docs/CombatAbility/`](docs/CombatAbility/README.md) · 최종 구조 [`06_Final_Structure.md`](docs/CombatAbility/06_Final_Structure.md)
- **리소스 수명 관리** — [`docs/ResourceSystem/`](docs/ResourceSystem/Phase4_Result.md)
- **비동기 파이프라인** — [`docs/AsyncResourcePipeline/`](docs/AsyncResourcePipeline/README.md)

---

## 4. 저장소 구조

```text
📦 Assets
 ┣ 📂 Scripts
 ┃ ┣ 📂 SkillSystem    # SkillSystem · PatternRunner · Action · Task · PatternMemo
 ┃ ┣ 📂 Pattern        # 행동 부품(Event: 고르기 · 발사 · 타격 · 소환) · 배치(Placement)
 ┃ ┣ 📂 Managers
 ┃ ┃ ┣ 📂 Activation   # 거리 기반 활성화 (DistanceActivation · ActivationManager)
 ┃ ┃ ┗ 📂 Core         # Resource(스코프 · 레지스트리) · Field(스포너) · UI · Pool 등
 ┃ ┣ 📂 Controllers    # 플레이어 / 몬스터 제어, 몬스터 Behavior Tree
 ┃ ┣ 📂 Gameplay       # 던전 클리어 · 전멸 조건, 진행 연출(Director)
 ┃ ┣ 📂 Data           # ScriptableObject 정의 및 데이터 모델
 ┃ ┗ 📂 UI             # 팝업 스택, 인벤토리 / 장비 슬롯
 ┃
 ┣ 📂 Editor           # Excel 임포터 (NPOI → ScriptableObject), 디버그 도구
 ┗ 📂 ExcelData        # 기획 데이터 원본

📦 docs                # 설계 문서 및 실측 결과
📦 ProjectSettings     # Unity 프로젝트 설정
```

---

## 5. 빌드 및 의존성

본 저장소에는 아트 에셋과 외부 라이브러리 바이너리가 포함되어 있지 않아 그대로 빌드되지 않습니다.
Excel 파싱에 사용하는 **NPOI**는 라이선스 문제를 피하기 위해 DLL을 제외했습니다.
