## 비동기 병렬처리

비동기는 특정 로직의 실행이 끝날때까지 기다리지 않고 (Blocking 되지 않고) 계속 코드를 실행해 나가는 것이다.

<img width="342" alt="스크린샷 2022-01-27 23 26 23" src="https://user-images.githubusercontent.com/81368630/151378343-c436c165-eb16-430c-bc12-89a1c861205e.png">

비동기 처리는 멀티스레드를 통해서 할 수 있다.

자바에서는 Future Class를 통해서 비동기 처리를 할 수 있고 Java 8 버전 이후로는 CompletableFuture Class를 통해서 비동기 처리를 할 수 있게 되었다.



### CompletableFuture Class

**주요 메서드**

|Method| Parameter Type  |  Return | Description |
|--|--|--|--|
| runAsync | Runnable, (Option) Executor | CompletableFuture<Void>| Task를 받아서 실행하고 반환한다. |
| supplyAsync | Supplier<U>, (Option) Executor | CompletableFuture<U>| Lambda를 받아서 리턴타입(U)을 반환한다. |
| allOf | CompletableFuture<?> ...| CompletableFuture<Void>| CompletableFuture 리스트를 받아서 하나로 반환한다. |
| anyOf | CompletableFuture<?> ...| CompletableFuture<Void>| CompletableFuture 리스트를 받아서 하나로 반환한다. |

<br>

```java
Executor executor = Excutors.newFixedThreadPool(2);

CompletableFuture.runAsync(() -> { 
	try { 
		Thread.sleep(10L); 
		} catch (InterruptedException e) {
		 e.printStackTrace(); 
		}
	System.out.println(Thread.currentThread().getName() + ": hi"); 
}, executor);
```

```java
Executor executor = Excutors.newFixedThreadPool(2);

CompletableFuture.runAsync(() -> { 
	try { 
		Thread.sleep(10L); 
		} catch (InterruptedException e) {
		 e.printStackTrace(); 
		}
	return Thread.currentThread().getName() + ": hi"; 
}, executor);
```

<br>

allOf와 anyOf는 CompletableFuture들을 하나로 묶어주고 allOf는 모두 종료할 때까지, anyOf는 제일 먼저 종료된 하나를 반환한다.

<br>

[참고자료](https://huisam.tistory.com/entry/completableFuture)