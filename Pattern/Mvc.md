# MVC 패턴 (Model-View-Controller)

## 1. MVC 패턴이란?

**MVC(Model-View-Controller)**는 프로그램의 역할을 세 가지 영역으로 분리하는 디자인 패턴이다.

각 영역의 책임을 분리하여 코드의 유지보수성과 재사용성을 높인다.

```text
MVC
 ├─ Model      : 데이터와 비즈니스 로직
 ├─ View       : 화면과 사용자 인터페이스
 └─ Controller : 사용자 입력 처리 및 흐름 제어
```

---

## 2. MVC의 구성 요소

### Model

데이터와 비즈니스 로직을 담당한다.

- 게임 데이터 관리
- 데이터 변경 및 계산
- 비즈니스 규칙 처리
- View에 필요한 데이터 제공

```csharp
public class PlayerModel
{
    public int Health { get; private set; } = 100;

    public void TakeDamage(int damage)
    {
        Health -= damage;
    }
}
```

### View

사용자에게 보여지는 화면을 담당한다.

- UI 출력
- 데이터 시각화
- 사용자에게 정보 전달
- Controller의 명령에 따라 화면 갱신

```csharp
public class PlayerView : MonoBehaviour
{
    public void UpdateHealth(int health)
    {
        Debug.Log($"현재 체력: {health}");
    }
}
```

### Controller

사용자의 입력을 처리하고 Model과 View 사이의 흐름을 제어한다.

- 사용자 입력 처리
- Model의 데이터 변경 요청
- View 갱신 요청
- 프로그램의 동작 흐름 제어

```csharp
public class PlayerController
{
    private PlayerModel model;
    private PlayerView view;

    public PlayerController(PlayerModel model, PlayerView view)
    {
        this.model = model;
        this.view = view;
    }

    public void TakeDamage(int damage)
    {
        model.TakeDamage(damage);
        view.UpdateHealth(model.Health);
    }
}
```

---

## 3. MVC 동작 흐름

사용자의 입력이 Controller로 전달되고, Controller가 Model을 변경한 뒤 View를 갱신하는 구조이다.

```text
사용자 입력
    ↓
Controller
    ↓
Model 데이터 변경
    ↓
Controller
    ↓
View 갱신
    ↓
화면 출력
```

예를 들어 플레이어가 피해를 입는다면 다음과 같이 동작한다.

1. Controller가 피격 입력 또는 요청을 받는다.
2. Model의 체력 데이터를 변경한다.
3. Controller가 변경된 데이터를 확인한다.
4. View가 새로운 체력을 화면에 표시한다.

---

## 4. MVC의 장단점

| 장점 | 단점 |
|---|---|
| 역할 분리로 유지보수 용이 | 구성 요소가 많아질 수 있음 |
| 코드 재사용성 향상 | Controller가 비대해질 수 있음 |
| 테스트하기 쉬운 구조 | 작은 프로젝트에는 복잡할 수 있음 |
| UI와 데이터 로직 분리 | 구성 요소 간 통신 구조 설계 필요 |

---

## 5. 핵심 요약

> **MVC는 Model, View, Controller로 역할을 분리하여 데이터와 화면, 입력 처리 로직을 독립적으로 관리하는 디자인 패턴이다.**

| 구성 요소 | 핵심 역할 |
|---|---|
| Model | 데이터 및 비즈니스 로직 |
| View | 화면 및 UI 출력 |
| Controller | 입력 처리 및 흐름 제어 |

**핵심 흐름**

```text
Input → Controller → Model → View
```