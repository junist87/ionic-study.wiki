# Provider
> 정의 : 앱 전체에서 접근 가능한 싱글톤 기반 객체  

## 1. 생성

> Ionic project 위치에서 다음 커맨드 실행
~~~
ionic g provider [provider Name]
~~~


## 2. app.modules.ts 에 등록
> 생선된 provider를 앱에 등록한다.
~~~
<생략>
providers: {
    StatusBar,
    SplashScreen,
    [provider Name] <- 등록
}
<생략>
~~~

## 3. 사용하기
> 모든 모듈의 constructor 에서 선언하여 불러올수 있다.
~~~
constructor (private provider: Provider ) { }
~~~

