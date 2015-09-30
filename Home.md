Contents

[1. Android Threads](#user-content-1.-Android-Threads)
    1.1. UI, Binder, Background Thread
    1.2. Blocking UI Thread and ANR

2. MultiThreading
    2.1. Basic Usage
    2.2. Multithreading Considerations
    2.3. Thread Safety
    2.4. Task Execution Strategies
    2.5. MultiThreading on Android : UI Thread Only

3. Thread Communication in Java
    3.1. Pipes
    3.2. Shared Memory
    3.3. Blocking Queue

4. Thread Communication in Android
    4.1. Android Message handling Mechansim
    4.2. Message
    4.3. Looper
    4.4. Handler
    4.5. HandlerThread

5. Asynctask
    5.1. Overall
    5.2. Usage
    5.3. Pitfalls

6. Executor
    later...

7. IntentService
    later..

8. Loader
    later

9. Select MultiThreading Method
    Matrix?


---



안드로이드 애플리케이션을 개발하다 보면 비동기 작업이나 UI 반응을 위해 스레드를 사용할 일이 많이 생긴다. 안드로이드에서는 멀티스레딩을 위해 몇 가지 방법을 제공하고 있으며, API 문서만 읽고도 손쉽게 적용할 수 있게 되어 있으나 자세하게 정리하고자 이 글을 작성하였다.

### 1. Android Threads

안드로이드 애플리케이션이 시작되는 과정을 살펴보면, Linux Process를 만들고, 그 위에 Dalvik VM runtime을 띄워 Application Class의 Instance를 생성,