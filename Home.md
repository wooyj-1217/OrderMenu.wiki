해당 Repository 및 Wiki는 스터디를 위함.

어떤 공부를 했는지 정리하고, 추가로 찾아볼 것이 있으면 추가하여 적을 예정.

## 20240508

**DTO, VO의 차이**
- DTO : 
  - Data Transfer Object, 데이터를 이동시키는데 쓰이는 객체
  - 값의 변화가 있는 것이 특징.
- VO
  - Value Object, 그 자체가 값이 되는 객체
  - 값의 변화가 없는 것이 특징.

**Value Class**
- 왜 쓰는가?

  class에 값을 감싸서 쓰는 것이 유용하긴 하지만, 추가 heap 할당으로 runtime overhead가 발생할 수도 있음.

  게다가 감싸진 타입이 primitive types(원시타입, call by value)일 경우에는 성능히트가 상당함. 

  왜냐면 primitive type은 runtime에 의해 크게 최적화 되는 반면에, wrappers는 특별한 처리를 받지 않음.

  이러한 이슈를 해결하기 위해 kotlin은 특별한 inline class를 제공함. 
  * 출처 : `https://kotlinlang.org/docs/inline-classes.html`

**Abstract(추상화), class, interface**
- class : 객체. 현실세계의 하나의 객체가 가지는 특징들을 function과 value로 나타내는 것
- Abstract : 추상화. 어떤 객체를 카테고리화 하여 공통적인 특징들을 function(행동), value(속성)로 나타내는 것을 의미.
- Interface : 어떤 객체를 카테고리화하여 공통적인 특징들을 function(행동)으로 나타내는 것을 의미. 행동의 집합.

**상속**
- 부모 클래스의 field와 method를 재사용 및 확장을 목적으로 가져옴.
- 장점 : 코드를 공통으로 관리하기 때문에 추가, 변경에 용이.

**선언형 / 명령형의 차이**
- 선언형 : What, "정의하다."
- 명령형 : How, "위임하다."

* 함수형 프로그래밍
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