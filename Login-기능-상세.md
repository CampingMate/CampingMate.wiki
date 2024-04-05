## 미리보기
|로그인 페이지|구글 로그인|카카오 로그인|
|---|---|---|
|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/111625704/4292f002-39e7-40a7-9263-9d091dc77475" /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/111625704/b15706dd-2696-4f17-a405-908bcc134041" height=296 width=144 /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/111625704/495e2ae6-3334-4cc1-a31a-0122886c42e2" height=296 width=144 /></p>|
| - 구글 간편 로그인 가능 <br/> - 카카오 간편 로그인 가능<br/> - 로그인하지않고둘러보기 를 통한 뒤로가기 가능|- Google Signln + FireBase Auth를 사용한 구글 간편 로그인 지원|- Kakao REST API를 활용한 카카오 간편 로그인 지원 <br/> - 카카오톡 어플이 있는 경우 어플을 통해 로그인 <br/>  - 카카오톡 어플이 없는 경우 웹을 통해 로그인

</br><br/>

## 레이아웃 상세
### [activity_login.xml](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/res/layout/activity_login.xml)
> 로딩 중에 LottieAnimation을 사용하여 로딩 중 표현
```xml
<androidx.constraintlayout.widget.ConstraintLayout
        android:id="@+id/cl_login_loading"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@color/brandColor"
        android:visibility="gone">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:fontFamily="@font/spoqahansansneo_regular"
            android:text="로그인 중 입니다"
            android:textColor="@color/white"
            android:textSize="20sp"
            app:layout_constraintEnd_toEndOf="@+id/loading_animation"
            app:layout_constraintStart_toStartOf="@+id/loading_animation"
            app:layout_constraintTop_toBottomOf="@+id/loading_animation" />

        <com.airbnb.lottie.LottieAnimationView
            android:id="@+id/loading_animation"
            android:layout_width="50dp"
            android:layout_height="50dp"
            android:visibility="visible"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            app:lottie_autoPlay="true"
            app:lottie_loop="true"
            app:lottie_rawRes="@raw/lottie_search_loading" />

    </androidx.constraintlayout.widget.ConstraintLayout>
```

<br/><br/>
## 코드 하이라이트
### [LoginActivity.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/login/LoginActivity.kt)
> 로그인 페이지에서 Glide를 통한 화면 메인 이미지 gif 삽입
```kotlin
Glide.with(binding.root)
            .asGif()
            .load(R.drawable.ic_brand_img_gif)
            .into(binding.ivLogin)
```

<br/>

> 구글 로그인 옵션 설정 및 구글 로그인 클라이언트 초기화
```kotlin
val googleSignInOptions = GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
    .requestIdToken(getString(R.string.google_web_client_id))
    .requestEmail()
    .build()
googleSighInClient = GoogleSignIn.getClient(this, googleSignInOptions)
```
> 구글 로그인 결과 처리를 위한 ActivityResultLauncher 초기화
```kotlin
googleLoginResult = registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->
    if (result.resultCode == Activity.RESULT_OK) {
        val data = result.data
        val task = GoogleSignIn.getSignedInAccountFromIntent(data)
        val account = task.getResult(ApiException::class.java)
        firebaseAuthWithGoogle(account.idToken)
    }
}
```

> 구글 + 파이어베이스 를 통한 로그인 인증
```kotlin
private fun firebaseAuthWithGoogle(idToken: String?) {
        val credential = GoogleAuthProvider.getCredential(idToken, null)
        //로그인 과정 비동기 진행 중 로딩 중 페이지 로드
        binding.clLoginLoading.visibility = View.VISIBLE
      
        //최초 로그인을 확인하기 위해 파이어스토어의 유저정보 확인
        val db = Firebase.firestore
        firebaseAuth.signInWithCredential(credential).addOnSuccessListener { result ->
            val documentRef = db.collection("users").document("Google${result.user?.uid}")
            //유저 정보에 저장되는 개인 정보에 대해 AES 암호화 진행
            val encryptedNickName = result.user?.displayName?.take(10)?.let { encrypt(it, AES_KEY) }
            val encryptedUserEmail = result.user?.email?.let { encrypt(it, AES_KEY) }
            val userModel = hashMapOf(
                "userId" to "Google${result.user?.uid}",
                "nickName" to encryptedNickName,
                "profileImage" to "${result.user?.photoUrl}",
                "userEmail" to encryptedUserEmail,
                "bookmarked" to null
            )
            documentRef.get().addOnCompleteListener { task ->
                if (task.isSuccessful) {
                    val documentSnapshot = task.result
                    //유저 정보에 존재하지 않는 최초 로그인 이라면 파이어스토어에 유저정보 업로드
                    if (!documentSnapshot.exists()) {
                        //스토리지 업로드 
                        profileImgUpload(Uri.parse(result.user?.photoUrl.toString()), "Google${result.user?.uid}")
                        //파이어스토어 업로드
                        documentRef.set(userModel)
                        Toast.makeText(this, "로그인 성공!", Toast.LENGTH_SHORT).show()
                    }
                }
                //이미 존재하는 유저에 대해 바로 로그인 진행
                Toast.makeText(this, "환영합니다.", Toast.LENGTH_SHORT).show()
                //로그인 유지 확인을 위해 로컬에 암호화 처리하여 유저고유값 저장
                EncryptedPrefs.saveMyId("Google${result.user?.uid}")
                //로그인 종료 전 로딩 화면도 종료
                binding.clLoginLoading.visibility = View.GONE
                finish()
            }
        }
            //firebaseAuth 연결 실패에 대한 예외 처리
            .addOnFailureListener {
                Timber.tag("GoogleLoginError").d(it.toString())
                binding.clLoginLoading.visibility = View.GONE
                finish()
            }
    }
```

<br/>

> 카카오 로그인 버튼 클릭 시 `isKakaoTalkLoginAvailable` 함수로 카카오톡 어플을 통해 로그인이 가능한지 확인
```kotlin
val kakao_login_button = binding.cvKakao
        kakao_login_button.setOnClickListener {
            if (LoginClient.instance.isKakaoTalkLoginAvailable(this)) {
                //카카오톡이 설치되어 있으면, 카카오톡로그인
                LoginClient.instance.loginWithKakaoTalk(this, callback = callback)
            } else {
                //설치되어 있지 않으면, 카카오 계정 로그인(웹)
                LoginClient.instance.loginWithKakaoAccount(this, callback = callback)
            }
        }
```      
  
> 카카오를 통한 로그인 callback함수
```kotlin
binding.clLoginLoading.visibility = View.VISIBLE
                val db = Firebase.firestore
                UserApiClient.instance.me { user, _ ->
                    val documentRef = db.collection("users").document("Kakao${user?.id}")
                    val encryptedNickName =
                        user?.kakaoAccount?.profile?.nickname?.take(10)
                            ?.let { encrypt(it, AES_KEY) }
                    val encryptedUserEmail = user?.kakaoAccount?.email?.let { encrypt(it, AES_KEY) }
                    val userModel = hashMapOf(
                        "userId" to "Kakao${user?.id}",
                        "nickName" to encryptedNickName,
                        "profileImage" to "${user?.kakaoAccount?.profile?.profileImageUrl}",
                        "userEmail" to encryptedUserEmail,
                        "bookmarked" to null
                    )
                    documentRef.get().addOnCompleteListener { task ->
                        if (task.isSuccessful) {
                            val documentSnapshot = task.result
                            if (!documentSnapshot.exists()) {
                                profileImgUpload(Uri.parse(user?.kakaoAccount?.profile?.profileImageUrl), "Kakao${user?.id}")
                                documentRef.set(userModel)
                                Toast.makeText(this, "로그인 성공!", Toast.LENGTH_SHORT).show()
                            }
                        }
                        Toast.makeText(this, "환영합니다.", Toast.LENGTH_SHORT).show()
                        EncryptedPrefs.saveMyId("Kakao${user?.id}")
                        binding.clLoginLoading.visibility = View.GONE
                        finish()
                    }
                }
  ```
  
<br/>

### [FirebaseUtils.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/utils/FirebaseUtils.kt)
> 스토리지 이미지 업로드
```kotlin
fun profileImgUpload(imageURI: Uri, userID: String) {
    val storage = Firebase.storage
    val storageRef = storage.getReference("profileImage")

    if (imageURI.toString().startsWith("http")) {
        GlobalScope.launch(Dispatchers.IO) {
            //인터넷URL의 경우 putStream사용.
            storageRef.child(userID).putStream(URL(imageURI.toString()).openStream())
        }
    } else {
        //로컬 파일 업로드 시 putFile 사용
        storageRef.child(userID).putFile(imageURI)
    }

}
```