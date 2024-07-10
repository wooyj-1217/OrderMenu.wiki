# 5주차
## Data from..
1. Remote
- Cold Stream : Restful, Socket, GraphQL, GRPC
  * 내가 요청해야만 요청에 맞춰 응답이 온다.
- Hot Stream : FCM(Firebase, 3rd party lib)
  * 내가 요청하지 않아도 응답이 온다.
2. Local
* Database
  * Room
* Lite Database
  * Shared Preference (save file이 xml이냐)
     * encript shared preference (xml 암호화) => protobuf쓰는게 더 낫다
  * Data Store (Proto, Shared Preference)
* File
  * txt, bin, xml, json ... etc 
  * 너무 고용량일 때, 앱 켜자마자 DB에 초기화 시키는 경우.
* Memory
  * A 화면에 있던 데이터 메모리상에 올려놓은 다음 B 화면에서 가져다 쓴다던지.. 싱글톤 인스턴스 등등

### Data의 원천을 알아야 한다.
* 왜? 데이터가 바뀔 때 처리방식을 생각해야되기 때문.
* Remote -> Cold Stream이 대부분. 내가 요청한 것을 받아옴. 데이터를 전달받는다는 개념이 더 강하다.
* Local -> 어떻게 처리할 지 고민이 많아짐.

### 데이터를 처리하는 방법
* 데이터는 용량이 크든, 작든 절대 동기식으로 처리할 수 없다.
* 비동기식 처리방법(async) : Coroutine, RxJava, Thread - Message-Queue-Handler(자바 안드로이드 초창기 방식)

## Flow
* Room은 Flow 지원하고 있음, DataStore는 기본 데이터 전달방법이 Flow.
* 종류
  * State
  * Shared
* LiveData와의 차이
  * Flow : Kotlin 제공 / LiveData : Android 제공
  * 안드로이드 종속성이 있는 화면은 LiveData를 쓰는게 맞겠지만, Data를 다루는 영역에 있어서는 안드로이드와 연관되지 않는 것이 좋다.
  * Jetpack Compose 도입부터 쓰지않는다.
* 쓰는 이유? Data 변화 감지 때문
  * 기본적으로 수많은 언어들의 return 값은 1개
  * 만약 call은 한번인데, return 을 여러번 하고싶을 때 쓰는 것이 Flow.
* 데이터를 읽으면 메모리로 들어옴. 메모리에 있는 것은 바꿀 수 없다. 하지만 데이터를 읽어오는 흐름을 내가 가지고 있으면, 내가 요청할 때마다 그 흐름에서 실제로 가지고 올 수 있다.
* 그 흐름을 가지고 놀 수도 있다.
  * ex) take, drop, filter, asSequence
  * 들어오는 데이터 중 앞에 5개꺼만 가져와서 처리하려고 한다면, 기존에는 데이터가 다 들어올때까지 기다려야되지만 flow는 그저 들어온 데이터 5개만 바로 처리해버림.
* 데이터를 가지고 올 수 있는 방법을 미리 들고 있는 것.

## Remote
* Restful을 위한 라이브러리 : Okhttp3, Retrofit2
  * OkHttp3 : 네트워크 전체, 통신 담당
    * Timeout
    * Interceptor
  * Retrofit2 : 네트워크 통신을 쉽고 편하게 하기 위한 것, Type Safe
    * Converter : type safety, (Sring -> Gson, Moshi, KotlinXSer, Scala) -> Object
    * CallAdapter : Call을 내가 원하는 형태(특정한 타입)로 바꿔주는 것.
      * okhttp의 통신방식은 call을 통해서 하는데, 콜 자체의 리스너를 가지고 데이터 통신을 함
      * 콜을 queue 시키면 네트워크 안에서 queue가 돌아서 네트워크를 받아옴. 
        * call adapter를 통해 suspend call, suspend function으로 바꿔줌 => call adapter

# 6주차
## DI
* 목적? 코드 재사용

### Module?
* 공급받는 곳, 내가 무언가를 제공할 대상.
* @Provider -> 제공한다
* 어디에서? @Module에서

### InstalledIn
* 내가 그 모듈을 공급해 줄 범위를 결정
* 만약에 Install 하지 않으면 사용 불가. 공급이 되지 않았기 때문.
### InstalledIn에 들어갈 수 있는 Scope
* Service는 따로놓고 봐야된다. 나머지는 lifecycle 에 따라 생성되고 소멸된다.

### Dagger vs Hilt
* Dagger : Component 개념(모듈을 묶은 다리)
* Hilt : InstalledIn => 내가 그 모듈 안에 붙일거라는 개념
* Hilt 빌드 후에 코드를 보면 엔트리 레벨 및 팩토리 코드들이 있는데, Dagger는 이 코드를 개발자가 작성해주어야 함.

### SingletonComponent : Application 단에서 받는것 => 아무거나 다 공급받는다.
* Dagger 잘못 배운 사람들이 보통 다 어플리케이션에 낸 다음에 아무거나 공급받음..^_^(그거시 바로 나..)

### 라이브러리 vs 프레임워크 : 라이브러리 없이 개발 가능, 프레임워크는 개발 불가능.
* 라이브러리 : 
  * 꼭 있어야 하는건 아니지만 썼을 때 편한 것
  * Dependency를 가진다
* 프레임워크 : ex) 안드로이드 => 개발할 수 있는 방법들이나 툴 같은 것이 다 정해져 있음
* DI의 개념에 대한 설명
https://developer.android.com/training/dependency-injection?hl=ko&_gl=1*tqyi1*_up*MQ..*_ga*NDA3MjIxMzcyLjE3MTg3OTQ0MTc.*_ga_6HH9YJMN9M*MTcxODc5NDQxNy4xLjAuMTcxODc5NDQxNy4wLjAuMA..

### Module 에 쓰이는 object class 
* 왜 object인가? 
* 객체화를 하지 않고 다이렉트로 쓸 수 있다.
* class라면 000Module() 이런식으로 객체화해서 가져다 써야되는데 쓸 일이 없다. 

### @Binds, @Provides 차이
* Provides : 내가 만들 수 없는 것. ex) okhttp3 객체 만들 때 빌더패턴을 통해 okhttp 객체를 만들지 내가 직접 생성 불가능함.
* Binds : 내가 만드는 것. 팩토리패턴, 서드파티 라이브러리, 커스텀 클래스(생성자 고정)

### hilt 주입 시 같은 Type으로 구분
* 같은 타입이 여러개일 때 Qualitify , retension을 줌. 어노테이션 새로 생성.

## annotation에 들어가는 값은 string.xml 같은 파일에서 에서 가져올 수 없다.

## Build Config를 왜 막아 놓았을까? 
* 해킹이슈 (BuildConfig 파일의 debug 값을 true로 바꾸면 바로 해킹가능, 숨겨야함)
* xml로 된 주소관리는? => 해킹 잘 안됨. 매번 올라갈 때마다 메모리에서 새롭게 읽는다.
* 주소는 한번 공급되면 바뀌면 안되니까. SingletonComponent가 맞다!

## Log.d의 함정. 
* 메모리 해킹하면 그냥 뚫을 수 있다. log.d를 찍고있다면 무조건 찍지않는 방향으로 처리할 것.

## const val (file 내) vs class { companion object { val 00 }  }
* open close 원칙에 따라 접근하는걸 쉽게 해주면 안됨. 제한된 정보를 주는게 맞다. 아무데서나 쓸수잇는 것은 좋지 않다. 
* internal. companion object 쓸거면 그냥 object 키워드를 쓰자.

# 7주차
## API URL 쓸때 앞머리에 '/' 붙이고 붙이지 않고의 차이
* / 있을 때 : "baseUrl/a/b/c"
* / 없을 때 : "baseUrl/b/c" <- a가 날아감

## API URL을 Const val로 따로 빼놓을 필요가 있을까?
* 개발방법론 중에 하나로 변화될 것과 변화되지 않아야 될 것을 봐야함.
* API URL을 바꾼다고 쳤을 때, API URL을 입력하는 const val 파일까지 바꿔야 함. => 큰 이득이 있을까? X
* 오히려 const val로 바꾸지 않는게 나을수도 있다.

## Interceptor
* header에 정보를 넣음.
* 넣을 수 있는 정보
  * Log
  * Auth
    * 인증 값 보내기
    * 내 정보 보내기 : User-Agent, 디바이스 정보
* 안에 chain으로 구성되어 있음
  * chain에서 request를 가져와서 새롭게 build 해서 다시 그 chain의 process를 다시 실행시킴.
* **응답값, 요청값 모두를 가져올 수 있다.**
* Authenticator 대신 Interceptor로 token을 갱신할 수 있다.

## Thread Safety
* 상호 배제 원리. 누구 한명이 독점하고 있으면, 그 한명이 끝나고 나서 다른 사람이 와서 써야 함.
* Syncronized, Mutex => 동시접근을 막음.
* 네트워크에서 RunBlocking을 쓰는건 괜찮다. 네트워크 자체가 다 비동기, 백그라운드 스레드에서 돌아가기 때문에.

## OkHttp 객체를 여러개
* 하나만 쓸 것!
* OkHttp 자체의 Connection Pool이 있기 때문에 Okhttp가 한번에, 동시에 연결할 수 있는 네트워크 풀이 따로 있음.
* OkHttp 객체 1개당 64개의 연결을 할 수 있음.
* 64개가 적당량인데, 이를 여러개를 만들면 64 * n개가 되어 커넥션 관리가 되지않아서 터짐
* 버전 증가 되면서 오케스트라 내부에서 에러를 잡긴 했겠지만 좋지않다.
* https://square.github.io/okhttp/5.x/okhttp/okhttp3/-ok-http-client/index.html

`OkHttp performs best when you create a single OkHttpClient instance and reuse it for all of your HTTP calls. This is because each client holds its own connection pool and thread pools. Reusing connections and threads reduces latency and saves memory. Conversely, creating a client for each request wastes resources on idle pools.`

## Authenticator vs Interceptor?
* Authenticator => HttpLoggingInterceptor와 동일하게... Auth만 담당하는 Interceptor
* 모두 Interceptor에서 파생된 것.

## OkHttp, Retrofit
* Okhttp : 네트워크 통신. String 기반.
* Retrofit : 통신한 것을 가지고 json 양식, XML을 가지고 Object를 만듬. "Type Safety Library"
  * Converter : json, xml로 해석하는 것. 요즘은 xml은 거의 없음. kotlin serializer를 보통 많이 쓴다고 함. (코틀린 관련 라이브러리를 쓰는게 편하니까!)
  * Call Adapter : Suspend function을 만들어줌. response도 필요없이 데이터가 바로 날아옴.
    * 기존에는 코루틴 지원하지 않았지만, 지금은 Default Call Adapter가 지원해준다.
    * Response<*> : suspend function을 지원하지 않을때나 쓰던 것, 사실 Retrofit2 쓸 때 저렇게 잘 안씀.

### OkHttp의 Call
* 통신을 할 수 있는 것. request를 받아서 그것의 response를 생성.
* https://square.github.io/okhttp/features/calls/
* https://square.github.io/okhttp/recipes/
* 옛날 OkHttp3은 이런식으로 썼다 : https://digitalbourgeois.tistory.com/59
  * enqueue 하면 성공, 실패가 날아옴.
* 이 call 방식을 조금 더 좋게 짜놓은 것이 Retrofit2

### Call Adapter
* call만으로는 내가 원하는 리턴값이 안나온다. call을 내가 원하는 리턴값으로 바꿔주는 것을 Call Adapte라고 한다.
* 예전에는 RxJava로 call을 바꿔주곤 했다. 지금은 Coroutine.
* Retrofit이 기본적으로 가지고 있는 Call Adapter가 Kotlin을 지원하며, Coroutine으로 자동으로 변환해줌.
* Retrofit의 가장 큰 목적은 Type Safety. Response<*> 할꺼면... Retrofit을 왜 쓰는가..?
  * `A type-safe HTTP client for Android and Java`
  * https://square.github.io/retrofit/
* 예시 : https://github.com/skydoves/retrofit-adapters
* 핵심은 Call을 내가 원하는 대로 바꿀 수 있다.

## Retrofit의 단점
* 내가 요청했을 때 응답값이 없을 수 있는데 Retrofit이 지원하지 않음.
  * HTTP 204 No Content
* 이를 처리하는 방법은 데이터 클래스를 Void 또는 ResponseBody로 정의하거나, 커스텀 콜백을 이용하여 처리하는 것.
  * Custom CallBack 정의 => Call Adapter

## Call<Result<T>>
* clone : Call을 복사
* execute : 동기적 요청 처리, 주로 background thread, blocking I/O
* enqueue : 비동기적 요청 처리, 주로 main thread, non blocking I/O

## CallAdapter<Type, Call<Result<Type>>>
* responseType
* adapt
* CallAdapter.Factory() 상속받은 inner class
  * get
    * Reflection : 클래스, 파라미터, 메서드 이름을 가지고 코드를 짜는 것.
    * ParameterUpperBound : 안쪽 Type
      * Call<Result<Type>> => Call 다음에 Result, 마지막으로 Type 체크를 한다.

## CallAdapter로 ResultCall 변환 시 장점
* 체이닝이 가능하다
service

.getBreedList()

.onFailure {

  Timber.d("Failed to get dog list")

}.fold(

  onSuccess = { it },

  onFailure = { emptyList() },

)

## Data Layer
* Local, Remote => Data Source 영역
* 


