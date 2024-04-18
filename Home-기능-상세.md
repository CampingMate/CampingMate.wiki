## 미리보기
어플의 첫 화면인 Home화면

Home화면의 주 목적은 여러 분류를 통해 간략한 캠핑장리스트를 보여주는 것으로, 더 많은, 더 다양한 정보는 다른 페이지에서 확인할 수 있다.
|카테고리 & 휴일정보 <br>& 지역별 캠핑장|댓글순 캠핑장 <br>& 반려동물 동반가능 캠핑장|테마별 캠핑장|
|---|---|---|
|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/94032024/7bb5102a-4a09-4df0-8f3a-a305269ba32c" /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/94032024/6f453f7b-5852-45fe-a9d7-e33a3d2e1bd8" /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/94032024/6b427e2f-11f4-4c9a-8499-beaa81de898b" /></p>|
| - 캠핑장 유형별 필터검색 가능 <br/> - 가장 가까운 휴일정보 확인<br/> - 지역별 필터링을 통한 캠핑장 리스트 확인|- 댓글이 많이 쌓인 캠핑장 리스트 확인 <br/> - 반려동물 동반이 가능한 캠핑장 리스트 확인|- 테마별 필터링을 통한 캠핑장 리스트 확인

## 레이아웃 상세(레이아웃 관련 정보)
### [item_review_camp.xml](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/res/layout/item_review_camp.xml)
가로리사이클러뷰인 만큼 스마트폰별 서로 다른 사이즈를 대응하기 위해 width를 match_parent로 맞추고 우측 마진을 주어 어느 사이즈에서도 화면에 하나의 캠핑장아이템이 보여지게 세팅해두었다.

## 코드 하이라이트(코드 스니펫, 코드 설명)
Home화면을 위한 HomeFragment.kt 파일 코드이다.
HomeFragment에서는 ViewModel을 통해 UI 영역과 데이터처리 영역을 분리시켰다.
<br>

> #### 스플래시단계에서 데이터 불러오기
### [SplashViewModel.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/splash/SplashViewModel.kt)
일반적인 상황에서는 homefragmnet가 onViewCreated될때 관련함수를 실행시키겠지만 이렇게 되면 onStart되었을때 데이터가 로드되는 시간이 길어져 데이터를 불러오기 시작할때를 앱이 실행될때, 즉 스플래시단계에서부터 home에서 필요한 데이터를 불러오게 처리하고 있다.
<br>

> #### 홈화면 복귀시 댓글캠핑장 최신화
```Kotlin
//homeViewModel
private val _reviewItem  : MutableLiveData<MutableList<HomeEntity>> = MutableLiveData()
val reviewItem : LiveData<MutableList<HomeEntity>> get() = _reviewItem

fun loadReviewItem(){
    viewModelScope.launch {
        _reviewItem.value?.clear()
        val db = Firebase.firestore
        val allCamps: Query = db.collection("camps").whereNotEqualTo("commentList", listOf<String>())
        var allData : MutableList<HomeEntity> = mutableListOf()
        allCamps.get().addOnSuccessListener { documents ->
            for (document in documents) {
                val allList = document.toObject(HomeEntity::class.java)
                allData.add(allList)
            }
            _reviewItem.value=allData
        }
    }
}
```
```Kotlin
//homeFragment
private fun initReviewItem(){
    homeViewModel.loadReviewItem()
    homeViewModel.reviewItem.observe(viewLifecycleOwner){
        val reviewData = mutableListOf<HomeEntity>()
        if(!it.isNullOrEmpty()){
            reviewData.addAll(it)
            reviewData.sortByDescending { it.commentList.size }
        }else{
            reviewData.addAll(splashViewModel.allCityData.value!!)
            reviewData.shuffle()
        }
        val context = requireContext()
        val reviewAdapter = ReviewAdapter(context, reviewData)
        binding.rvReviewItem.adapter = reviewAdapter
        binding.rvReviewItem.layoutManager = LinearLayoutManager(context, LinearLayoutManager.HORIZONTAL, false)
        binding.rvReviewItem.itemAnimator = null
    }
}

override fun onResume() {
    super.onResume()
    initReviewItem()
}
```
댓글 캠핑장은 initReviewItem함수를 통해 사용자에게 댓글이 많은 순으로 캠핑장정보를 보여주고 있다.

기능의 특성상 초기에는 댓글이 없을 것을 예상하기 때문에 댓글이 없을시에는 모든 캠핑장 리스트에서 랜덤으로 10개를 가져와 보여주고 있다.

탭간 전환시에는 해당 View를 다시생성하기 때문에 댓글을 최신화 해줄 필요가 없지만,

Activity로 Intent전환 후 복귀시에는 마지막 상태의 Home화면이 그대로 보여지기 때문에 최신화 시켜주어야 한다.

registerForActivityResult와 같이 Activity에서 Home을 돌아올때 값을 받아올 수도 있겠지만 Activity에서 Home으로 되돌아올 진입점이 많기 때문에 onResume상태에서 initReviewItem함수를 다시 실행시켰다.
<br>

> #### 스크롤 위치 저장
```Kotlin
private var scrollView: ScrollView? = null
private var scrollPosition: Int = 0

override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View {
    _binding = FragmentHomeBinding.inflate(inflater, container, false)
    scrollView = binding.svHome
    if(savedInstanceState != null){
        scrollPosition = savedInstanceState.getInt("SCROLL_POSITION")
        scrollView?.scrollTo(0,scrollPosition)
    }
    return binding.root
}

override fun onPause() {
    super.onPause()
    Log.d("Home", "#Cycle onPause")
    scrollPosition = scrollView?.scrollY?:0
    Log.d("Home", "#scroll $scrollPosition")
}

//  override fun onSaveInstanceState(outState: Bundle) {
//      super.onSaveInstanceState(outState)
//      outState.putInt("SCROLL_POSITION", scrollPosition)
//  }  
```
Home화면 복귀시 화면전환되기 전의 스크롤 위치를 복원하기 위한 코드이다.

위치 기억은 onPause 상태에서 진행되고, 복원은 onCreateView에서 진행된다.

해당 어플에서는 가로모드에 대해 대응하진 않지만, 만약 가로모드에 대응하고자 한다면 onSaveInstanceState를 통해 가로모드시에도 스크롤 위치를 기억할 수 있다.

## 리팩토링 내역
일자, 개선 전, 개선 후