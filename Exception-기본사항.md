# Exception 
<br/>

예외는 크게 두 가지로 나뉩니다. `checked exception`과 `unchecked exception`이 있습니다. [[오라클 공식문서](https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html)](https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html) 에서는 두가지 예외 사항에 대해서 어떻게 구분해서 써야할 지를 다음과 같이 말하고 있습니다.
<br/>

> 사용자가 예측이 가능하고, 예외 상황에서 빠져나올 수 있을 것으로 예상 되는 상황 => `checked exception`<br/>
> 사용자가 예측이 불가능하고, 예외 상황에서 빠져나올 방법이 없는 상황 => `unchecked exception`

<br/>

예를 들면, 사용자가 애플리케이션에서 허용되지 않은 파일을 올린 경우 -> `checked exception`을 발생하고,<br/>
개발자의 개발 실수에 의해 사용자가 파일을 3개만 올렸는데, 애플리케이션이 사용자가 올린 4번째 파일을 읽으려 시도한 경우 -> `unchecked exception`을 발생시키는 거죠.

<br/><br/>

![img](https://velog.velcdn.com/images/ssong94/post/0e51121e-44e1-4226-98ef-fe9716947679/image.webp)

위의 도표를 보면 JAVA는 `Throwable` 인터페이스 하에 `Exception`과 `Error`를 서브로 가지고 있습니다. `Error`는 프로그램 외적인 부분에서 발생하는 흔히 말하는 오류를 말하며, 메모리 같은 하드웨어적인 문제와 같이 개발자들이 처리할 수 없는 상황을 의미합니다. 개발자인 우리는 에러보다는 `Exception`에 신경을 써야 합니다. 우리가 만든 애플리케이션 안에서 생기는 문제 상황들이기 때문입니다.

<br/><br/>

`Exception`은 위에서 살펴본대로 **checked Exception**과 **unchecked Exception**으로 나누어집니다. <br/>
오라클에선 해당 예외를 나누는 기준은 "**클라이언트**가 해당 예외를 예상할 수 있고 해당 예외를 벗어나기 위해 할 수 있는 일이 있다면 => `checked Exception`, <br/>
아닐 경우 `unchecked Exception`"  

<br/><br/>

### 스프링이 예외를 처리하는 자세

스프링은 비즈니스적인 의미가 있는 예외상황에서만 `checked exception` 을 사용하고, 그외의 모든 복구 불가능한 순수한 예외의 경우는 `unchecked exception (i.e. RuntimeException)` 으로 포장 전달한다고 가정합니다.
<br/><br/>


### `Transaction Interceptor`의 예외 처리 방식

1) `RuntimeException` -> transaction ***rollback*** 
2) `checked exception`을 던지는 경우 일종의 비즈니스로직상 의미가 있는 리턴방식으로 인식하기에 -> ***commit***