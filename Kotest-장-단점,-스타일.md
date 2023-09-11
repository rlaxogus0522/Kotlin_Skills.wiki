
# Kotest 란?

- 코틀린을 위한 오픈 소스 테스트 프레임워크이다.
- multi-plaform test framework로 Test-framework, Assertions Library, Property Testing을 독립적으로 사용할 수 있다.

## Kotest의 장점

```kotlin
class UnitTest : BehaviorSpec({
    given("100점 만점 기준") {
        val totalMarkers = 100
        When ("학생의 점수 = ") {
            and("90점 이상이라면") {
                val obtainedMarks = 92
                then("등급은 A") {
                    getGrade(obtainedMarks, totalMarkers) shouldBe "A"
                }
            }
            and("80점 이상 90점 미만이라면") {
                val obtainedMarks = 88
                then("등급은 B") {
                    getGrade(obtainedMarks, totalMarkers) shouldBe "B"
                }
            }
            and("70점 이상 80점 미만이라면") {
                val obtainedMarks = 77
                then("등급은 C") {
                    getGrade(obtainedMarks, totalMarkers) shouldBe "C"
                }
            }
            and("60점 이상 70점 미만이라면") {
                val obtainedMarks = 66
                then("등급은 D") {
                    getGrade(obtainedMarks, totalMarkers) shouldBe "D"
                }
            }
            and("60점 미만이라면") {
                val obtainedMarks = 55
                then("등급은 F") {
                    getGrade(obtainedMarks, totalMarkers) shouldBe "F"
                }
            }
        }
    }
})

fun getGrade(obtainedMarks : Int, totalMarks : Int) : String {
    val percentage = getPercentage(obtainedMarks, totalMarks)
    return when{
        percentage >= 90 -> "A"
        percentage in 80..89 -> "B"
        percentage in 70..79 -> "C"
        percentage in 60..69 -> "D"
        else -> "F"
    }
}

private fun getPercentage(obtainedMarks: Int, totalMarks: Int) : Int {
    return (obtainedMarks / totalMarks.toFloat() * 100).roundToInt()
}
```

- 여러 TestStyle을 사용하여 가독성을 개선할 수 있고 중복을 줄일 수 있다.
- DSL 을 활용해서 더 가독성 높은 테스트를 작성할 수 있다.
- 모든 테스트에 대해 호출수, 병렬 처리, 시간제한, 테스트 그룹화, 조건부 비활성 등의 미세 조정 테스트 가능
- Kotest 를 사용하면 빠트린 테스트 코드를 찾기 쉽고 테스트 코드를 관리할 때 스코프 범위만 신경쓰면 된다.
- 코틀린을 사용하더라도 JUnit, AssertJ, Mockito 등을 사용할 수 있다.
- Kotest, MockK는 Kotlin DSL을 활용하여 코틀린 스타일로 코드를 작성할 수 있다.
- 테스트 수명주기에 맞는 다양한 콜백을 제공

## **Kotest의 단점**

- Mockk를 사용할 경우 속도가 많이 느려진다.
    - [Mocking and Kotest](https://kotest.io/docs/framework/integrations/mocking.html)
- 팀의 코틀린 숙련도와 상황을 고려해야 한다.

## **Kotest의 10가지 스타일**

| https://kotest.io/docs/framework/testing-styles.html#fun-spec | ScalaTest |
| --- | --- |
| https://kotest.io/docs/framework/testing-styles.html#describe-spec | Javascript frameworks a nd RSpec |
| https://kotest.io/docs/framework/testing-styles.html#should-spec | A Kotest original |
| https://kotest.io/docs/framework/testing-styles.html#string-spec | A Kotest original |
| https://kotest.io/docs/framework/testing-styles.html#behavior-spec | BDD frameworks |
| https://kotest.io/docs/framework/testing-styles.html#free-spec | ScalaTest |
| https://kotest.io/docs/framework/testing-styles.html#word-spec | ScalaTest |
| https://kotest.io/docs/framework/testing-styles.html#feature-spec | Cucumber |
| https://kotest.io/docs/framework/testing-styles.html#expect-spec | A Kotest original |
| https://kotest.io/docs/framework/testing-styles.html#annotation-spec | JUnit |

1. **Fun Spec**

```kotlin
class TestCase1 : FunSpec({
    test("String length should return the length of the string") {
        "sammy".length shouldBe 5
        "".length shouldBe 0
    }
})
```   
⌘ 문자열 인수로 호출된 함수를 호출한 다음 테스트 자체를 람다로 호출하여 테스트를 생성할 수 있다.   

1. **String Spec**

```kotlin
class TestCase2 : StringSpec({
    "strings.length should return size of string" {
        "hello".length shouldBe 5
    }
})
```   
⌘ 테스트 코드와 함께 문자열 다음에 람다 표현식을 작성   

1. **Should Spec**

```kotlin
class TestCase3 : ShouldSpec({
    should("return the length of the string") {
        "sammy".length shouldBe 5
        "".length shouldBe 0
    }
})
```    
⌘ test키워드 대신 should 키워드를 사용   

```kotlin
class TestCase3 : ShouldSpec({
    context("this outer block is enabled") {
        xshould("this test is disabled") {
            // test here
        }
    }
    xcontext("this block is disabled") {
        should("disabled by inheritance from the parent") {
            // test here
        }
    }
})
```   
⌘ xshould, xcontext 등을. 사용하여 테스트를 비활성화   


1. **Describe Spec**

```kotlin
class TestCase4 : DescribeSpec({
    describe("score") {
        it("start as zero") {
            // test here
        }
        describe("with a strike") {
            it("adds ten") {
                // test here
            }
            it("carries strike to the next frame") {
                // test here
            }
        }

        describe("for the opposite team") {
            it("Should negate one score") {
                // test here
            }
        }
    }
})
```   
⌘ describe / it 키워드를 사용한다. (Ruby, JS 스타일), 테스트는 하나 이상의 describe 블록에 중첩 필요   


```kotlin
class TestCase4 : DescribeSpec({
    describe("this outer block is enabled") {
        xit("this test is disabled") {
            // test here
        }
    }
    xdescribe("this block is disabled") {
        it("disabled by inheritance from the parent") {
            // test here
        }
    }
})
```   
⌘ xdescribe, xit을 사용하여 테스트를 비활성화   


1. **Behavior Spec**

```kotlin
class TestCase5 : BehaviorSpec({
    given("a broomstick") {
        `when`("I sit on it") {
            then("I should be able to fly") {
                // test code
            }
        }
        `when`("I throw it away") {
            then("it should come back") {
                // test code
            }
        }
    }
})
```   
⌘ BDD(Behavior Driven Development) 스타일의 테스트 작성방법 (given, when, then을 사용)
코틀린 예약어와 겹치므로 역 따옴표로 묶거나, Given, When, Then 으로 사용 가능   


```kotlin
class TestCase5 : BehaviorSpec({
    given("a broomstick") {
        and("a witch") {
            `when`("The witch sits on it") {
                and("she laughs hysterically") {
                    then("She should be able to fly") {
                        // test code
                    }
                }
            }
        }
    }
})
```   
⌘ and를 사용하여 given과 when에 depth를 추가   


```kotlin
class TestCase5 : BehaviorSpec({
    xgiven("this is disabled") {
        When("disabled by inheritance from the parent") {
            then("disabled by inheritance from its grandparent") {
                // disabled test
            }
        }
    }
    given("this is active") {
        When("this is active too") {
            xthen("this is disabled") {
               // disabled test
            }
        }
    }
})
```   
⌘ xgiven, xwhen, xthen을 사용하여 테스트를 비활성화   

1. **Word Spec**

```kotlin
class TestCase6 : WordSpec({
    "String.length" should {
        "return the length of the string" {
            "sammy".length shouldBe 5
            "".length shouldBe 0
        }
    }
})
```   
⌘ WordSpec은 context 문자열 뒤에 테스트를 키워드 should를 사용하여 테스트를 작성   


```kotlin
class TestCase6 : WordSpec({
    "Hello" When {
        "asked for length" should {
            "return 5" {
                "Hello".length shouldBe 5
            }
        }
        "appended to Bob" should {
            "return Hello Bob" {
                "Hello " + "Bob" shouldBe "Hello Bob"
            }
        }
    }
})
```   
⌘ 다른 수준의 중첩을 추가할 수 있는 When 키워드를 지원   


1. **Free Spec**

```kotlin
class TestCase7 : FreeSpec({
    "String.length" - {
        "should return the length of the string" {
            "sammy".length shouldBe 5
            "".length shouldBe 0
        }
    }
    "containers can be nested as deep as you want" - {
        "and so we nest another container" - {
            "yet another container" - {
                "finally a real test" {
                    1 + 1 shouldBe 2
                }
            }
        }
    }
})
```   
⌘ FreeSpec 키워드 - 를 사용하여 임의의. 깊이 수준을 중첩 가능   


1. **Feature Spec**

```kotlin
class TestCase8 : FeatureSpec({
    feature("the can of coke") {
        scenario("should be fizzy when I shake it") {
            // test here
        }
        scenario("and should be tasty") {
            // test here
        }
    }
})
```   
⌘ feature, scenario를 사용   

```kotlin
class TestCase8 : FeatureSpec({
    feature("this outer block is enabled") {
        xscenario("this test is disabled") {
            // test here
        }
    }
    xfeature("this block is disabled") {
        scenario("disabled by inheritance from the parent") {
            // test here
        }
    }
})
```   
⌘ xsceanario, xfeature를 사용하여 테스트를 비활성화   


1. **Expect Spec**

```kotlin
class TestCase9 : ExpectSpec({
    expect("my test") {
        // test here
    }
})
```   
⌘ FunSpec, ShouldSpec과 비슷하며, expect 키워드를 사용   


```kotlin
class TestCase9 : ExpectSpec({
    context("this outer block is enabled") {
        xexpect("this test is disabled") {
            // test here
        }
    }
    xcontext("this block is disabled") {
        expect("disabled by inheritance from the parent") {
            // test here
        }
    }
})
```   
⌘ xexpect, xcontext를 사용하여 테스트를 비활성화   


1. **Annotation Spec**

```kotlin
@BeforeAll / @BeforeClass
@BeforeEach / @Before
@AfterAll / @AfterClass
@AfterEach / @After
```   
⌘ JUnit에서 마이그레이션 하는 경우 AnnotationSpecJUnit을 사용 가능(Junit 4,5와 동일 주석을 사용)   
정의한 함수에 @Test 주석을 추가   
JUnit과 유사하게 테스트 이전과 테스트 이후 등에 무언가를 실행하기 위해 Annotation을 추가 가능   

```kotlin
class  AnnotationSpecExample : AnnotationSpec () { 

    @BeforeEach fun beforeTest () {
         println ( " 각 테스트 전 " ) 
    } 
    @Test fun test1 () {
         1 shouldBe 1 
    } 
    @Test fun test2 () {
         3 shouldBe 3 
    } 
}
```   
⌘ 테스트를 비활성화하려면 @Ignore를 사용   

## **조건부 테스트**   

1. **Config**   

```kotlin
"should do something".config(enabled = false) {
  ...
}
```   
⌘ config 매개변수의 enabled를 false로 설정하여 테스트 케이스를 비활성화

```kotlin
"should do something".config(enabled = IS_OS_LINUX) {
  ...
}
```   
⌘ SystemUtils.IS_OS_LINUX 등을 사용하여 리눅스 환경에서만 테스트를 실행   


```kotlin
val disableDangerOnWindows: EnabledIf = { !it.name.startsWith("danger") || IS_OS_LINUX }

"danger will robinson".config(enabledIf = disableDangerOnWindows) {
  // test here
}

"very safe will".config(enabledIf = disableDangerOnWindows) {
 // test here
}
```   
⌘ 값이 아닌 테스트를 기반으로 비활성화를. 사용하려면 enabledIf를 사용,   
ex) 리눅스 환경이거나, 테스트 이름에 "danger"가 들어가지 않는 테스트만 실행   

1. **Focus**

```kotlin
class FocusExample : StringSpec({
    "test 1" {
     // this will be skipped
    }

    "f:test 2" {
     // this will be executed
    }

    "test 3" {
     // this will be skipped
    }
})
```   
⌘ 최상위 레벨 테스트 이름 앞에 f:를 붙여주면 해당 테스트 및 해당 범위 내에 정의된 모든 하위 테스트들만 실행되고 나머지는 테스트들은 건너뛴다.   

1. **Bang**

```kotlin
class BangExample : StringSpec({

  "!test 1" {
    // this will be ignored
  }

  "test 2" {
    // this will run
  }

  "test 3" {
    // this will run too
  }
})
```   
⌘ Focus의 반대 기능으로 테스트 이름에 접두어! 를 붙인 테스트만 건너뛴다.   

1. **X-Method**

```kotlin
class XMethodsExample : DescribeSpec({

  xdescribe("this block and it's children are now disabled") {
    it("will not run") {
      // disabled test
    }
  }

})
```   
⌘ kotest의 spec들은 테스트 함수가 x로 시작하게 되면 테스트를 비활성화

1. **@Ignored**

```kotlin
@Ignored
class IgnoredSpec : FunSpec() {
  init {
    error("boom") // spec will not be created so this error will not happen
  }
}
```   
⌘ 모든 테스트를 비활성화하려면 @Ignored 어노테이션을 사용, Spec을 건너뛰고 인스턴스화 하지도 않음

1. **@EnabledIf**

```kotlin
class LinuxOnlyCondition : EnabledCondition() {
   override fun enabled(specKlass: KClass<out Spec>): Boolean =
      if (specKlass.simpleName?.contains("Linux") == true) IS_OS_LINUX else true
}
```   
⌘ @Ignored와 유사하게 Spec을 인스턴스 화해야 하는지 여부를 결정

```kotlin
@EnabledIf(LinuxOnlyCondition::class)
class MyLinuxTest1 : FunSpec() {
  ..
}

@EnabledIf(LinuxOnlyCondition::class)
class MyLinuxTest2 : DescribeSpec() {
  ..
}
```

### Style

matcher는 두 가지 스타일을 제공

확장 함수 스타일

```less
a.shouldStartWith("foo")
```

중위 함수 스타일

```
a should startWith("foo")
```