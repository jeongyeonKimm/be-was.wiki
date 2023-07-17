# CompletableFuture 클래스

기존의 Future를 기반으로 외부에서 완료시킬 수 있음

CompletionStage 인터페이스도 구현하고 있는데 이는 작업들을 중첩시키거나 완료 후 콜백을 위해 추가됨

즉, 외부에서 작업을 완료시킬 수 있을 뿐만 아니라 콜백 등록 및 Future 조합 등이 가능해짐

### 비동기 작업 실행

- runAsync
- supplyAsync

### 작업 콜백

- thenApply
- thenAccept
- thenRun

### 작업 조합

- thenCompose
- thenCombine
- allOf
- anyOf

### 예외 처리

- exceptionally
- handle, handleAsync

[[[Java] CompletableFuture에 대한 이해 및 사용법](https://mangkyu.tistory.com/263)](https://mangkyu.tistory.com/263)