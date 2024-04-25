## 참고

---

[[표기법 - 스네이크 케이스, 파스칼 케이스, 카멜 케이스](https://velog.io/@leyuri/%ED%91%9C%EA%B8%B0%EB%B2%95-%EC%8A%A4%EB%84%A4%EC%9D%B4%ED%81%AC-%EC%BC%80%EC%9D%B4%EC%8A%A4-%ED%8C%8C%EC%8A%A4%EC%B9%BC-%EC%BC%80%EC%9D%B4%EC%8A%A4-%EC%B9%B4%EB%A9%9C-%EC%BC%80%EC%9D%B4%EC%8A%A4)](https://velog.io/@leyuri/표기법-스네이크-케이스-파스칼-케이스-카멜-케이스)

[[팀프로젝트 유니티 코드컨벤션](https://velog.io/@leems0416/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%9D%98-%EC%9C%A0%EB%8B%88%ED%8B%B0-%EC%BD%94%EB%93%9C%EC%BB%A8%EB%B2%A4%EC%85%98)](https://velog.io/@leems0416/프로젝트의-유니티-코드컨벤션)

- **스네이크 케이스(snake case)**
    
    ```csharp
    var snake_case;
    ```
    
    언더바(_) 가 들어 있는 표현 방식을 뱀처럼 생겼다고 하여 스네이크 케이스라고 한다.
    

- **파스칼 케이스(pascal case)**
    
    ```csharp
    var PascalCase;
    ```
    
    첫 글자와 중간 글자들이 대문자인 경우 파스칼 언어의 표기법과 유사하다고 하여 파스칼 케이스라고 한다.
    
- **카멜 케이스 (camel case)**
    
    ```csharp
    var camelCase;
    ```
    
    중간 글자들은 대문자로 시작하지만 첫 글자가 소문자인 경우에는 낙타와 모양이 비슷하다 하여 카멜 케이스라고 한다.
    

## 유니티 코드 컨벤션

---

- 멤버변수 이름

```c
// 글로벌 변수
int g_randomSeed;
// 클래스 멤버변수
int m_randomSeed;
// 클래스 static
static int s_randomSeed;
// 클래스 static 인스턴스
static public WorldManager instance;
```

- bool 변수 이름, 지역변수 이름

```c
bool isThirsty;
bool canMove;
bool hasPhone;
int randomSeed;
```

- 메소드 이름

```c
//Set -> 변수를 할당
private void SetPlayerHP(float _amount)
{
    hp = _amount;
}

//Get -> 값을 반환
private float GetPlayerHP()
{
    return hp;
}

//동사
private void IncreaseHp(){}

//특정 상태의 분사
priavte void OnDamaged(){}
```

- 매개변수 이름

```c
private void DrinkCoffee(Coffee _coffee)
{
    _coffee.SetEmpty();
}
```

- 클래스 이름

```c
//앞에서부터 대 분류
class PlayerInput{}
class MonsterProperty{}

//관리 클래스 - Manager 붙이기
class PlayerManager{}
class ShipManager{}

//상속시 부모 클래스 - Base 붙이기
class MonsterBase{}
class ToolBase{}
```

- if, for 괄호 형식

```c
// 한줄일 때 괄호 없음
if(true)
    return;

for(int i = 0; i < 100; i++)
    int a = i;

//두줄일 때 괄호를 if, for문 밑에서부터 시작
if(true)
{
    int a = 1;
    return;
}

for(int i = 0; i < 100; i++)
{
    int a = 3;
    a += i;
}
```

```
bool GetBool()
{
    return 조건문; //바로 리턴하도록
}
```

```c
#region PrivateVariables
#endregion

#region Protected Variables
#endregion

#region PublicVariables
#endregion

#region PrivateMethod
#endregion

#region ProtectedMethod
#endregion

#region PublicMethod
#endregion
```

```c
//enum 안에 있는 것들은 단어 단위 대문자
//enum 값들은 다음 줄에 한줄로 나열
enum PlayerState
{
    Idle, Dead, OnNomad, Connected
}
```

```c
//TODO<이름> - 할일 , 내용 - 날짜
//TODO<임현준> - 이따가 야근 해야함 - 20220728
```

## 하이어라키 컨벤션

---

- **UI**
    - UI 오브젝트
    - UIManager
- **LEVEL**
    - 캐릭터
    - 배경
    - 기타 게임 플레이에 필요한 오브젝트들
- **SYSTEM**
    - Light
    - 카메라
    - 이벤트 시스템
    - 게임 매니저, 서버 매니저 등 스크립트
- **ETC**
    - 기타

## Assets 컨벤션

---
![image](https://github.com/VeryBadChild/Client/assets/101979073/8ff1989b-3574-48d1-9589-7b5173110803)
- Asset Store