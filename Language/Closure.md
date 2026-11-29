# 클로저 (Closure)

> 함수가 선언된 바깥쪽의 지역 변수를 **캡처**하여, 그 변수를 계속 사용할 수 있게 하는 기능이다.

C#에서는 주로 **람다식**과 **익명 메서드**를 통해 만들어진다.

---

## 1. 기본 개념

지역 변수는 보통 메서드가 끝나면 사라진다. 하지만 람다식이 그 변수를 참조하면 메서드가 끝난 뒤에도 변수가 유지된다.

```csharp
Func<int> CreateCounter()
{
    int count = 0;
    return () => ++count;
}

Func<int> counter = CreateCounter();

Console.WriteLine(counter()); // 1
Console.WriteLine(counter()); // 2
Console.WriteLine(counter()); // 3
```

`CreateCounter()`가 종료된 뒤에도 `count`가 살아 있다.

```text
count 생성 → 람다식이 count 캡처 → 메서드 종료 → count 유지 → counter() 호출마다 증가
```

---

## 2. 값이 아니라 변수를 캡처한다

클로저는 값을 복사하지 않고 **변수 자체를 참조**한다. 캡처 이후의 변경도 반영되고, 클로저 안에서 바꾼 값은 바깥에도 반영된다.

```csharp
int number = 10;
Func<int> func = () => number;

number = 20;
Console.WriteLine(func()); // 20 (생성 시점의 10이 아님)
```

```csharp
int count = 0;
Action increase = () => count++;

increase();
increase();
Console.WriteLine(count); // 2 (클로저 안의 변경이 바깥에도 반영)
```

---

## 3. 클로저마다 상태가 독립적이다

`CreateCounter()`를 호출할 때마다 새로운 `count`가 만들어진다.

```csharp
Func<int> counter1 = CreateCounter();
Func<int> counter2 = CreateCounter();

Console.WriteLine(counter1()); // 1
Console.WriteLine(counter1()); // 2
Console.WriteLine(counter2()); // 1  ← counter1과 무관
Console.WriteLine(counter2()); // 2
```

---

## 4. 반복문에서 주의할 점

`for`의 반복 변수 `i`는 **반복 전체에서 하나**다. 모든 람다식이 같은 `i`를 캡처하므로, 실행 시점에는 루프가 끝난 뒤의 값을 읽는다.

```csharp
var actions = new List<Action>();

for (int i = 0; i < 3; i++)
    actions.Add(() => Console.WriteLine(i));

foreach (var action in actions)
    action(); // 3, 3, 3
```

반복마다 지역 변수에 복사해서 캡처하면 해결된다.

```csharp
for (int i = 0; i < 3; i++)
{
    int index = i; // 반복마다 새로 생성
    actions.Add(() => Console.WriteLine(index));
}
// 0, 1, 2
```

> `foreach`의 반복 변수는 C# 5부터 **반복마다 새로 만들어지므로** 이 문제가 생기지 않는다.

---

## 5. 람다식·익명 메서드와의 관계

클로저와 람다식은 같은 개념이 아니다. 람다식이 **외부 변수를 캡처할 때** 클로저가 만들어진다.

| 코드 | 외부 변수 | 클로저 |
|---|---|---|
| `x => x * 2` | 사용 안 함 | 아님 |
| `x => x * number` | `number` 캡처 | 형성됨 |

> 모든 람다식이 클로저인 것은 아니다.

익명 메서드도 같은 방식으로 외부 변수를 캡처한다.

```csharp
int number = 10;
Func<int> func = delegate { return number; };

number = 20;
Console.WriteLine(func()); // 20
```

---

## 6. 장점과 주의점

| 장점 | 주의점 |
|---|---|
| 메서드가 끝나도 상태 유지 | 캡처한 변수의 수명이 길어짐 (큰 객체는 메모리 부담) |
| 별도 클래스 없이 상태를 가진 함수 작성 | 캡처 이후 변수가 바뀌면 결과도 바뀜 |
| 상태를 외부에 노출하지 않음 (데이터 은닉) | 반복문에서 같은 변수를 공유할 수 있음 |
| 콜백, 이벤트, LINQ에서 유용 | 이벤트에 등록하면 메모리 누수 가능 |

---

## 요약

> **클로저는 함수가 외부 변수를 캡처해, 그 변수의 상태를 계속 사용할 수 있게 하는 기능이다.**

```text
클로저 = 함수 + 캡처된 외부 변수 (값이 아니라 변수 자체)
```

## 관련 문서

- [람다식](Lambda.md)
- [익명 메서드](Anonymous.md)
- [클로저 메모리 누수](Closure_leak.md)