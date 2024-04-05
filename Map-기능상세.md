## 미리보기
|북마크 스위치|지형타입 변경|클러스터링 적용|
|---|---|---|
|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/89232547/a775a587-fc02-4c05-8eec-a0fca3332b9e" width=144 /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/89232547/78cd8aae-ce35-4719-9da4-d1a108c8ca46" height=296 width=144 /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/89232547/f1dd9487-6642-4e0f-ac0c-7a830e506980" height=296 width=144 /></p>|
| - 북마크한 캠핑장만 지도 상에 표시되게 함  |- Google Signln + FireBase Auth를 사용한 구글 간편 로그인 지원|- Kakao REST API를 활용한 카카오 간편 로그인 지원 <br/> - 카카오톡 어플이 있는 경우 어플을 통해 로그인 <br/>  - 카카오톡 어플이 없는 경우 웹을 통해 로그인

## 레이아웃 상세
### [fragment_map.xml ](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/res/layout/fragment_map.xml)

> 커스텀 스위치 
```xml
  <androidx.appcompat.widget.SwitchCompat
        android:id="@+id/switch_bookmark"
        android:layout_width="120dp"
        android:layout_height="40dp"
        android:layout_marginTop="16dp"
        android:layout_marginEnd="16dp"
        android:text="북마크"
        android:thumb="@drawable/shape_switch_thumb"
        app:track="@drawable/shape_switch_track"
        app:thumbTextPadding="8dp"
        app:switchMinWidth="40dp"
        android:textOff=""
        android:textOn=""
        android:switchMinWidth="25dp"
        android:switchPadding="10dp"
        android:textColor="@color/black"
        android:gravity="center"
        android:textSize="13sp"
        android:checked="false"
        android:theme="@style/Platform.MaterialComponents.Light"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent" />
```
> 스위치 버튼
```xml
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_checked="true">
        <layer-list>
            <item android:bottom="4dp" android:left="4dp" android:right="4dp" android:top="4dp">
                <shape android:shape="oval">
                    <size android:width="24dp" android:height="24dp" />
                    <corners android:radius="45dp" />
                    <solid android:color="@color/white" />
                </shape>
            </item>
        </layer-list>
    </item>


    <item>
        <layer-list>
            <item android:bottom="4dp" android:left="4dp" android:right="4dp" android:top="4dp">
                <shape android:shape="oval">
                    <size android:width="24dp" android:height="24dp" />
                    <corners android:radius="45dp" />
                    <solid android:color="@color/hint_gray" />
                </shape>
            </item>
        </layer-list>

    </item>
</selector>
```
> 스위치 트랙
```xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_checked="true">
        <shape android:shape="rectangle">
            <corners android:radius="45dp"/>

            <solid android:color="@color/brandColor"/>
        </shape>
    </item>

    <item>
        <shape android:shape="rectangle">
            <corners android:radius="45dp"/>

            <solid android:color="@color/white"/>

            <stroke android:width="1dp" android:color="@color/hint_gray"/>
        </shape>
    </item>
</selector>
```

## 코드 하이라이트
>화면 이동 시 클러스터링 처리 속도 개선
### [MapFragment.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/map/MapFragment.kt)
```kotlin
private fun updateCluster(
        naverMap: NaverMap?,
        campData: MutableList<LocationBasedListItem>,
        mMarkers: MutableList<Marker>
    ) {
        //맵상의 모든 마커 제거
        mMarkers.forEach {
            hideMarker(it)
        }
         //3700개 가량의 캠핑장 데이터를 처리 속도를 올리기 위해 코루틴에서 for문을 분활해서 실행
        CoroutineScope(Dispatchers.Default).launch {
           //화면이 옮겨질 때마다 실행 되고 화면 안에 있는 마커만 보여줘야하기 때문에 모든 아이템을 삭제
            tedNaverClustering?.clearItems()
            val middleIdx = campData.size / 4

            val job1 = async {
                addCampData(campData, naverMap, 0, middleIdx)
            }
            val job2 = async {
                addCampData(campData, naverMap, middleIdx, middleIdx * 2)
            }
            val job3 = async {
                addCampData(campData, naverMap, middleIdx * 2, middleIdx * 3)
            }
            val job4 = async {
                addCampData(campData, naverMap, middleIdx * 3, campData.size)
            }
            //리스트에 담아서 awaitAll()을 하면 하나씩 따로 하는 것보다 더 속도가 빠르다.
            val list = listOf(job1, job2, job3, job4)
            list.awaitAll()
        }
    }

    private fun addCampData(
        campData: MutableList<LocationBasedListItem>,
        naverMap: NaverMap?,
        startIdx: Int,
        endIdx: Int
    ) {
        val mapBounds = naverMap?.contentBounds
        val clustering = mutableListOf<LocationBasedListItem>()
        for (i in startIdx until endIdx) {
            val lat = campData[i].mapY
            val lon = campData[i].mapX
            val position = LatLng(lat!!.toDouble(), lon!!.toDouble())
            if (mapBounds?.contains(position) == true) {
                clustering.add(campData[i])
            }
        }
        //아이템을 하나씩 넣는 것보다 additems()로 한번에 넣어주는 것이 속도가 더 빠르다. 
        tedNaverClustering?.addItems(clustering)
    }
```

## 리팩토링 내역
일자, 개선 전, 개선 후