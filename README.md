# sc2_adjutant_kr — 테란 부관 (StarCraft II, 한국어)

스타크래프트 2 테란 부관의 한국어 알림 음성을 [CESP v1.0](https://openpeon.com) 이벤트 카테고리에 맞춰 묶은 사운드 팩입니다. 원래 용도가 알림이라 "광물이 부족합니다"는 한도 도달에, "연구 완료"는 작업 완료에 그대로 대응합니다.

## 설치

```bash
peon packs install sc2_adjutant_kr
peon packs use sc2_adjutant_kr
```

## 카테고리별 음성

### `session.start` (세션 시작)

| 파일 | 대사 |
|------|------|
| `sounds/AdjutantReceivingTransmission_KR.wav` | 신호 수신 중. |
| `sounds/AdjutantGameResumed_KR.wav` | 게임을 계속합니다. |

### `task.acknowledge` (작업 수락)

| 파일 | 대사 |
|------|------|
| `sounds/AdjutantReceivingTransmission_KR.wav` | 신호 수신 중. |
| `sounds/AdjutantGameResumed_KR.wav` | 게임을 계속합니다. |

### `task.complete` (작업 완료)

| 파일 | 대사 |
|------|------|
| `sounds/AdjutantResearchComplete_KR.wav` | 연구 완료. |
| `sounds/AdjutantUpgradeComplete_KR.wav` | 업그레이드 완료. |
| `sounds/AdjutantAddonComplete_KR.wav` | 부속 건물 완성. |
| `sounds/AdjutantCommandCenterUpgradeComplete_KR.wav` | 사령부 업그레이드 완료. |
| `sounds/AdjutantSalvageComplete_KR.wav` | 회수 작업 완료. |
| `sounds/AdjutantThorRepairComplete_KR.wav` | 토르 수리 완료. |
| `sounds/AdjutantNuclearMissileReady_KR.wav` | 핵미사일이 준비되었습니다. |

### `task.error` (오류)

| 파일 | 대사 |
|------|------|
| `sounds/AdjutantConstructionInterrupted_KR.wav` | 건설이 중단되었습니다. |
| `sounds/AdjutantCantBuildThere_KR.wav` | 건설할 수 없는 지역입니다. |
| `sounds/AdjutantBaseUnderAttack_KR.wav` | 기지가 공격받고 있습니다. |
| `sounds/AdjutantForcesUnderAttack_KR.wav` | 아군이 공격받고 있습니다. |

### `input.required` (입력 대기)

| 파일 | 대사 |
|------|------|
| `sounds/AdjutantGamePaused_KR.wav` | 게임을 일시 정지합니다. |
| `sounds/AdjutantNuclearLaunchDetected_KR.wav` | 핵 공격이 감지되었습니다. |
| `sounds/AdjutantScvUnderAttack_KR.wav` | 건설로봇이 공격받고 있습니다. |
| `sounds/AdjutantAllyUnderAttack_KR.wav` | 동맹이 공격받고 있습니다. |

### `resource.limit` (한도 도달)

| 파일 | 대사 |
|------|------|
| `sounds/AdjutantNotEnoughMinerals_KR.wav` | 광물이 부족합니다. |
| `sounds/AdjutantNotEnoughGas_KR.wav` | 베스핀 가스가 부족합니다. |
| `sounds/AdjutantNotEnoughSupply_KR.wav` | 보급고가 부족합니다. |
| `sounds/AdjutantNotEnoughEnergy_KR.wav` | 에너지가 부족합니다. |
| `sounds/AdjutantMineralFieldDepleted_KR.wav` | 광맥이 고갈되었습니다. |
| `sounds/AdjutantGeyserDepleted_KR.wav` | 베스핀 간헐천이 고갈되었습니다. |

### `user.spam` (연타)

| 파일 | 대사 |
|------|------|
| `sounds/AdjutantCantLandNow_KR.wav` | 지금은 착륙할 수 없습니다. |
| `sounds/AdjutantCantLandThere_KR.wav` | 그곳에는 착륙할 수 없습니다. |
| `sounds/AdjutantMustBuildOnGeyser_KR.wav` | 베스핀 간헐천에 건설해야 합니다. |
| `sounds/AdjutantAllyBaseUnderAttack_KR.wav` | 동맹 기지가 공격받고 있습니다. |

## 출처

StarCraft II 음성입니다. 클립은 자료 인사이드 님의 [[스타크래프트2][한국어 대사] 테란 유닛│테란 부관사](https://www.youtube.com/watch?v=6cd_gI3fKSU) 영상에서 대사 단위로 잘라 정리했습니다.

## 라이선스

CC-BY-NC-4.0. 음성의 저작권은 Blizzard Entertainment에 있으며, 비상업적 팬 용도로만 배포합니다.
