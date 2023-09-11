# MockWebServer ?

- 가짜의 웹서버를 뜻, 마치 실제 서버가 응답을 주는 것처럼 보이기에 테스트에 사용하기에 적합하다
- API 설계는 서버개발자와 클라이언트 개발자가 같이 하기에 미리 모델을 만들수는 있다.
- 모델이 준비는 되었는데 서버가 준비되지 않아서 Unit test를 할 수 없다면? 이럴 때 유용한 것이 OkHttp에서 제공하는 **[MockWebServer](https://github.com/square/okhttp/tree/master/mockwebserver)**이다.

## Dependencies

```kotlin
// build.gradle(:app)
dependencies {
    // 일부 생략
    testImplementation "com.squareup.okhttp3:mockwebserver:4.11.0"
}
```

## 적용해보기 !

<img width="532" alt="117" src="https://github.com/rlaxogus0522/Kotlin_Skills/assets/51358860/2bdba87a-70a0-4f9a-8a47-659e2849defd">     

1. 테스트 클래스를 만들고 beforeSpec과 afterSpec을 오버라이드   
2. MockWebServer를 사용할 것이기에 선언 후 beforeSpec에서 초기화(Mock 서버 초기화)   
3. 서버를 열었던 것처럼 테스트가 끝날 때 닫아주기 위한 shutdown   


<img width="777" alt="118" src="https://github.com/rlaxogus0522/Kotlin_Skills/assets/51358860/51e0337e-f2b8-4b4c-bca7-2b2d975c9dc8">   

서버는 준비되었으니 응답을 받을 HttpClient 모듈 생성   
완성된 Retrofit 모듈의 API 인터페이스를 받아서 인터페이스 구현체 작성


<img width="833" alt="119" src="https://github.com/rlaxogus0522/Kotlin_Skills/assets/51358860/8e57cdcf-dbdd-4d01-b996-7545b382ecd2">   

Mock 서버가 이 모의 응답을 받아서 준비하고 클라이언트에서 요청을 보내면 준비된 모의 응답을 출력   
마지막으로 test 메서드를 통해 반환된 TestObserver로 원하는 테스트를 수행



## 결과 !   
<img width="767" alt="120" src="https://github.com/rlaxogus0522/Kotlin_Skills/assets/51358860/d1a8428d-74bd-49e9-aff8-5c733f67fffa">

