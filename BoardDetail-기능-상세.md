## 미리보기
| 게시글 보기 및 삭제 | 댓글 작성 및 삭제 |
| --- | --- |
| <p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/84883277/1acfa7e1-2fc7-41b8-a982-f8c344f149a8" width="180" /> <img src="https://github.com/CampingMate/CampingMate/assets/84883277/12edba8f-cce6-4c6d-8ee1-faff3a2c1472" width="180" /></p> | <p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/84883277/93e87c9f-c116-4511-8720-625680165d37" width="180" /><img src="https://github.com/CampingMate/CampingMate/assets/84883277/100942fd-b844-42ca-b4c5-c4b09be8f8c5" width="180" /></p> |
| - 작성 유저 정보 보기<br/> - 작성 글 보기<br/>- 최근 댓글 및 전체 댓글 개수 보기<br/>- 게시물 권한 확인 후, 삭제 권한 부여<br/> | - 작성된 댓글 최상단 노출<br/>- 스와이프 새로고침 시, 시간순 재배치<br/>- 댓글 작성 시, 업로드 버튼 활성화<br/>- 댓글 소유자 확인 후, 삭제 권한 부여<br/> |

## 코드 하이라이트
코드 스니펫, 코드 설명

## 리팩토링 내역
#### 2024/04/04: 삭제 권한 부여 로직 변경

문제: 초기 PostDetailViewModel 구현에서 게시물 작성자와 현재 유저 ID 비교를 통해 삭제 권한을 결정하나, 초기 값이 null일 때 비정상적으로 가시성이 변경됨.
개선: 작성자 ID(authorId) 또는 유저 ID(userId) 중 하나라도 null인 경우, 가시성 변경을 수행하지 않도록 로직 수정.
결과: 삭제 권한이 기대대로 정상적으로 부여되며, 비정상적인 UI 변경 문제 해결.

<details>
  <summary>이전 코드</summary>

```kotlin

private fun checkIfOwner() {
    val authorId = _uiState.value.post?.authorId
    val currentUserId = _user.value?.userId
    if (currentUserId == authorId || currentUserId in adminUserIds) {
        _event.tryEmit(PostDetailEvent.OwnershipVerified)
    }
}
```

</details>

<details>
  <summary>개선 코드</summary>

```kotlin

private fun checkIfOwner() {
      val authorId = _uiState.value.post?.authorId
      val currentUserId = _user.value?.userId
      if(authorId.isNullOrBlank() || currentUserId.isNullOrBlank()) return
      
      if (currentUserId == authorId || currentUserId in adminUserIds) {
          _event.tryEmit(PostDetailEvent.OwnershipVerified)
      }
  }

```

</details>

#### 2024/04/04: Post 에서 Firestore 의 TimeStamp 타입 종속성 제거

문제: View 에서 사용하는 data class 에 firebase 의 timestamp 타입이 존재함. 플랫폼 중립성을 저해하고 테스트 용이성이 떨어짐
개선: 어느 지역에서 업로드 하더라도 firebase 서버의 시간을 기준으로 업로드하고, 로컬에서 데이터를 불러올 때 해당 시간대의 문자열로 변환하도록 수정
결과: Post 모델 firebase 종속성 제거

<details>
  <summary>이전 코드</summary>

```kotlin
import android.os.Parcelable
import com.google.firebase.Timestamp
import kotlinx.parcelize.Parcelize

@Parcelize
data class Post(
    val postId: String?,
    val authorName: String?,
    val authorId: String?,
    val authorProfileImageUrl: String?,
    val title: String?,
    val content: String?,
    val imageUrls: List<String>?,
    val timestamp: Timestamp?
) : Parcelable
```

</details>

<details>
  <summary>개선 코드</summary>

```kotlin
package com.brandon.campingmate.domain.model

import android.os.Parcelable
import kotlinx.parcelize.Parcelize

@Parcelize
data class Post(
    val postId: String?,
    val authorName: String?,
    val authorId: String?,
    val authorProfileImageUrl: String?,
    val title: String?,
    val content: String?,
    val imageUrls: List<String>?,
    val timestamp: String?
) : Parcelable
```

```kotlin
fun Timestamp?.toFormattedString(): String {
    this?: return ""
    val dateFormat = SimpleDateFormat("yyyy-MM-dd HH:mm", Locale.getDefault())
    return this.toDate().let { dateFormat.format(it) }
}

fun PostDTO.toPost(): Post {
    return Post(
        postId = this.postId,
        authorName = this.authorName,
        authorId = this.authorId,
        authorProfileImageUrl = this.authorProfileImageUrl,
        title = this.title,
        content = this.content,
        imageUrls = this.imageUrls,
        timestamp = this.timestamp.toFormattedString()
    )
}
```
</details>