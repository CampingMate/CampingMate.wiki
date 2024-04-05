## 미리보기
* 지역 클릭시 해당지역 캠핑장 노출
* 스크롤시 무한스크롤

|지역별 캠핑장|무한스크롤|
|---|---|
|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/127173772/3c592c6d-3660-4bc6-98ca-a8cb3ba634d1"  height=296 width=144 /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/127173772/6f90bac6-f39c-4579-8ec5-031601a02bc5"  height=296 width=144 /></p>
| -  홈화면에서 '지역별 캠핑장' 또는 '>'클릭시 이동 <br/> - 원하는 지역 선택시 해당지역 캠핑장 정보 제공|- 무한스크롤 기능 제공 <br/> - 스크롤 최하단 이동시 데이터 5개씩 불러옴 <br/> - 더이상 불러올 데이터 없을시 사용자에게 알림|


## 코드 하이라이트
### [LocationActivity](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/home/LocationActivity.kt)
>화면 진입시 지역별 캠핑장에 활성화 돼있는 칩의 정보를 받아오고, firestore에서 데이터를 불러와준다.
```kotlin
private var choiceLocation: String = ""
 ...
val selectedChipName = intent.getStringExtra("checkedChipName")
choiceLocation = selectedChipName!!
viewModel.callData(choiceLocation)
```
### [LocationViewModel](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/home/LocationViewModel.kt)
>활성화 돼있는 칩의 지역에 위치한 캠핑장을 firestore에서 검색후 데이터를 5개씩 받아오고, 무한 스크롤 구현을 위해 lastVisible에 마지막에 불러와진 데이터의 값을 저장해준다.
```kotlin
var lastVisible: DocumentSnapshot? = null
private val db = Firebase.firestore
private var baseQuery: Query = db.collection("camps")
 ...
fun callData(selectedChipName: String) {
    val result = when(selectedChipName){
        "수도권" -> baseQuery.whereIn("doNm", sudoList)
        "충청도" -> baseQuery.whereIn("doNm", chungcheongList)
        "강원도" -> baseQuery.whereIn("doNm", gangwonList)
        "경상도" -> baseQuery.whereIn("doNm", gyeongsangList)
        "전라도" -> baseQuery.whereIn("doNm", jeollaList)
        else -> baseQuery.whereIn("doNm", allList)
    }
    result.limit(5)
        .get()
        .addOnSuccessListener { documents ->
            val newCampList = mutableListOf<CampEntity>()
            for (document in documents) {
                val camp = document.toObject(CampEntity::class.java)
                newCampList.add(camp)
            }
            _myList.value = newCampList
            if(documents.size() > 0){
                lastVisible = when(documents.size()){
                    5 -> documents.documents[documents.size() - 1]
                    4 -> documents.documents[documents.size() - 2]
                    3 -> documents.documents[documents.size() - 3]
                    2 -> documents.documents[documents.size() - 4]
                    1 -> documents.documents[documents.size() - 5]
                    else -> null
                }
            }
        }
}
```
>사용자가 스크롤을 내려 마지막 데이터를 확인시 무한스크롤을 적용시켜준다. 처음 데이터를 가져올때와 같은 방식으로 데이터를 가져오고, lastVisible에 저장된 데이터와 startAfter를 사용해 그 다음 데이터부터 5개를 계속해서 받아와 무한 스크롤을 구현시켜줬다.
```kotlin
fun loadMoreData(selectedChipName: String) {
    if(isLoading){
        return
    }
    isLoading = true
    if(lastVisible != null){
        val result = when(selectedChipName){
            "수도권" -> baseQuery.whereIn("doNm", sudoList)
            "충청도" -> baseQuery.whereIn("doNm", chungcheongList)
            "강원도" -> baseQuery.whereIn("doNm", gangwonList)
            "경상도" -> baseQuery.whereIn("doNm", gyeongsangList)
            "전라도" -> baseQuery.whereIn("doNm", jeollaList)
            else -> baseQuery.whereIn("doNm", allList)
        }
        val next = result
            .startAfter(lastVisible!!)
            .limit(5)
        next.get()
            .addOnSuccessListener { nextDocuments ->
                val newCampList = mutableListOf<CampEntity>()
                for (document in nextDocuments) {
                    val camp = document.toObject(CampEntity::class.java)
                    newCampList.add(camp)
                }
                val currentList = _myList.value ?: mutableListOf()
                currentList.addAll(newCampList)
                _myList.value = currentList
                if (nextDocuments.size() > 0) {
                    lastVisible = nextDocuments.documents[nextDocuments.size() - 1]
                } else {
                    lastVisible = null  // 더 이상 데이터가 없을 때 lastVisible을 null로 설정
                }
                isLoading = false
            }
            .addOnFailureListener { exception ->
                isLoading = false
            }
    }
}
```