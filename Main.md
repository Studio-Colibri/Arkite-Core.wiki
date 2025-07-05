# 🧩 Arkite-Core 시스템 기획서 (v1.5 통합)

> 버전: v1.5  
> 작성일: 2025-07-05  
> 목적: 전투 시스템, 인챈트, 상태이상, 구조 설계를 통합하고 목적별로 정리한 개발 기반 문서

---

## 📦 1. 개요

Arkite-Core는 Arkite RPG 시스템의 전투 계산, 상태이상 처리, 스탯 연산을 담당하는 계산 중심 플러그인이다.  
외부 인챈트, 몬스터 정보, 플레이어 성장 수치 등을 받아 전투 중 실시간 수치 연산을 수행한다.

---

## ⚙️ 2. 주요 기능 요약

| 모듈 | 기능 설명 |
|------|-----------|
| CombatCalculator | 피해량, 방어, 크리티컬, 회피 등 전투 연산 |
| ModifierEngine | Enchants/상태이상/기타 효과 연산 적용 |
| StatusEffectEngine | 상태이상 확률, 지속 Tick 처리 |
| StatData/ExpData | 플레이어 스탯, 성장 수치 및 경험치 관리 |
| ExternalHooks | Enchants, MythicMobs, ItemsAdder 등 외부 연동 |
| DisplayManager | ArmorStand 명패 등 시각 출력 |
| Logging / Sync / Command | 로그, 저장, 명령어, 설정 등 유틸 구성 |

---

## 🧮 3. 전투 수식 및 스탯 공식

### 📊 기본 스탯 계산

| 항목 | 공식 | 예시 |
|------|-------|--------|
| MAX_HEALTH | 12.0 + VIT × 1.6 | VIT 5 → 20.0 |
| MAX_MANA | 12.0 + INT × 1.6 | INT 5 → 20.0 |
| MANA_REGEN | 1.0 + INT × 0.2 | INT 5 → 2.0/sec |
| CRIT_CHANCE | DEX × 0.4% | 5 → 2% |
| CRIT_DAMAGE | 1.5 + DEX × 0.005 | 5 → 1.525x |

### ⚔️ 피해 공식

```java
// 물리 피해
double damage = base - (DEF * 0.4);

// 마법 피해
damage = base * (1 - MAGIC_RESIST);

// 최종 피해 감소
damage *= (1 - DAMAGE_REDUCTION);

// 회피
if (Math.random() < EVADE_CHANCE) return 0;
```

---

## ✨ 4. Modifier 옵션별 적용 방식

### 📌 구조 요약

- 모든 옵션은 `Modifier` 또는 `TriggerableModifier`로 구성
- `ModifierEngine` 내에서 지속형/조건형으로 구분 적용됨

### 공격 관련

| 옵션 | 적용 위치 | 처리 방식 |
|------|------------|-----------|
| `ATTACK_DAMAGE`, `MAGIC_DAMAGE` | baseDamage 계산 | `+N` 가산 |
| `CRITICAL_CHANCE`, `CRITICAL_DAMAGE` | 크리티컬 판정/배율 | `+%`, `+배율` |
| `DAMAGE_TO_BOSS` | 최종 피해 단계 | `× (1 + %)` |
| `LIFESTEAL_CHANCE`, `MANASTEAL_CHANCE` | 후처리 단계 | 조건 발동 시 HP/MP 회복 |

### 방어 관련

| 옵션 | 적용 위치 | 처리 방식 |
|------|------------|-----------|
| `MAX_HEALTH`, `DAMAGE_REDUCTION` | 초기화 / 최종 피해 단계 | `+N`, `× (1 - %)` |
| `EVADE_CHANCE`, `STATUS_RESIST` | 회피 판정 / 상태저항 | `+%`, `×(1 - RESIST)` |
| `FIRE_RESISTANCE_CHANCE` | 피해 타입 분기 | 확률 무시 처리 |
| `THORNS_DAMAGE` | 피격 후처리 | 반사 피해 |
| `AUTO_HEAL_IF_LOW_HP` | 체력 조건 | 일정량 회복 부여 |

### 기타 트리거형

| 옵션 | 트리거 | 효과 |
|------|--------|------|
| `STUN_ON_CRIT` | 크리티컬 시 | 상태이상 부여 |
| `INSTANT_KILL_IF_LOW_HP` | 대상 HP 조건 | 확률 즉사 |
| `HEAL_OVER_TIME` | 상태 적용형 | 초당 회복 버프 |

---

## 🧪 5. 상태이상 시스템

### 적용 공식

```java
// 적용 확률 = baseChance × (1.0 - STATUS_RESISTANCE)
```

예: 50% × (1 - 0.3) = 35%

### 상태이상 목록

| 상태 | 효과 |
|------|------|
| `POISONED` | 1초마다 `10 + INT × 0.5` 피해 |
| `WITHERED` | 1초마다 `15 + INT × 0.8` 피해 |
| `SLOWED` | 이동속도 × 0.5 |
| `STUNNED` | 행동 불가 |
| `VULNERABLE` | 받는 피해 × 1.25 |
| `CONFUSED` | 방향 무작위 |
| `DISARMED` | 무기/스킬 봉인 |
| `BLINDED` | 시야 제한 |

---

## 🔁 6. 전투 처리 흐름

```plaintext
[이벤트 발생]
→ CombatEventContext 생성
→ CombatCalculator.calculateDamage 호출
  ├─ ModifierEngine.applyModifiers
  ├─ ModifierEngine.handleTriggeredModifiers
  ├─ StatusEffectEngine.tryApply
→ CombatResult 반환 및 처리
```

---

## 🧩 7. 주요 클래스 및 메서드 설계

### CombatCalculator

| 메서드 | 설명 |
|--------|------|
| calculateDamage() | 전투 피해 계산의 핵심 |
| applyDefense() | 방어력 공식 |
| applyCriticalCheck() | 크리티컬 적용 |
| applyFinalReduction() | 최종 피해 감소 |

### ModifierEngine

| 메서드 | 설명 |
|--------|------|
| applyModifiers() | 지속형 효과 반영 |
| handleTriggeredModifiers() | 트리거형 발동 체크 |

### StatusEffectEngine

| 메서드 | 설명 |
|--------|------|
| tryApply() | 상태이상 부여 |
| tick() | 지속 시간 관리 |

---

## 🧱 8. 디렉터리 구조 및 파일 책임

📌 기준: Arkite-Core v6 구조  
설명 생략 – 기존 문서의 디렉터리 스케치 부분 그대로 유지 (필요시 복사 추가 가능)

---

## 📌 9. 적용 예시 시나리오

```plaintext
[플레이어 A] 인챈트: LIFESTEAL_CHANCE (15%, +4 HP)
[몬스터 B] STATUS_RESISTANCE: 20%, STUN_ON_CRIT 인챈트 있음

A가 공격 시:
→ 데미지 계산 후
→ ModifierEngine: LIFESTEAL 발동 체크 → 15% 확률 → 성공 시 HP += 4
→ 크리티컬 성공 시: STUN_ON_CRIT → STUNNED 적용 확률: base × (1 - 0.2)
```

---

## ✅ 10. 최종 정리

- 본 문서는 Arkite-Core의 전투 구조, Modifier 로직, 상태이상 계산을 모두 구조화함
- 개발자 기준으로 실제 클래스/모듈별 동작과 흐름을 파악할 수 있도록 재정렬
- 다음 확장 항목: combat/, modifier/, status/ 각 모듈의 내부 서브클래스 설계