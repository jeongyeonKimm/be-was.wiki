# 쓰레드(Thread)

![스크린샷 2023-07-17 오전 11.07.44.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f510b822-96a1-4528-95f6-a2fc94b4d416/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-07-17_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.07.44.png)

### 프로세스(process)

<aside>
💡 **프로세스(process)**
CPU에 의해 메모리에 올려져 실행 중인 프로그램
자신만의 메모리 공간을 포함한 독립적인 실행 환경 가짐
Java의 JVM은 주로 하나의 프로세스로 실행되며, 동시에 여러 작업을 수행하기 위해서 멀티 쓰레드 지원

</aside>

### 쓰레드(thread)

<aside>
💡 **쓰레드(thread)**
프로세스 안에서 실질적으로 작업을 실행하는 단위
Java에서는 JVM에 의해 관리됨
프로세스에는 적어도 한 개 이상의 쓰레드가 있으며, Main 쓰레드 하나로 시작해 쓰레드를 추가 생성하게 되면 멀티 쓰레드 환경이 됨
쓰레드들을 프로세스의 리소스를 공유하기 때문에 효율적이긴 하지만 잠재적인 문제점에 노출될 수 있음

</aside>

> 하나의 프로세서는 한번에 쓰레드 1개 실행
일정한 시간 간격으로 수행해야 하는 쓰레드 전환 시킴
쓰레드를 전환할 때는 운영체제의 스케줄러의 기준에 따라 순서가 정해짐
여러 쓰레드를 번갈아 처리하기 때문에 동시에 작업하는 듯한 효과 ⇒ 시분할 방식
운영체제의 커널 스레드(kernal thread)와 자바의 스레드는 일대일 매핑(Linux) ⇒ 자바의 스레드를 만들면 운영체제의 스레드 만들어짐
thread는 각자의 socket 가짐
> 

JDK 21부터 loom - fiber 적용됨 ⇒ thread보다 가벼움

---

> Thread는 start 실행 시 내부적으로 run 메소드가 실행됨
**<start 실행 과정>**
1. 스레드가 실행 가능한 지 검사
2. 스레드를 쓰레드 그룹에 추가
* 스레드 그룹: 서로 관련 있는 스레드를 하나의 그룹으로 묶어 다루기 위한 장치
3. 스레드를 JVM이 실행시킴
> 

```java
public class Sample extends Thread {
    int seq;

    public Sample(int seq) {
        this.seq = seq;
    }

    public void run() {
        System.out.println(this.seq + " thread start.");  // 스레드 시작
        try {
            Thread.sleep(1000);  // 1초 대기한다.
        } catch (Exception e) {
        }
        System.out.println(this.seq + " thread end.");  // 스레드 종료 
    }

    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {  // 총 10개의 스레드를 생성하여 실행한다.
            Thread t = new Sample(i);
            t.start();
        }
        System.out.println("main end.");  // main 메서드 종료
    }
}

/*
0 thread start.
4 thread start.
6 thread start.
2 thread start.
main end.
3 thread start.
7 thread start.
8 thread start.
1 thread start.
9 thread start.
5 thread start.
0 thread end.
4 thread end.
2 thread end.
6 thread end.
7 thread end.
3 thread end.
8 thread end.
9 thread end.
1 thread end.
5 thread end.
*/
// 스레드가 모두 실행되고 종료되기 전에 main이 종료 됨
```

### Join

스레드가 종료된 후 다음 로직을 수행해야 할 때는 반드시 `join 메소드`를 사용해야 함

```java
import java.util.ArrayList;

public class Sample extends Thread {
    int seq;
    public Sample(int seq) {
        this.seq = seq;
    }

    public void run() {
        System.out.println(this.seq+" thread start.");
        try {
            Thread.sleep(1000);
        }catch(Exception e) {
        }
        System.out.println(this.seq+" thread end.");
    }

    public static void main(String[] args) {
        ArrayList<Thread> threads = new ArrayList<>();
        for(int i=0; i<10; i++) {
            Thread t = new Sample(i);
            t.start();
            threads.add(t);
        }

        for(int i=0; i<threads.size(); i++) {
            Thread t = threads.get(i);
            try {
                t.join(); // t 쓰레드가 종료할 때까지 기다린다.
            }catch(Exception e) {
            }
        }
        System.out.println("main end.");
    }
}

/*
0 thread start.
5 thread start.
2 thread start.
6 thread start.
9 thread start.
1 thread start.
7 thread start.
3 thread start.
8 thread start.
4 thread start.
0 thread end.
5 thread end.
2 thread end.
9 thread end.
6 thread end.
1 thread end.
7 thread end.
4 thread end.
8 thread end.
3 thread end.
main end.
*/
```

### Runnable

보통 스레드 객체를 만들 때 Thread 클래스를 상속하여 만들기도 하지만 `Runnable 인터페이스`를 구현하는 방법을 주로 사용

⇒ 왜냐하면 Thread 클래스를 상속하면 다른 클래스는 상속할 수 없기 때문!

Runnable: functional interface(java 8 부터)

> Runnable 인터페이스는 run 메소드를 구현하도록 강제함
> 

사용자가 스레드 객체를 생성하고 실행 요청을 하더라도 스레드가 실행되는 것은 전적으로 JVM에 의한 스케줄러에 따름

```java
import java.util.ArrayList;

public class Sample implements Runnable {
    int seq;
    public Sample(int seq) {
        this.seq = seq;
    }

    public void run() {
        System.out.println(this.seq+" thread start.");
        try {
            Thread.sleep(1000);
        }catch(Exception e) {
        }
        System.out.println(this.seq+" thread end.");
    }

    public static void main(String[] args) {
        ArrayList<Thread> threads = new ArrayList<>();
        for(int i=0; i<10; i++) {
            Thread t = new Thread(new Sample(i));
            t.start();
            threads.add(t);
        }

        for(int i=0; i<threads.size(); i++) {
            Thread t = threads.get(i);
            try {
                t.join();
            }catch(Exception e) {
            }
        }
        System.out.println("main end.");
    }
}
```

[[Runnable (Java Platform SE 8 )](https://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html)](https://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html)

### 스레드 상태

![스크린샷 2023-07-17 오전 10.50.42.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a34bb514-0358-41e1-81c1-043b7df40de6/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-07-17_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_10.50.42.png)

- `New`
- `Runnable`
- `Waiting`
- `Timed Waiting`
- `Terminated`

### Thread와 Runnable의 단점 및 한계

- 지나치게 저수준의 API(쓰레드 생성)에 의존
- 값의 반환 불가능
- 매번 쓰레드 생성과 종료하는 오버헤드 발생
- 쓰레드들의 관리 어려움

### 멀티 스레드의 장점

- 프로세스는 독립적이기 때문에 작업 공간이 독립적이고, 프로세스끼리 자원 및 데이터 공유 어려움. 프로세스 간 데이터 전송이 필요한 경우 시간, 자원 소요 많음
- 프로세스 내 스레드는 서로 독립적이지 않아 작업 공간을 같이 사용하기 때문에 자원 및 데이터를 공유할 수 있음. 스레드 간 데이터 전송이 필요한 경우 시간, 자원 소요 적음
- 스레드는 프로세스처럼 작업을 동시에 처리할 수 있는 공통적인 특징이 있으면서, 프로세스보다 오버헤드 적음

### 멀티스레드 적용 조건

- `병행성(concurrency)`: 다수의 스레드 생성 방법 존재
- `동기화(synchronization)`: 작업이 방해받지 않고 각 스레드의 동기화 방법 존재
- `통신(communication)`: 서로 다른 스레드가 정보를 교환할 수 있는 방법 존재

[[[Java] Thread와 Runnable에 대한 이해 및 사용법](https://mangkyu.tistory.com/258)](https://mangkyu.tistory.com/258)