## Callable 인터페이스

기존 Runnable 인터페이스는 결과를 반환할 수 없다는 한계점을 가짐

이를 해결하기 위해 제네릭을 사용해 결과를 받을 수 있는 `Callable 인터페이스`가 추가됨

```java
@FunctionalInterface
public interface Callable<V> {
    V call() throws Exception;
}
```

## Future 인터페이스

Callable 인터페이스의 구현체인 작업(Task)은 가용 가능한 쓰레드가 없어서 실행이 미뤄질 수 있고, 작업 시간이 오래 걸릴 수 있음

미래에 완료된 Callable의 반환값을 구하기 위해 사용되는 것이 `Future 인터페이스`
Future는 비동기 작업을 가지고 있어 미래에 실행 결과를 얻도록 도와줌
비동기 작업의 현재 상태를 확인하고, 기다리며, 결과를 얻는 방법 등 제공

```java
public interface Future<V> {

    boolean cancel(boolean mayInterruptIfRunning);

    boolean isCancelled();

    boolean isDone();

    V get() throws InterruptedException, ExecutionException;

    V get(long timeout, TimeUnit unit)
        throws InterruptedException, ExecutionException, TimeoutException;
}
```

- get
    - 블로킹 방식으로 결과를 가져옴
    - 타임아웃 설정 가능
- isDone, isCancelled
    - isDone은 작업의 완료 여부, isCancelled는 작업의 취소 여부 반환
    - 완려 여부를 boolean으로 반환
- cancel
    - 작업을 취소시키며, 취소 여부를 boolean으로 반환
    - cancel 후에는 isDone()은 항상 true 반환
    - 파라미터로 true를 전달하면 쓰레드를 interrupt 시켜 InterruptException을 발생시키고 false를 전달하면 진행 중인 작업이 끝날 때까지 대기

## Executors, Executor, ExecutorService, ScheduledExecutorService

![스크린샷 2023-07-17 오전 11.29.00.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1c2d3c8d-b016-442c-8a6f-35bc22275970/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-07-17_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.29.00.png)

### Executor 인터페이스

- 쓰레드 풀(Thread Pool): 동시에 여러 요청을 처리해야 하는 경우에 매번 새로운 쓰레드를 만드는 것은 비효율적이기 때문에, 쓰레드를 미리 만들어두고 재사용하기 위한 풀
- 쓰레드 풀의 구현을 위한 인터페이스
- 등록된 작업(Runnable)을 실행하기 위한 인터페이스
- 작업 등록과 작업 실행 중에서 작업 실행만을 책임짐

### ExecutorService 인터페이스

- 작업(Runnable, Callable) 등록을 위한 인터페이스
- ExecutorService는 Executor를 상속받아 작업 등록 뿐만 아니라 실행을 위한 책임도 가짐
- 쓰레드 풀은 기본적으로 ExecutorService 인터페이스 구현
- 비동기 작업의 진행을 추적할 수 있도록 Future 반환
- 라이프사이클 관리를 위한 기능
    - shutdown
        - ExecutorService를 만들어 작업을 실행하면, shutdown이 호출되기 전까지 계속해서 다음 작업을 대기하므로 작업이 완료되었다면 반드시 shutdown 명시적으로 호출해주어야 함
    - shutdownNow
    - isShutdown
    - isTerminated
    - awaitTermination
- 비동기 작업을 위한 기능
    - submit
    - invokeAll
    - invokeAny

### ScheduledExecutorService 인터페이스

- ExecutorService를 상속받는 인터페이스
- 특정 시간 이후에 또는 주기적으로 작업을 실행시키는 메소드가 추가됨
- schedule
- scheduleAtFixedRate
- scheduleWithFixedDelay

### Executors

- 직접 쓰레드를 다루는 것이 번거로우므로, 이를 도와주는 팩토리 클래스
- 고수준(High-Level)의 동시성 프로그래밍 모델
- newFixedThreadPool
- newCachedThreadPool
- newScheduledThreaPool
- newSingleThreadExecutor, newSingleThreadScheduledExecutor
- 쓰레드의 개수 및 종류를 정할 수 있어 쓰레드 생성과 실행 및 관리가 매우 용이해짐

## Future의 단점 및 한계

Java5에 Future가 추가되면서 비동기 작업에 대한 결과값을 반환 받을 수 있게 됨

**<한계점>**

- 외부에서 완료시킬 수 없고, get의 타임아웃 설정으로만 완료 가능
- 블로킹 코드(get)을 통해서만 이후의 결과를 처리할 수 있음
- 여러 Future를 조합할 수 없음
- 여러 작업을 조합하거나 예외 처리할 수 없음

[[[Java] Callable, Future 및 Executors, Executor, ExecutorService, ScheduledExecutorService에 대한 이해 및 사용법](https://mangkyu.tistory.com/259)](https://mangkyu.tistory.com/259)Callable, Future, Executors, Executor, ExecutorService, ScheduledExecutorServ