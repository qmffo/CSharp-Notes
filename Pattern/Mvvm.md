# MVVM 패턴 (Model-View-ViewModel)

## 1. MVVM 패턴이란?

**MVVM(Model-View-ViewModel)**은 프로그램의 역할을 Model, View, ViewModel 세 영역으로 분리하는 디자인 패턴이다.

View와 Model 사이에 ViewModel을 두어 UI와 데이터 로직의 결합도를 낮춘다.

```text
MVVM
 ├─ Model      : 데이터와 비즈니스 로직
 ├─ View       : 화면과 사용자 인터페이스
 └─ ViewModel  : View에 필요한 데이터와 동작 관리
```

---

## 2. MVVM의 구성 요소

### Model

데이터와 비즈니스 로직을 담당한다.

- 게임 데이터 관리
- 데이터 변경 및 계산
- 비즈니스 규칙 처리
- 데이터 저장 및 불러오기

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
- 사용자 입력 전달
- ViewModel의 데이터를 화면에 반영
- 화면 표현 관리

```text
View
 ├─ 체력 표시
 ├─ 체력바 출력
 └─ 버튼 입력 전달
```

### ViewModel

View와 Model 사이에서 데이터를 연결하고 화면에 필요한 상태와 동작을 관리한다.

- Model의 데이터 가공
- View에 필요한 데이터 제공
- 사용자 입력에 따른 동작 처리
- 데이터 변경 알림 제공

```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;

public class PlayerViewModel : INotifyPropertyChanged
{
    private readonly PlayerModel model;

    public event PropertyChangedEventHandler PropertyChanged;

    public int Health => model.Health;

    public PlayerViewModel(PlayerModel model)
    {
        this.model = model;
    }

    public void TakeDamage(int damage)
    {
        model.TakeDamage(damage);
        OnPropertyChanged(nameof(Health));
    }

    private void OnPropertyChanged(
        [CallerMemberName] string propertyName = "")
    {
        PropertyChanged?.Invoke(
            this,
            new PropertyChangedEventArgs(propertyName));
    }
}
```

---

## 3. 데이터 바인딩 (Data Binding)

MVVM의 핵심 개념이다.

**데이터 바인딩**은 View와 ViewModel의 데이터를 연결하여 한쪽의 변경 사항을 다른 쪽에 반영하는 기능이다.

```text
View
  ↕ 데이터 바인딩
ViewModel
  ↕
Model
```

예를 들어 ViewModel의 `Health` 값이 변경되면 변경 알림을 통해 View가 새로운 체력 값을 표시할 수 있다.

※ 데이터 바인딩은 사용하는 UI 프레임워크에 따라 구현 방식이 다르다.

---

## 4. MVVM 동작 흐름

```text
사용자 입력
    ↓
View
    ↓
ViewModel
    ↓
Model 데이터 변경
    ↓
ViewModel 데이터 갱신 및 변경 알림
    ↓
View 화면 갱신
```

예를 들어 플레이어가 피해를 입는다면 다음과 같이 동작한다.

1. View에서 피격 관련 입력을 전달한다.
2. ViewModel이 입력을 처리한다.
3. Model의 체력 데이터를 변경한다.
4. ViewModel이 변경된 데이터를 반영하고 알림을 보낸다.
5. View가 새로운 체력을 화면에 표시한다.

---

## 5. MVVM의 장단점

| 장점 | 단점 |
|---|---|
| View와 Model의 결합도 감소 | 초기 구조 설계가 복잡함 |
| UI와 데이터 로직 분리 | ViewModel 코드가 비대해질 수 있음 |
| UI 테스트 및 유지보수 용이 | 데이터 바인딩 구현 필요 |
| ViewModel 재사용 가능 | 작은 프로젝트에는 과도한 구조일 수 있음 |

---

## 6. 핵심 요약

> **MVVM은 ViewModel을 통해 Model의 데이터와 View를 연결하며, 데이터 바인딩을 활용해 화면을 갱신하는 디자인 패턴이다.**

| 구성 요소 | 핵심 역할 |
|---|---|
| Model | 데이터 및 비즈니스 로직 |
| View | 화면 및 UI 출력 |
| ViewModel | 화면에 필요한 데이터와 동작 관리 |

**핵심 개념**

- ViewModel: View에 필요한 데이터와 동작 제공
- Data Binding: View와 ViewModel의 데이터 연결
- PropertyChanged: 데이터 변경 사실 알림