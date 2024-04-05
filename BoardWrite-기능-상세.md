## 미리보기
| 게시물 작성 | Custom PhotoPicker View |
| --- | --- |
|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/84883277/0724e1bb-0e7a-4197-9d4a-38951caaca50" width="250" /></p> | <p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/84883277/ece9d98f-fd1b-46d2-802b-f3ab3eb28a92" width="250" /> </p> |
| - 제목, 내용 작성 시 게시 버튼 활성화<br/>- 업로드 후 작성된 글 보기 이동<br/>- 글 작성 후 게시판 이동 시, 작성된 글 최상단 노출<br/>- 게시글 작성 중, 이미지 영역 사라지는 애니메이션 적용하여 작성 영역 보장  | - 이전 선택된 이미지 상태 복원 기능* <br/>- 선택 이미지 개수 제한<br/>- 다중 선택 기능 |

## 코드 하이라이트
### [Custom PhotoPickerView](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/common/colorpicker/ImagePicker.kt)



### [PostWriteActivity.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/postwrite/PostWriteActivity.kt)

> 게시글 작성

```kotlin
private fun setupPostUploadButtonListener() {
    binding.btnPostUpload.setDebouncedOnClickListener {
        hideKeyboard()
        val title = binding.etTitle.text.toString()
        val content = binding.etContent.text.toString()
        viewModel.handleEvent(PostWriteEvent.UploadPost(title, content))
    }
}

```

> PhotoPicker 와 권한 처리

- Android 13 (TIRAMISU) 이상에서는 READ_MEDIA_IMAGES 권한이 필요합니다.

```kotlin
private fun setupAddImageButtonListener() {
    binding.btnAddImage.setOnClickListener {
        viewModel.handleEvent(PostWriteEvent.OpenPhotoPicker())
    }
}

private fun checkPermissionAndPickImage(uris: List<Uri>?) {
    when {
        ContextCompat.checkSelfPermission(this, Manifest.permission.READ_MEDIA_IMAGES) == PackageManager.PERMISSION_GRANTED -> {
            if (uris.isNullOrEmpty()) return
            showPhotoPicker(uris)
        }
        else -> {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
                permissionLauncher.launch(Manifest.permission.READ_MEDIA_IMAGES)
            }
        }
    }
}
```

> 키보드와 뷰 상호작용

- 키보드가 나타날 때 이미지 컨테이너의 가시성을 조정하여, 내용을 입력하는 동안에 편리하게 글을 작성할 수 있도록 합니다.

```kotlin
private fun setupKeyboardVisibilityListener() {
    val rootView = binding.root
    rootView.viewTreeObserver.addOnGlobalLayoutListener(object : ViewTreeObserver.OnGlobalLayoutListener {
        var previousHeightDiff: Int = 0
        override fun onGlobalLayout() {
            val rect = Rect()
            rootView.getWindowVisibleDisplayFrame(rect)
            val heightDiff = rootView.rootView.height - (rect.bottom - rect.top)
            val isKeyboardActive = heightDiff > 500
            if (heightDiff != previousHeightDiff) {
                adjustImageContainerVisibility(isKeyboardActive)
                previousHeightDiff = heightDiff
            }
        }
    })
}

private fun adjustImageContainerVisibility(isKeyboardActive: Boolean) {
    with(binding) {
        if (isKeyboardActive) {
            rvImageContainer.animate().translationY(rvImageContainer.height.toFloat()).setDuration(100)
                .withEndAction {
                    rvImageContainer.isVisible = false
                }
        } else {
            rvImageContainer.isVisible = true
            rvImageContainer.animate().translationY(0f).setDuration(100)
        }
    }
}

```
### [PostWriteViewModel.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/postwrite/PostWriteViewModel.kt)

> 사용자 로그인 상태 확인

``` kotlin
private fun checkLoginStatus() {
    viewModelScope.launch {
        getUserUserCase().fold(onSuccess = { user -> _user.value = user }, onFailure = { e ->
            Timber.d("로그인 실패, 예외: ${e.message}")
            _event.tryEmit(PostWriteEvent.ErrorEvent("유저 정보를 가져오는 데 실패했습니다."))
        })
    }
}
```

> 게시글 업로드

- 사용자가 제공한 제목과 내용으로 게시글을 업로드합니다.
- 업로드가 진행되는 동안 UI 상태를 업로드 중으로 변경합니다.

```kotlin
private fun uploadPost(title: String, content: String) {
    viewModelScope.launch {
        _uiState.update { it.copy(isUploading = true) }
        uploadPostUseCase(
            title = title, content = content, user = _user.value, imageUris = uiState.value.imageUris
        ).fold(onSuccess = { postId ->
            handleEvent(PostWriteEvent.PostUploadSuccess(postId))
            _uiState.update { it.copy(isUploading = false) }
        }, onFailure = { e ->
            Timber.d("게시물 업로드 실패, 예외: ${e.message}")
            _uiState.update { it.copy(isUploading = false) }
        })
    }
}
```

> 이미지 선택 및 제거 로직

- 사용자가 선택한 이미지를 추가하거나 제거할 때 상태를 업데이트합니다. 또 이를 바탕으로 View 를 업데이트 합니다.

```kotlin
fun handleEvent(event: PostWriteEvent) {
    when (event) {
        is PostWriteEvent.RemoveSelectedImage -> removeSelectedImage(event.imageUri)
        is PostWriteEvent.UpdateSelectedImages -> _uiState.update { it.copy(imageUris = event.imageUris) }
        ...
    }
}

private fun removeSelectedImage(imageUri: Uri) {
    _uiState.update { currentState ->
        val updatedList = currentState.imageUris.filterNot { it == imageUri }
        currentState.copy(imageUris = updatedList)
    }
}
```

> 게시글 업로드 버튼 상태 관리

- 제목과 내용이 모두 입력되었는지 확인하여 게시글 업로드 버튼의 활성화 상태를 결정합니다.

```kotlin
private fun updateSubmitButtonState() {
    _buttonUiState.update {
        _uiState.value.title.isNotBlank() && _uiState.value.content.isNotBlank()
    }
}
```

## 리팩토링 내역
#### 2024/03/27: 게시물 업로드 유즈케이스 예외 처리 방식 개선

문제: 사용자 정보 없음 시, 예외를 직접 던져 Result.failure 형태로 처리하지 않아, viewModel에서 예외 처리 불가
개선: 사용자 정보가 null일 때, Result.failure와 함께 적절한 예외(IllegalArgumentException) 반환으로 변경
결과: 예외 처리 로직이 Result 형태를 통해 일관되게 처리될 수 있게 개선

<details>
  <summary>이전 코드</summary>

``` kotlin
class UploadPostUseCase(
    private val postRepository: PostRepository
) {
    suspend operator fun invoke(
        title: String,
        content: String,
        user: User?,
        imageUris: List<Uri>
    ): Result<String> {
        user ?: throw Exception("Can't find user")

        val post = Post(
            postId = null,
            authorId = user.userId,
            authorName = user.nickName,
            authorProfileImageUrl = user.profileImage,
            title = title,
            content = content,
            imageUrls = imageUris.map { it.toString() },
            timestamp = Timestamp.now()
        )

        return postRepository.uploadPostWithImages(post, imageUris)
    }
}
```

</details>

<details>
  <summary>개선 코드</summary>

``` kotlin
class UploadPostUseCase(
    private val postRepository: PostRepository
) {
    suspend operator fun invoke(
        title: String,
        content: String,
        user: User?,
        imageUris: List<Uri>
    ): Result<String> {
        if(user == null) return Result.failure(IllegalArgumentException("User information is missing"))

        val post = Post(
            postId = null,
            authorId = user.userId,
            authorName = user.nickName,
            authorProfileImageUrl = user.profileImage,
            title = title,
            content = content,
            imageUrls = imageUris.map { it.toString() },
            timestamp = Timestamp.now()
        )

        return postRepository.uploadPostWithImages(post, imageUris)
    }
}
```

</details>

#### 2024/04/04: 로컬 이미지 경로 관리 방식 변경

문제: PostWriteViewModel에서 Uri 타입으로 로컬 이미지 경로를 관리 시 Android 의존성 문제 및 비효율성 발생.

개선 옵션
1. 모든 이미지 경로를 String으로 변환하여 관리

- 장점: Android 의존성 제거
- 단점: 초기 로드 시 Uri를 String으로 변환하는 비효율성

2. 이미지 경로는 Uri로, 선택된 이미지는 String으로 관리
  
- 장점: Android 의존성 제거. 변환 과정의 비효율성 최소화, 필요 시 Uri로 변환
- 단점: 두 가지 타입 관리 필요

선택된 개선방안: 옵션 2. 변환 과정의 비효율성 최소화 및 Android 의존성 저감을 위해

주요 개선 사항:
선택된 이미지 경로 String으로 관리로 변경
CustomPhotoPicker 에서 사진 상태 복원 시 Uri 변환
FireStorage 업로드 시, String 경로를 Uri로 변환하는 로직 추가

결과:
ViewModel 및 관련 데이터 모델에서 Android 의존성 제거, 효율성 향상 및 유지보수 용이성 개선.

<details>

<summary>이전 코드</summary>

```kotlin

import android.net.Uri

data class PostWriteImageUiState(
    val selectedImageUris: List<Uri> = emptyList(),
    val title: String = "",
    val content: String = "",
    val isUploading: Boolean = false,
) 

```

</details>

<details>

<summary>개선 코드</summary>

```kotlin
data class PostWriteImageUiState(
    val selectedImageUris: List<String> = emptyList(),
    val title: String = "",
    val content: String = "",
    val isUploading: Boolean = false,
) 

class ImagePicker(...){
    private fun restoreSelectedImagesState() {
        if (preSelectedImages.isEmpty()) {
            viewModel.loadImagesFromSource(requireContext())
        } else {
            viewModel.loadImagesFromSource(requireContext(), preSelectedImages.map { Uri.parse(it) })
        }
    }
}

class FireBaseStorageDataSourceImpl(
    private val storage: FirebaseStorage
) : FireBaseStorageDataSource {
    override suspend fun uploadPostImage(imageUri: String): Result<String> = withContext(IO) {
        runCatching {
            val timeStamp = SimpleDateFormat("yyyyMMdd_HHmmss", Locale.US).format(Date())
            val fileName = "IMG_${timeStamp}_${UUID.randomUUID()}.jpg"
            val imageRef = storage.reference.child("postImages/$fileName")
            val uploadTask = imageRef.putFile(Uri.parse(imageUri)).await()
            val imageUrl = uploadTask.metadata?.reference?.downloadUrl?.await()?.toString()
            imageUrl ?: throw Exception("Failed to get download URL")
        }
    }
}

```

</details>