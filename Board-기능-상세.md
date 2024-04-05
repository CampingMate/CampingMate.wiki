## 미리보기

| 게시물 검색 | 게시물 목록 보기 | 게시물 작성 이동 |
|---|---|---|
| <p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/84883277/20d44e4c-738e-4b15-aa9e-17fa06bc0bd5" width="250" height="550"/> </p> |  <p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/84883277/c736026d-1c49-401c-96cb-7db9a695d825" width="250" height="550"/></p> |<p align="center"> <img src="https://github.com/CampingMate/CampingMate/assets/84883277/657fe914-c09c-4cf4-8980-7ffd303c3dc1" width="250" height="550"/> </p>|
| - ElasticSearch에서 게시물 정보 가져오기<br/>- 로딩 중 애니메이션 | - 스와이프 새로고침 <br/>- Multitype Recycler ViewHolder 를 사용한 무한 스크롤(페이징)<br/>- Shimmer Effect | - 게시물 작성화면 이동(애니메이션 적용) |
## 코드 하이라이트
### [BoardFragment.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/board/BoardFragment.kt)
> 로그인 여부에 따른 리스너 분기
```kotlin
  private fun updateUiForLogin(user: User?) {
      if (user != null) {
          binding.fab.setOnClickListener {
              viewModel.handleEvent(BoardEvent.NavigateToPostWrite)
          }
      } else {
          binding.fab.setOnClickListener {
              SnackbarUtil.showSnackBar(binding.root)
          }
      }
  }
```

### [BoardViewModel.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/board/BoardViewModel.kt)

> 게시물 정보를 가져오기
```kotlin
private fun loadPosts(
      pageSize: Int = 10,
      refresh: Boolean = false,
      loadMore: Boolean = false,
      scrollToTop: Boolean = false
  ) {
      viewModelScope.launch {
          _uiState.update {
              it.copy(
                  isRefreshing = refresh,
                  isLoadingMore = loadMore,
                  shouldScrollToTop = scrollToTop
              )
          }

          getPostUseCase(
              pageSize = pageSize, shouldFetchFromFirst = refresh
          ).fold(onSuccess = { newPosts ->
              if (_uiState.value.isLoadingMore && newPosts.isEmpty()) _event.emit(BoardEvent.MakeToast("새로운 게시글이 더 이상 없어요."))
              _uiState.update { currentState ->
                  currentState.copy(
                      posts = if (refresh) newPosts else currentState.posts + newPosts,
                      isRefreshing = false,
                      isLoadingMore = false,
                      isInitialLoading = false,
                      isNothingToShow = false,
                      shouldScrollToTop = scrollToTop,
                  )
              }
          }, onFailure = { e ->
              Timber.e(e, "데이터 로딩 중 오류 발생")
              _event.emit(BoardEvent.MakeToast("데이터 로딩 중 오류가 발생했습니다."))
          })
      }
  }
```

> 뷰모델 이벤트 핸들링
```kotlin
fun handleEvent(event: BoardEvent) {
    when (event) {
        is BoardEvent.NavigateToPostWrite -> _event.tryEmit(BoardEvent.NavigateToPostWrite)
        is BoardEvent.MakeToast -> _event.tryEmit(BoardEvent.MakeToast(event.message))
        BoardEvent.RefreshPostsRequested -> refreshPosts()
        BoardEvent.LoadMorePostsRequested -> loadMorePosts()
        BoardEvent.RefreshPostsAndScrollToTopRequested -> refreshPostsAndScrollToTop()
    }
}
```

### [GetPostsUseCase.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/domain/usecase/GetUserUseCase.kt)
> 게시물 정보를 View에 필요한 형태로 가져오는 유즈케이스
```kotlin
class GetPostsUseCase(
    private val postRepository: PostRepository
) {
    suspend operator fun invoke(
        pageSize: Int,
        shouldFetchFromFirst: Boolean,
    ): Result<List<PostListItem.PostItem>> {
        return postRepository.getPosts(pageSize, shouldFetchFromFirst)
            .mapCatching { modelList -> modelList.toPostListItem() }
    }
}
```

### [FirestoreDataSourceImpl.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/data/remote/firestore/FirestoreDataSourceImpl.kt)
> firestore 에서 게시물 정보를 가져옴, 페이징 지원
```kotlin
class FirestoreDataSourceImpl(
    private val firestore: FirebaseFirestore
) : FirestoreDataSource {

    private var lastVisiblePostDoc: DocumentSnapshot? = null

    override suspend fun getPosts(pageSize: Int, shouldFetchFromFirst: Boolean): Result<List<PostDTO>> {
        return withContext(IO) {
            runCatching {
                val query = firestore.collection("posts").orderBy("timestamp", Query.Direction.DESCENDING)
                if (shouldFetchFromFirst) lastVisiblePostDoc = null
                val paginatedQuery = lastVisiblePostDoc?.let { query.startAfter(it) } ?: query
                val snapshot = paginatedQuery.limit(pageSize.toLong()).get().await()
                lastVisiblePostDoc = snapshot.documents.lastOrNull() ?: lastVisiblePostDoc
                val posts = snapshot.documents.mapNotNull { it.toObject(PostDTO::class.java) }
                posts
            }
        }
    }
```

### [ScreenUtils.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/utils/ScreenUtils.kt)
> 디바운싱 확장함수
```kotlin
fun View.setDebouncedOnClickListener(debounceTime: Long = 1000L, action: (View) -> Unit) {
    this.setOnClickListener(object : View.OnClickListener {
        private var lastClickTime: Long = 0

        override fun onClick(v: View?) {
            val currentTime = System.currentTimeMillis()
            if (currentTime - lastClickTime >= debounceTime) {
                lastClickTime = currentTime
                v?.let { action(it) }
            }
        }
    })
}
```

## 리팩토링 내역
24/04/04
> PostListItem 에서 Firebase Timestamp 의존성 제거, 매핑 시 String 타입으로 formatting
<details>
  <summary>변경 사항</summary>

```kotlin
sealed class PostListItem {
    data class PostItem(
        val postId: String?,
        val author: String?,
        val authorId: String?,
        val authorProfileImageUrl: String?,
        val title: String?,
        val content: String?,
        val imageUrlList: List<String>?,
        val timestamp: String?,
    ) : PostListItem()

    object Loading : PostListItem()
}
```

</details>

2024/04/05
> View 에서 RcyclerView 의 loading item 을 제거하고, viewModel 의 책임으로 이동
<details>
  <summary>이전 코드</summary>

> UiState 를 참고하여 정확한 로딩 시점에 loading item 을 추가하고 제거하지만, View 가 View 를 그리기 위해 필요한 List item data class 정보를 알아야함. 이는 MVVM 패턴의 관점에서 옳지 않다고 판단함.

```kotlin
 private fun onBind(state: BoardUiState) = with(state) {
      postListAdapter.submitList(posts + if (isLoadingMore) listOf(PostListItem.Loading) else emptyList()) {
          if (shouldScrollToTop) {
              binding.rvPostList.smoothScrollToPosition(0)
              viewModel.clearScrollToTopFlag()
          }
      }
  }
```

</details>
<details>
  <summary>개선 코드</summary>

> View 에서 ListItem 정보 제거

```kotlin
private fun updatePostList(posts: List<PostListItem>, shouldScrollToTop: Boolean) {
        postListAdapter.submitList(posts) { if (shouldScrollToTop) scrollToTop() }
    }
```

> ViewModel 에서 로딩 아이템에 대한 책임을 가짐

```kotlin
private fun loadPosts(
      pageSize: Int = 10,
      refresh: Boolean = false,
      loadMore: Boolean = false,
      scrollToTop: Boolean = false
  ) {
      viewModelScope.launch {
          updateLoadingState(refresh, loadMore, scrollToTop)
          if (loadMore) addLoadingItem()

          getPostUseCase(pageSize = pageSize, shouldFetchFromFirst = refresh).fold(
              onSuccess = { newPosts ->
                  handleLoadPostsSuccess(newPosts, refresh, scrollToTop)
                  if (loadMore && newPosts.isEmpty()) {
                      _event.emit(BoardEvent.MakeToast("새로운 게시글이 더 이상 없어요."))
                  }
              },
              onFailure = this@BoardViewModel::handleLoadPostsFailure
          )
      }
  }
```

</details>