이번에 Google 정책 상 PlayStore 업데이트/신규 등록을 위해서
기존 프로젝트나 과거 프로젝트에 대하여
targetSDK 33 업데이트를 많이 진행하고있다.

해당 과정에서 발생하였던 이슈?에 대해 기록해두려한다.

### 1. 푸시 동의 권한

```kotlin
    <!-- 알림 권한 -->
    <uses-permission
        android:name="android.permission.POST_NOTIFICATIONS"
        android:minSdkVersion="33" />
```   
SDK33 타깃을 하는 앱이 OS13 이상에서 실행되는 경우
Manifest에 해당 uses-permission 작성을 한 후 
기존 권한 부여와 같이 런타임에 사용자에게 푸시 동의를 얻어야 한다.
(미만에서는 notification 생성 시 사용자에게 요청됨)

---

### 2. 미디이 읽기 권한

```kotlin
uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
```   

READ_EXTERNAL_STORAGE가 세분화 되었다.

보통 사용해왔던 App들에서 이미지를 가져오는 경우가 있는데,
아래 처럼 READ_MEDIA_IMAGES로 작성해야한다.   
```kotlin
    <uses-permission
        android:name="android.permission.READ_MEDIA_IMAGES"
        android:minSdkVersion="33" />
```   

OS13이 아닌 기존 OS와의 호환성을 고려하여,   
```kotlin
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32"/>   

    <uses-permission
        android:name="android.permission.READ_MEDIA_IMAGES"
        android:minSdkVersion="33" />
```   
min/max SDKVersion을 추가하여 적용해두자.

권한을 런타임에 사용자에게 요청할때도 사용자 기기의 SDK를 확인해
분할하여 권한을 요청해야한다.


 
### 3. 이미지 OPEN 이슈
targetSDK 33 업데이트가 직접적인 영향인지는 조사중이지만,   

기존에는
ContentProvider/ContentResolver/MediaStore를 사용하여
이미지를 Download/특정폴더/이미지파일.png
형대로 저장한 후, 저장이 완료되면 Intent를 통해 타앱에서 이미지를 열 수 있도록 처리하고있는데..

참 아이러니하게 해당 uri를 사용하면 가끔씩
해당 폴더내에 이전에 받았던 파일을 넘기는 경우가 발생한다.

때문에 해당 파일에 realPath를 찾아서 Intent로 넘기는 방식으로
이를 방지하고 있는데,

OS10 (API29) 에서만 이미지를 Intent를 통해서 외부 앱에 던졌을 때 
해당 이미지 파일이 열리지 않는 이슈가 있었다.
하여 아래와 같이 Q 일 경우에만 기존 resolver를 통해 전달받아 사용하던 uri를 intent에 담고
나머지 OS에서는 realpath를 보내도록 설계하였다.    
```kotlin
   if(Build.VERSION.SDK_INT == Build.VERSION_CODES.Q){
      intent.setDataAndType(imageUri, "image/*")
   }else{
      intent.setDataAndType(realFilePath, "image/*")
   }
```   

삼성의 대부분의 기기와 OS에서 테스트했지만 
OS8,9,11,12에서는 발생하지않고 OS10에서만 발생하였고..(이상하다 참..)
또한 OS10에서는 resolver로 받은 uri를 통한 이미지 열기 요청 시
과거 파일이 open되는 이슈가 발생하지 않는다..

아마, API29 부터 Scoped Storage 가 적용된게 뭔가 원인이지 않을까 하여
정확한 원인을 찾고 있다. 

(마음은 구글의 버그라고 생각하고 싶지만, 
현실은 내가 뭔가 놓치고 있을 거 라는걸 안다..)
