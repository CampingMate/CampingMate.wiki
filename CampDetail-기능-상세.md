## 미리보기

|캠핑장 사진보기|로그인화면 전환|댓글 작성/삭제 기능|
|---|---|---|
|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/127173772/8bf98eef-4e78-48d6-a70e-a14c619b752f"  height=296 width=144 /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/127173772/5e0b3577-225c-406f-86db-e3af939e2e74"  height=296 width=144 /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/127173772/571cb1c5-e607-4daf-8525-f85b9570c79d"  height=296 width=144 /></p>
| -  좌우 스크롤을 통해 사진확인 <br/> -  ViewPager Indicator사용해서 현재 사진 위치표시|- 로그인이 필요한 기능 사용시 로그인화면 전환가능한 Snackbar표시| - 댓글 작성 및 삭제 기능|

|예약페이지|전화걸기|화면이동|
|---|---|---|
|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/127173772/783705e8-3aa0-4988-83ba-9ff662c1b600"  height=296 width=144 /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/127173772/dc16ec00-bebc-44a3-bce8-eb492fed02f9"  height=296 width=144 /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/127173772/e590d8bb-d0e4-4060-b3db-e509d8d26644"  height=296 width=144 /></p>
| -  저장된 캠핑장 예약페이지로 이동|- 저장된 캠핑장 전화로 전화연결| - 화면 최상단으로 이동가능한 플로팅버튼 |

|마트 표시|경로 탐색|
|---|---|
|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/89232547/088b915a-42a6-4e07-adca-4e2a55075ed5"  height=296 width=144 /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/89232547/b8fd86ba-9fde-4f59-a927-6e0adb53b940"  height=296 width=144 /> <img src="https://github.com/CampingMate/CampingMate/assets/89232547/c34a1b89-f327-44b7-a659-a6b16510a599"  height=296 width=144 /></p>
| -  캠핑장 주변 대형점포 표시|- 현재 위치부터 캠핑장까지의 경로 탐색|



## 코드 하이라이트
### [CampDetailActivity](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/campdetail/CampDetailActivity.kt)
>캠프 디테일 화면은 다른 전환점들에서 contentId(캠핑장id)를 받아온다. 그후 해당 id를 가지고 기본 정보들은 firestore에서 가져오고, 해당캠핑장 사진은 api를 활용해서 가져오고있다.
```kotlin
myId = intent.getStringExtra("campData")
myId?.let { viewModel.setUpParkParameter(it) }
```
### [CampDetailViewModel](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/campdetail/CampDetailViewModel.kt)
>viewModel수준에서 api호출 후, 받아온 이미지들의 Url를 리스트에 저장하고 _imageResult.value에 넣어서 Activity안에서 observe해준다.
```kotlin
val responseData = param?.let { NetWorkClient.imageNetWork.getImage(it) }
val items = responseData?.response?.campBody?.campImageItems?.campImageItem
val imageUrls = mutableListOf<String>()
if (items != null) {
    for (item in items) {
        val imageUrl = item.imageUrl
        if (imageUrl != null) {
            imageUrls.add(imageUrl)
        }
    }
}
if (imageUrls.isEmpty()) {
    imageUrls.add("android.resource://${BuildConfig.APPLICATION_ID}/${R.drawable.default_camping}")
}
_imageResult.value = imageUrls
```
>이미지 리스트를 Activity에서 옵저빙하고, 해당 이미지를 뷰페이저를 적용시켜 좌우 스와이프로 확인할 수 있게 만들었다.
```kotlin
imageResult.observe(this@CampDetailActivity) {
    if (it.isNotEmpty()) {
        imageUrls.addAll(it)
        initViewPager()
    }
```
> 리스트를 뷰페이저와 연결하고, 인디케이터또한 뷰페이저와 연결시켜주었다.
```kotlin
private fun initViewPager() {
    binding.viewPager.adapter = ViewPagerAdapter(imageUrls)
    binding.viewPager.orientation = ViewPager2.ORIENTATION_HORIZONTAL
    binding.springDotsIndicator.attachTo(binding.viewPager)
}
```
> db에서 geohash값을 이용해 마트 정보를 불러오는 과정이다.
```kotlin
fun callMart(lat :Double ,lon :Double){
        val db = Firebase.firestore
        val center = GeoLocation(lat, lon)
        // 반경 15km
        val radiusInM = 15.0 * 1000.0

        val bounds = GeoFireUtils.getGeoHashQueryBounds(center, radiusInM)
        val tasks: MutableList<Task<QuerySnapshot>> = ArrayList()
        for (b in bounds) {
            val q = db.collection("mart")
                .orderBy("geohash")
                .limit(12)
                .startAt(b.startHash)
                .endAt(b.endHash)
            tasks.add(q.get())
        }
        Tasks.whenAllComplete(tasks)
            .addOnCompleteListener {
                val matchingDocs: MutableList<DocumentSnapshot> = ArrayList()
                for(task in tasks){
                    val snap = task.result
                    for(doc in snap!!.documents){

                        val lat = doc.getDouble("latitude")!!
                        val lng = doc.getDouble("longitude")!!

                        val docLocation = GeoLocation(lat, lng)
                        val distanceInM = GeoFireUtils.getDistanceBetween(docLocation, center)
                        if (distanceInM <= radiusInM) {
                            matchingDocs.add(doc)
                        }
                    }
                }
                val marts = mutableListOf<Mart>()
                for(doc in matchingDocs){
                    if(doc != null){
                        val mart = doc.toObject(Mart::class.java)
                        mart?.let {  marts.add(it)}
                    }
                }
                _martList.value = marts
            }
            .addOnFailureListener { exception ->
                Log.e("check", "Error: ", exception)
            }
    }
```
### [SnackbarUtil](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/common/SnackbarUtil.kt)
>로그인이 필요한 기능 사용시 userId를 확인해 Snackbar를 노출시킨다.
```kotlin
linearComment.setOnClickListener {
    if (userId == null) {
        SnackbarUtil.showSnackBar(it)
        return@setOnClickListener
    }
}
```
>댓글보내기 클릭시 editText가 비어있다면 return, 아니라면 이미지 첨부 여부를 확인후 viewModel에서 업로드를 진행해준다.
```kotlin
commentSend.setOnClickListener {
    val content = commentEdit.text.toString()
    if (content.isBlank()) {
        sendLoading = false
        return@setOnClickListener
    }
    if (userId != null) {
        if (!sendLoading) {
            sendLoading = true
            commentSend.hideKeyboardInput()

            val myImage = if (selectedImage.visibility == View.VISIBLE) {
                myImage
            } else {
                ""
            }
            val campId = myId
            viewModel.bringUserData(userId!!, content, myImage, campId!!)
        }
    }
}
```
### [ImageDialog](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/campdetail/ImageDialog.kt)
> 댓글에 이미지를 추가할 수 있고, 해당 이미지 클릭시 크게 보일 수 있도록 ImageDialog를 만들었다.
```kotlin
class ImageDialog(context: Context, private val imageUrl: String) : Dialog(context) {
    @SuppressLint("MissingInflatedId")
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        requestWindowFeature(Window.FEATURE_NO_TITLE)
        setContentView(R.layout.dialog_image)

        val imageView = findViewById<ImageView>(R.id.imageView)
        Glide.with(context)
            .load(imageUrl)
            .into(imageView)
        // 이미지 클릭 시 다이얼로그 종료
        imageView.setOnClickListener {
            dismiss()
        }
    }
}
```

## 리팩토링 내역
일자, 개선 전, 개선 후

