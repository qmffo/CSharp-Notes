# Unity 이벤트 버스 (Event Bus)

## 1. 이벤트 버스란?

**이벤트 버스(Event Bus)**는 객체 간의 직접적인 참조 없이 이벤트를 전달하고 수신할 수 있도록 중간에서 연결해 주는 구조이다.

객체가 서로를 직접 호출하는 대신 이벤트를 발행(Publish)하고 구독(Subscribe)하는 방식으로 동작한다.

```text
Player
  │
  │ 이벤트 발행
  ▼
Event Bus
  │
  ├── UI
  ├── Sound Manager
  └── Game Manager
```

---

## 2. 동작 방식

| 구분 | 역할 |
|---|---|
| Subscribe | 이벤트 구독 |
| Publish | 이벤트 발행 |
| Unsubscribe | 이벤트 구독 해제 |

- **구독자**: 특정 이벤트를 기다리는 객체
- **발행자**: 이벤트가 발생했을 때 알리는 객체
- **이벤트 버스**: 발행된 이벤트를 해당 구독자에게 전달

---

## 3. 기본 구현

C#의 `Action`과 `event`를 활용하여 간단한 이벤트 버스를 구현할 수 있다.

### EventBus.cs

```csharp
using System;

public static class EventBus
{
    public static event Action OnPlayerDamaged;

    public static void PublishPlayerDamaged()
    {
        OnPlayerDamaged?.Invoke();
    }

    public static void Subscribe(Action listener)
    {
        OnPlayerDamaged += listener;
    }

    public static void Unsubscribe(Action listener)
    {
        OnPlayerDamaged -= listener;
    }
}
```

### 이벤트 구독

```csharp
private void OnEnable()
{
    EventBus.Subscribe(HandlePlayerDamaged);
}

private void OnDisable()
{
    EventBus.Unsubscribe(HandlePlayerDamaged);
}

private void HandlePlayerDamaged()
{
    Debug.Log("플레이어 피격!");
}
```

### 이벤트 발행

```csharp
public void TakeDamage()
{
    EventBus.PublishPlayerDamaged();
}
```

플레이어가 피해를 입으면 이벤트 버스가 구독 중인 객체들에게 이벤트를 전달한다.

---

## 4. 매개변수가 있는 이벤트

`Action<T>`를 사용하면 이벤트와 함께 데이터를 전달할 수 있다.

```csharp
public static event Action<int> OnHealthChanged;

public static void PublishHealthChanged(int health)
{
    OnHealthChanged?.Invoke(health);
}
```

구독 및 발행:

```csharp
EventBus.OnHealthChanged += UpdateHealthUI;

// 체력이 50으로 변경되었을 때
EventBus.PublishHealthChanged(50);
```

---

## 5. 장점과 주의사항

| 장점 | 주의사항 |
|---|---|
| 객체 간 결합도 감소 | 이벤트 흐름 추적이 어려울 수 있음 |
| 여러 객체에 동시에 알림 가능 | 구독 해제를 잊으면 메모리 누수 가능 |
| 코드 확장 및 유지보수 용이 | 이벤트 중복 구독 주의 |
| 객체 간 의존성 감소 | 전역 이벤트 남용 주의 |

특히 Unity에서는 `OnEnable()`에서 구독했다면 `OnDisable()`에서 해제하는 습관이 중요하다.

---

## 핵심 요약

> **이벤트 버스는 객체 간 직접적인 참조 없이 이벤트를 발행하고 구독하여 서로 통신할 수 있도록 하는 중재 시스템이다.**

```text
Subscribe   → 이벤트 등록
Publish     → 이벤트 발행
Unsubscribe → 이벤트 해제
```

- `Action`: 이벤트에 연결할 메서드 정의
- `event`: 외부에서 임의로 호출하거나 덮어쓰지 못하도록 이벤트 관리
- `Invoke()`: 등록된 구독자들에게 이벤트 전달
- `OnEnable()` / `OnDisable()`: Unity 생명주기에 맞춘 구독 관리