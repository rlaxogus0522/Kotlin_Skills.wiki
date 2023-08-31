BaseLine Profile 이란?

[Android 런타임(ART)](https://source.android.com/devices/tech/dalvik)   
이 설치 중에 **중요한 경로**를 기계어 코드로 사전 컴파일하는 데 사용하는 **APK에 포함된 클래스 및 메서드 목록**입니다.   
BaseLine Profile은 **앱의 시작을 최적화하고, 버벅거림을 줄이고, 최종 사용자가 경험하는 성능을 개선**할 수 있도록 합니다.

![](https://velog.velcdn.com/images/rlaxogus0522/post/07052806-ee87-45f2-a9f6-9246dc3732e3/image.png)

![](https://velog.velcdn.com/images/rlaxogus0522/post/726aaafe-fd32-4635-ae75-b713e60ef777/image.png)


### 얼마나 개선되었는지 어떻게 알아?

Macrobenchmark ??

Android M(API 23) 이상을 실행하는 기기의 앱과 관련된 시작 및 런타임 성능 테스트를 직접 작성할 수 있습니다.

## Macrobenchmark 시작

1. 모듈 추가

![](https://velog.velcdn.com/images/rlaxogus0522/post/8f57c97f-88d9-49e7-a847-d054e015518a/image.png)


2. Benchmark 생성

![](https://velog.velcdn.com/images/rlaxogus0522/post/1bdaf690-60ff-4940-b528-06a8efc6a1b3/image.png)


3. 생성된 benchmark 모듈에 ExampleStartupBenchmark class에 내용 작성

```kotlin
@RunWith(AndroidJUnit4::class)
class ExampleStartupBenchmark{
@get:Rule
    val benchmarkRule = MacrobenchmarkRule()

@Test
fun startup()= benchmarkRule.measureRepeated(
				packageName = "co.mk.app", //패키지 네임
        metrics =listOf(StartupTimingMetric()), // 앱 부팅 완료 옵션
        iterations = 3, // 반복 횟수
        startupMode = StartupMode.COLD // 부팅 종류 cold, warm, hot
    ){
pressHome()
startActivityAndWait() // 앱이 로드되는 순간
device.wait(Until.hasObject(By.text("What are you interested in?")), 30_000) // 앱이 완전히 로드 된 후

//        val recycler = device.findObject(By.res("mypackage.myapp", "recycler_id"))
//        recycler.setGestureMargin(device.displayWidth / 5)
//
//        // Scroll down several times
//        for (i in 1..10) {
//            recycler.scroll(Direction.DOWN, 2f)
//            device.waitForIdle()
//        }
   }
}
```



<br><br>
💡 Test 실행 시 Json 파일로 확인도 가능하다.

![](https://velog.velcdn.com/images/rlaxogus0522/post/c3757cb1-5e63-4f10-b1fb-49bbb061a8e1/image.png)


## BaseLine Profile 생성 및 테스트

1. 난독화 되지 않도록 별도 proguard 작성

```kotlin
**<--build.gradle.kts-->**

create("benchmark"){
signingConfig = signingConfigs.getByName("debug")
matchingFallbacks +=listOf("release")
isDebuggable = false
    proguardFiles("baseline-profiles-rules.pro")
}
```

2. BaselineProfileGenerator 작성

```kotlin
@OptIn(ExperimentalBaselineProfilesApi::class)
@RunWith(AndroidJUnit4ClassRunner::class)
class BaselineProfileGenerator{

@get:Rule
    val rule = BaselineProfileRule()

@Test
    fun generate()= rule.collectBaselineProfile(
"co.mk.app",
){
	startActivityAndWait() // 앱이 로드되는 순간
	device.wait(Until.hasObject(By.text("What are you interested in?")), 30_000) // 앱이 완전히 로드 된 후
	}
}
```

3. 테스트를 위한 루팅 기기 셋팅

```kotlin
**<--benchmark/build.gradle.kts-->**

testOptions{
managedDevices{
devices{
create("pixel2Api31", ManagedVirtualDevice::class){
device = "Pixel 2"
                apiLevel = 31
                systemImageSource = "aosp"
						}
        }
    }
}
```

4. Terminal 을 통한 테스트 실행

```
💡 ./gradlew :benchmark:pixel2Api31BenchmarkAndroidTest -P android.testInstrumentationRunnerArguments.androidx.benchmark.enabledRules=BaselineProfile
```

5. 생성된 baseline-profile 파일을 app/main으로 복사   
![](https://velog.velcdn.com/images/rlaxogus0522/post/76279ea1-e19b-4855-94bc-a2ec8d64b2ec/image.png)

파일 이름을 baseline-prof로 변경.  

![](https://velog.velcdn.com/images/rlaxogus0522/post/f79260cb-ea9a-4055-aecf-624050a3ca86/image.png)


6. baseline-profile 파일로 인해 얼마나 성능이 개선되었는지 확인

```kotlin
@RunWith(AndroidJUnit4::class)
class ExampleStartupBenchmark{
@get:Rule
    val benchmarkRule = MacrobenchmarkRule()

@Test
    fun startupCompilationNone()= startup(CompilationMode.None())
// 완전한 AOT

@Test
    fun startupCompilationPartial()= startup(CompilationMode.Partial())
// 부분적인 AOT

fun startup(compilationMode: CompilationMode)= benchmarkRule.measureRepeated(
packageName = "co.mk.app",
        metrics =listOf(StartupTimingMetric()),
        iterations = 3,
        compilationMode = compilationMode,
        startupMode = StartupMode.COLD
    ){
pressHome()
startActivityAndWait()

device.wait(Until.hasObject(By.text("What are you interested in?")), 30_000)
		}
}
```
<br><br>

7. Run 결과 창을 통한 내용 확인   
![](https://velog.velcdn.com/images/rlaxogus0522/post/6e7a9f76-99ff-4a50-8873-10e008edc93b/image.png)
