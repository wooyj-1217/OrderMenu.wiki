# 1주차
## DTO, VO의 차이
- DTO : 
  - Data Transfer Object, 데이터를 이동시키는데 쓰이는 객체
  - 값의 변화가 있는 것이 특징.
- VO
  - Value Object, 그 자체가 값이 되는 객체
  - 값의 변화가 없는 것이 특징.

## Value Class
- 왜 쓰는가?

  class에 값을 감싸서 쓰는 것이 유용하긴 하지만, 추가 heap 할당으로 runtime overhead가 발생할 수도 있음.

  게다가 감싸진 타입이 primitive types(원시타입, call by value)일 경우에는 성능히트가 상당함. 

  왜냐면 primitive type은 runtime에 의해 크게 최적화 되는 반면에, wrappers는 특별한 처리를 받지 않음.

  이러한 이슈를 해결하기 위해 kotlin은 특별한 inline class를 제공함. 
  * 출처 : `https://kotlinlang.org/docs/inline-classes.html`

## Abstract(추상화), class, interface
- class : 객체. 현실세계의 하나의 객체가 가지는 특징들을 function과 value로 나타내는 것
- Abstract : 추상화. 어떤 객체를 카테고리화 하여 공통적인 특징들을 function(행동), value(속성)로 나타내는 것을 의미.
- Interface : 어떤 객체를 카테고리화하여 공통적인 특징들을 function(행동)으로 나타내는 것을 의미. 행동의 집합.

## 상속
- 부모 클래스의 field와 method를 재사용 및 확장을 목적으로 가져옴.
- 장점 : 코드를 공통으로 관리하기 때문에 추가, 변경에 용이.

## 선언형 / 명령형의 차이
- 선언형 : What, "정의하다."
- 명령형 : How, "위임하다."

## 함수형 프로그래밍
  - g(f(x))
  - keyword functionName (parameter:Type1, parameter:Type2...) : return
  - return 값, parameter도 함수가 될 수 있다.

### 추가로 더 알아본 것들
**abstract class vs interface**
* 출처 : `https://medium.com/@aruncse2k20/abstract-classes-vs-interfaces-in-kotlin-which-one-should-you-choose-581d870f5e2c`
1. usage
  - abstract class : subclass들에 의해 커스터마이징 될 수 있는 공간들을 남기고, 공유된 행동(behavior)들을 포함한 공통적인 base class 제공하고 싶을 때 사용.
  - interface : 상속계층과 상관없이 여러 클래스들에 붙일 수 있는 제약에 대해 정의하고 싶을 때 사용.
2. constructor
  - abstract class : O. subclass를 위한 공통의 constructor logic을 정의내릴때 사용 가능.
  - interface : X
3. fields
  - abstract class : field(instance variables)를 가질 수 있음. private 포함.
  - interface : only constant(public static final field)
4. Method implementation
  - abstract class : implemented method, abstract method 제공 가능.
  - interface : abstract method만 가능.
5. multiple inheritance
  - abstract class : X
  - interface : O, 다중 상속에 관해서라면 abstract class에 비해 유연함.
6. default method
  - interface : java 8 이후부터 method 상속 제공.
  - abstract class : method 상속에 있어 더 유연함.
7. access modifiers
  - interface : public, abstract 만 가능
  - abstract class : 다양한 access modifier 사용 가능. private, protected 등등..!

# 2주차
## Gson을 쓰지않는 이유
- kotlin 언어에서 지원하는 기능들이 적용되지 않음.
- notNull 변수에 null값이 들어갈 수 있음. 
  - null check를 compile 진행 시 하지 않아 런타임에 오류 발생할 가능이 생김.
  - kotlin의 null safety 장점을 이용할 수 없음.
- 기본값이 적용되지 않음. ex) data class의 default value를 적용해도 convert 시 적용되지 않는 문제가 발생.
- Gson에 비해 serialize 속도가 빠름
-> 결론 : 기본적으로 kotlin으로 작성되어 있는 라이브러리나, kotlin에서 기본적으로 제공해주는 class 및 function을 사용하는 것이 좋다.

## Gradle : 빌드 툴
### setting.gradle.kts
  - pluginManagement : 플러그인을 가지고 오는 곳 정의
  - dependencyResolutionManagement : 디펜던시 가지고 오는 곳 정리
  - rootProject.name : 해당 프로젝트의 이름
  - include("프로젝트path") : 프로젝트의 모듈들 관리
### project gradle
  - project : 모듈들의 집합
    - "apply false" : 모듈에서 쓰는데 프로젝트에서는 아직 쓰지 않으니 준비는 해놓되 당장 않는다.
    - 모듈들에서 쓸 것들을 미리 플러그인으로 등록해놓음.
  - 플러그인 : 이미 만들어져 있는 라이브러리를 가져다가 쓰기 쉽게 설정해놓은  것.
### module gradle 
  - app gradle이라고도 함
  - 최상단에 플러그인 : 여기서 써줘야 app에서 library 적용가능.
  - 최근 compile option의 자바 버전은 VERSION_17.

## Ktlint
- 개발할 때 스타일을 맞춰주기 위함.
- 설정 시 빌드하기전에 lint 체크 가능.

## Jetpack compose
- 기존의 xml 코드 없이 kotlin 코드만 가지고 UI를 작성하게 해주는 것.
### Surface 
- layout이 아님, Style. Material 테마 적용 하에 배치를 할 수 있게 해주는 것.
- 실제로 Surface 코드를 보면 Theme, elevation, Box가 있는 layout 코드가 있다. 결론은 이 또한 layout이다.
### Modifier
- 수정자.
1) 기존 XML이 가지고 있던 속성값을 가지고 있음(높이, 너비, 마진, 그래픽, 텍스트 등등..)
2) DecoratorView : 현재 화면에 보이는 뷰, 공간(화면 뷰 사이즈를 만들어주는것, 시스템에 있는 navigation bar같은것도 다 저 안에 들어있음.)
  * compose 또한 기존 뷰를 그리는 방식과 유사하다.
    * inflater : xml코드를 번역해서 UI를 작성하는데 그 과정에서 뷰를 그리는 시작지점이 Measure(측정)
    * compose
      - composition : 화면이 그려진 크기값을 정해주어야 함.
      - recomposition : 화면을 재구성. 데이터 및 크기값이 바뀌는 경우에 발생.
### View Lifecycle
* Lifecycle
  - on Attached To Window
  - Measure
  - On Measure
  - Layout
  - On Layout
  - Dispatch To Draw
  - Draw
  - OnDraw
* 뷰가 잘못됐을 때 요청하는 두가지
  * invalidate() : onDraw() to dispatchToDraw(), 데이터가 깨졌을 때 요청
  * requestLayout() : onDraw() to measure(), 레이아웃 배치가 잘못 되었을 때 요청

## 매직 스트링/넘버
* 개발자 외에는 아무도 모르는 String, Number. 개발 시에 이렇게 코드를 구성하면 안됨. 의미없는 String, Number.
* 무조건 변수로 선언해야 한다.

## State
* State : 위젯을 포함한 모든 것
* Statleless / Stateful로 나눌 수 있다.
  * 기존 XML에서는 상태관리를 할 일이 거의 없었다.
  * Compose에서는 기본적으로 Stateless.
* Compose는 상태관리, 결합이 핵심.
  * 결합을 위해서는 상태가 어디에 의존되면 안됨.


# 3주차

## Navigation 문법
* Route String, Class를 던지는 형식이 있는데, Route String 방식을 쓸 것.
  * 딥링크 구성 시 Class 던지면 구성이 어려움.

## sealed class
* 닫혀있는 클래스.
  * 상속 받았을 때 when절에서 else문이 필요가 없음 -> 바이트 코드 번역단계에서 자동으로 생성해주는 것
* 같은 파일 안에서만 상속이 되는 특징이 있다.
  * 바이트 코드 단계에서 자동으로 생성해줄 때 여러군데에 상속관계가 있으면 예측할 수 없기 때문.
  * sealed class는 추상 클래스와 유사하다.
* 상태가 아니라면 interface를 썼겠지만, 상태이기 때문에 'class'를 써야한다.

### throw exception
* 내가 작성한 상태 외에 다른 상태일때는 당연히 앱을 죽여야 함.
* 앱 죽이는 것에 대해서 두려워 하지 말 것.

## UI State
* VO, DTO와 다르게 UI를 그리기 위한 용도로 쓰는 객체
  * UI용 Model.
  * 서버에서 필요하지 않는 값이지만 UI를 위해서는 필요한 값이 있거나, 서버에선 주지만 나에겐 필요없는 값들이 있다.
  * VO에서 필요없으면 다 버려야 함. 슬림한 데이터를 가지고 있는 형태가 제일 좋다.
* ViewModel에서 VO나 DTO를 UI State로 바꾸어 줌(비지니스 로직은 비지니스 로직이 들어갈 곳에 있어야 한다.)
* 상태만 보고 그려야 한다.
  * price 정보에 따라 color가 변하는 UI
    * 잘못된 케이스 -> UI에서 price 정보에 따라 컬러값을 분기처리함.
    * 잘된 케이스 -> UI에서 보고있는 uiState(color) 추가 및 값 셋팅 -> UI에서 uiState color 값을 적용
  * 나중에 수정할 때 uiState 파일 열어서 수정하면 됨. 유지보수가 간결해짐
  * UI를 수정하는데 여러 패키지 내 파일을 열어서 수정한다면 제대로 상태를 정의했는지 생각해볼 것. 설계의 문제일 수 있다.

## 잘 쓴 코드
* 기법을 써야하고, 무언가를 한방에 하는 것이 더 좋아보이지만 가독성도 챙겨야 함.
* 잘 못하는 사람들도 짤 수 있게 Step by Step으로 도와줘야 한다.

## Object
* 하나밖에 존재하지 않는 객체.
* 앱이 만들어지자마자 메모리상에 무조건 객체화가 됨.

## Data Object
* 문법이 변한 것.
* 일반 object와는 다르다는걸 구분지어주기 위해 앞에 붙이는것.

# 4주차
## Jetpack Compose Navigation 데이터 전달방법
모든 데이터는 기본적으로 SavedStateHandler로, bundle로 전달함.
1. Route(Args) : 기본 Type 외에는 Converter(Custom NavType) 필요
   * 왜 필요한가? Safety Argument, 타입 안정성 때문. 

     핸들러에서 아규먼트 가져올 때 타입을 안정적으로 넣고 뺄수 있게 하는게 기존 XML 방식에는 존재했는데, 컴포즈 방식에도 동일하게 넣고싶어서 만든 것.

2. Deep Link : 주소를 숨겨서 전달하는 방법(POST 방식)
3. Navigator extras : 별로 좋은 방식이 아님. 목적지를 정해서 데이터를 저장하지 않고 우리가 쓰고있는 그래프 흐름에서 이동하기때문에.
4. Bundle : Back stack Entry에서 찾아야됨. 정보는 단방향이어야 하는데 반대방향에서 찾아야되니 잘못된 것. 사이즈도 작기때문에 용량 크면 앱이 죽는다.
5. Shared ViewModel : 여러화면이 공유하는 공통의 viewModel 사용.

## 올바른 화면간 데이터 전달방식
* 데이터를 객체로 전달하는 것이 제일 좋지않은 방식. 
* 모델을 구분할 수 있는 구분자(id)가 있었다면 해결됐을 일. 객체에서 항상 제일 필요한 것은 구분자다.
* 객체 최상위 필드로 작성하자.

## 객체를 잘 만들어야 함
* DTO로 쓰일 객체와 해당 화면에서만 쓰이는 객체를 잘 분리해야됨
  * DTO로 전달 시 메뉴 리스트에 대한 정보는 id값만 가지고 있으면 됨
  * VO로 화면을 그릴 경우에도 UI용 model이 필요하다.
    * UI를 그릴 때 쓰이는 정보와 쓰이지 않는 정보가 있기 때문.

## 이벤트 관리용 Class
* 복잡한 UI일 경우 event가 수십개가 될 수도 있음.
* Event 관리용 Sealed Class를 만들어서 이벤트를 관리하기 용이하게 만들 수도 있음.

## UDF(단방향 데이터 흐름/Unidirectional Data Flow)
  <img width="40%" src="https://developer.android.com/static/topic/libraries/architecture/images/mad-arch-ui-udf-in-action.png?hl=ko"/>

* 단일방향으로만 이동함.

## Event/Effect
* 버튼에 클릭 리스너를 붙이지 않아도 이벤트는 발생함.
* 이벤트가 발생했을 때 기대하는 효과 => Effect
  * 꼭 눈에 보이지 않아도 됨.
  * Effect가 발생할 수도, 발생하지 않을 수도 있음.

### 이벤트의 시작지점

  <img src="https://private-user-images.githubusercontent.com/54796177/344840219-dccce765-9f0b-4411-9b8e-a981c52973b5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTk4ODE2NDMsIm5iZiI6MTcxOTg4MTM0MywicGF0aCI6Ii81NDc5NjE3Ny8zNDQ4NDAyMTktZGNjY2U3NjUtOWYwYi00NDExLTliOGUtYTk4MWM1Mjk3M2I1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MDIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzAyVDAwNDkwM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWNmYjFjY2NiMzc5NjI1ZWQ3ZTFjYjEwNTM4ODliZGJiMmFlNDBjMDFkOWUzNjY4MjY3MGZjMmJlNzliODdiNzMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.cDfEWH9uAJF0433GX4gF3NSIrjEbu21rN7xUFqBRl8g"/>


* UI : UI에서 시작된 이벤트
* ViewModel : 사용자가 가만히 있어도 이벤트가 발생하는 경우

### UI Event의 처리위치를 결정하는 방법

<img width="40%" src ="https://developer.android.com/static/topic/libraries/architecture/images/mad-arch-uievents-tree.png?hl=ko"/>

* event가 요구하는 곳이 어디냐에 따라
  * Business Logic : 해당 로직을 처리해줄 ViewModel 대리자가 담당
  * UI Behavior Logic : 해당 UI 담당하는 element State가 담당

### Side-Effect(부수 효과)
* https://developer.android.com/develop/ui/compose/side-effects?hl=ko
* https://developer.android.com/reference/android/media/effect/Effect
* Composable에는 Side-Effect가 없어야 함. 예측가능한 방식으로 실행되도록 해야한다.

## Flow
데이터 스트림
* https://developer.android.com/kotlin/flow/stateflow-and-sharedflow?hl=ko
* StateFlow : 하나의 값을 가지고 있음. 값 중복X
  * UI의 State는 보통 가장 최신의 값 1개만을 가지고 있기 때문에 StateFlow를 많이 쓴다.
* SharedFlow : 값의 덩어리를 들고있음. 여러개의 값이 들어갈 수도 있고 아닐수도 있음. 값 중복 가능.

# 5주차
## XML 영역에 남아있는 것
* String
* Manifest에 저장되어 있는 값

### String XML은 왜 남아있는가?
* String은 메모리상에 따로 저장됨.
  * val temp1 = "한글" / val temp2 = "한글" => 메모리상의 주소가 같다.
  * JVM은 문자열 리터럴을 저장하기 위해 "String Pool"이라는 특별한 메모리 영역을 사용하며, 동일한 리터럴 문자열은 메모리 낭비를 줄이기 위해 공유됨.
  * 그러나, 이 풀에 저장된 문자열도 메모리를 사용하며, 새로운 문자열 객체가 생성되면 메모리 사용량이 증가됨.
  * https://velog.io/@wodyd202/String-pool%EC%9D%B4%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80
* 타입 추론 되지 않음.
  * 메모리에 저장되는 정보이기 때문에 모름
* 변수에 ""을 사용하여 무언가를 담는 순간 메모리영역이 2배에서 3배를 잡아먹는다.
  * ""이 있다는 것 자체가 메모리 구조를 생각하지 않고 짠 것이 됨.
  * jvm 가상 머신상의 메모리가 돌아가는 방식 참고할 것.

### 메모리 영역 (low to high memory)
* Code
* Data
* Heap : 사용자의 동적 할당 / 런 타임에 크기 결정
* Stack : 지역변수, 매개변수 저장 영역 / 컴파일 타임에 크기 결정

## Compose Lifecycle
<img width="40%" src ="https://github.com/wooyj-1217/OrderMenu/assets/54796177/aab41457-d598-4476-a0ee-4e43fbc80e0d"/>
* https://developer.android.com/develop/ui/compose/lifecycle?hl=ko
* Compose도 **트리 구조**로 되어있다.
<img width="40%" src ="https://developer.android.com/static/develop/ui/compose/images/lifecycle-showerror.png?hl=ko"/>
* ReComposition: Compose가 다시 UI를 그릴 때 
  * 측정 -> 배치 -> 그림 (View Lifecycle과 동일)
  * 기존 XML의 그리는 방식과 크게 다르지 않다.

### Smart-Composination
* 트리를 비교하는 역할을 하는 것이 있다.
  * 트리 상위 데이터가 바뀌었는데, 트리 하위 데이터가 안바뀌었을 때 상위, 하위 다 그리느냐? 아니면 상위만 그리고 하위는 그리지 않느냐와 같은 판단을 함.
  * Recompose의 범위를 정해주는 것.
  * 위의 판단에 대한 결과값은 컴포즈 버전마다 다르다. Compose Compiler가 아직 정규화 덜됨.

### Recomposition Count
* Recomposition이 잘 발생하지 않게 하기위해 여러가지 기법을 쓰는 것.
* 하지만 Compose Compiler가 좋아지면 알아서 되는 것으로, 개발자가 관여할 것이 아님.
* 또한 Stateless Widget을 기본적으로 쓰면, 저 고민을 하지 않아도 된다.
* 한국에서는 해당 상태관리를 중요하게 생각하지만, 해외에서는 고민하지도 않음.
  * compose navigation with ktor, koin... (DroidCon)

### Composition?
* 결합해서 그려지는 단위

## CompositeLocalProvider
* 기존의 Theme(Material)와 같은 역할.
* xml을 더이상 쓰지않으려고 하는 것.
* 로컬에서만 공급되는 provider..?
* 내가 같이 그려지는 단위 내에서 전달되는 값
* CompositeLocalProvider 값이 바뀔 경우 처음부터 몽땅 다시 그림
  * 함부로 수정, 저장하지 말아야 한다.

## Navigation Host in Host
* 그래프 안에 그래프
* host 안에 또 다른 host를 넣어야 될 수도 있다.
* 하나의 NavHost로 관리하는 것이 편하다.
