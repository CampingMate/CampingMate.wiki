## 미리보기
|유저 정보 확인 및 수정|북마크 캠핑장/ 작성한 글 확인|
|---|---|
|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/111625704/a7556589-ffd6-49a9-9b47-79ba7e369ad9"  height=296 width=144 /> <img src="https://github.com/CampingMate/CampingMate/assets/111625704/f9dc1851-3428-4d2d-9c1c-8fcb671aadfd"  height=296 width=144 /></p>|<p align="center"><img src="https://github.com/CampingMate/CampingMate/assets/111625704/42db84bf-1a90-4c2b-aea2-25064951584b" height=296 width=144 /> <img src="https://github.com/CampingMate/CampingMate/assets/111625704/6da85021-10e9-4cfd-90f1-ac522b1e3d59" height=296 width=144 /></p>|
| -  로그인 전 비로그인 화면 제공 <br/>-  로그인 후 유저의 프로필 이미지, 닉네임, 이메일 확인 <br/> - 다이얼로그를 확인을 통한 로그아웃 기능 <br/> - 프로필 수정 버튼 클릭 시 프로필 이미지, 닉네임 수정 가능|- 각 목록에 대해 리스트로 확인 <br/> - 목록 아이템 클릭 시 상세 페이지 이동 <br/> - 좌방향 스와이프 시 목록에서 삭제 (Snackbar를 통해 되돌리기 가능)|

</br><br/>

## 레이아웃 상세
### [fragment_profile.xml](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/res/layout/fragment_profile.xml) & [dialog_logout.xml](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/res/layout/dialog_logout.xml)
- 한 페이지에서 비로그인 페이지/로그인 후 유저 페이지/유저 프로필 수정을 모두 관리하기 때문에 `visibility` 활용
- 각 목록의 개수를 표현하기 위해 탭 레이아웃의 벳지가 아닌 TextView 활용
(TextView 들을 감싸고 있는 LinearLayout 영역이 클릭되도록 설정)
- 리사이클러뷰 영역이 화면 하단 영역에 딱 맞도록 `android:layout_height="0dp"` 설정
- 각 텍스트에 대해 strings.xml 에 Resource로 관리

### [item_bookmarked.xml](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/res/layout/item_bookmarked.xml) & [item_post.xml](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/res/layout/item_post.xml)
- 리사이클러뷰 아이템 레이아웃
- item_bookmarked에서 `Vertical Chain Style - packed` 를 사용하여 수직 중앙 정렬
- item_post의 경우 Board(게시판) 목록에서 사용되던 것을 재활용

### [dialog_edit_user_name.xml](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/res/layout/dialog_edit_user_name.xml)
- EditTedt에서 줄바꿈이 되지 않도록 `android:inputType="text|textNoSuggestions"` `android:imeOptions="actionNone"` 설정

</br><br/>

## 코드 하이라이트
### [ProfileFragment.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/profile/ProfileFragment.kt) & [ProfileViewModel.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/profile/ProfileViewModel.kt)
> 로그인 후 유저 페이지 전환 및 정보 가져오기
```kotlin
//ProfileFragment.kt
private val viewModel by lazy { ViewModelProvider(this)[ProfileViewModel::class.java] }
//로그인 중인지 확인 하기 위한 userId
var userId: String? = EncryptedPrefs.getMyId()

private fun checkLogin() {
        if (userId != null) {
            //userId의 존재 유무로 로그인 중인지 확인 후 로그인이 되었다면 화면 전환 및 유저 정보를 가져온다.
            initLogin()
            userId?.let { viewModel.getUserData(it) }
            setBookmarkedAdapter(userId!!)
            setPostAdapter(userId!!)
        } else initLogout()
    }

 private fun initLogin() {
        with(binding) {
           //userData를 observing하여 화면에 닉네임.이메일.프로필이미지 등 해당하는 값을 할당
            viewModel.userData.observe(viewLifecycleOwner) {
                //닉네임(초기 로그인 시 실명의 경우를 고려)과 이메일의 경우 암호화.
                val decryptedNickName = it?.nickName?.let { it1 -> decrypt(it1, AES_KEY) }
                val decryptedEmail = it?.userEmail?.let { it1 -> decrypt(it1, AES_KEY) }
                if (profileImgUri == null) {
                    ivProfileImg.scaleType = ImageView.ScaleType.CENTER_CROP
                    Glide.with(binding.root).load(it?.profileImage).into(ivProfileImg)
                    ivProfileImg.visibility = View.VISIBLE
                    //수정 중일 때 수정 중인 닉네임이 유지 될 수 있도록 if조건문 추가
                    if (llEditConfirm.visibility == View.GONE) {
                        tvProfileName.textSize = 20f
                        tvProfileName.text = decryptedNickName
                    }
                    tvProfileEmail.text = decryptedEmail
                }
            }

            //visibility를 통한 페이지 전환 코드 생략
            ...
        }
    }


//ProfileViewModel.kt
private val _userData: MutableLiveData<UserDTO?> = MutableLiveData()
val userData: LiveData<UserDTO?> get() = _userData

//파이어스토어에서 일치하는 userId의 문서를 가져와 toObject를 통해 매핑한 아이템을 userData에 담아서 가져옴
fun getUserData(userID: String) {
        val db = FirebaseFirestore.getInstance()
        val docRef = db.collection("users").document(userID)
        docRef.get().addOnSuccessListener {
            val item = it.toObject(UserDTO::class.java)
            _userData.value = item
        }
            .addOnFailureListener {
                Timber.tag("LoadUserDataFail").d(it.toString())
            }
    }
```

<br/>

> 다이얼로그를 활용한 유저 닉네임 수정
```kotlin
//ProfileFragment.kt
 private fun clickEditName() {
        with(binding) {
            btnEditName.setOnClickListener {

                val builder = AlertDialog.Builder(requireContext())
                val editUserNameDialog = layoutInflater.inflate(R.layout.dialog_edit_user_name, null)
                builder.setView(editUserNameDialog)
                val dialog = builder.create()

                //다이얼로그 영역(기본값 화이트) 투명화로 둥근 테두리가 묻히지 않고 보이도록 설정
                dialog.window?.setBackgroundDrawableResource(android.R.color.transparent)
                dialog.show()

                val layoutParams = WindowManager.LayoutParams().apply {
                    // 다이얼로그의 크기를 화면에 꽉 차게 조절
                    copyFrom(dialog.window?.attributes)
                    width = WindowManager.LayoutParams.MATCH_PARENT
                    height = WindowManager.LayoutParams.MATCH_PARENT
                    //화면 투명도 설정 (투명0~선명1)
                    dimAmount = 0.9f
                }
                dialog.window?.attributes = layoutParams

                val etEditUserName = dialog.findViewById<EditText>(R.id.et_edit_user_name)
                etEditUserName.setText(tvProfileName.text.toString())
                dialog.findViewById<TextView>(R.id.tv_current_length).text = etEditUserName.length().toString()

                //키보드 자동활성화
                etEditUserName.requestFocus()
                val inputMethodManager = requireContext().getSystemService(Context.INPUT_METHOD_SERVICE) as InputMethodManager
                inputMethodManager.toggleSoftInput(InputMethodManager.SHOW_FORCED, 0)

                //TextWatcher 사용으로 입력한 글자 수 실시간 확인
                etEditUserName.addTextChangedListener(object : TextWatcher {
                    override fun beforeTextChanged(p0: CharSequence?, p1: Int, p2: Int, p3: Int) {
                        //입력 전 호출 메서드 (입력 하여 변화가 생기기 전)
                    }

                    override fun onTextChanged(p0: CharSequence?, p1: Int, p2: Int, p3: Int) {
                        //입력 중 호출 메서드 (변화와 동시에 처리)
                        dialog.findViewById<TextView>(R.id.tv_current_length).text = etEditUserName.length().toString()
                    }

                    override fun afterTextChanged(p0: Editable?) {
                        //입력 후 호출 메서드 (입력이 끝났을 때 처리)
                    }

                })

                with(dialog) {
                    findViewById<ImageView>(R.id.btn_clear_name).setOnClickListener {
                        etEditUserName.text.clear()
                    }

                    findViewById<TextView>(R.id.btn_edit_name_cancel).setOnClickListener {
                        //화면 취소하면 키보드 없애주기
                        inputMethodManager.hideSoftInputFromWindow(dialog.window?.decorView?.windowToken, 0)
                        dialog.dismiss()
                    }

                    findViewById<TextView>(R.id.btn_edit_name_confirm).setOnClickListener {
                        //결과에서도 줄바꿈이 허용되지 않도록 replace를 통해 한번 더 처리
                        tvProfileName.text = etEditUserName.text.toString().replace("\n", "")
                        inputMethodManager.hideSoftInputFromWindow(dialog.window?.decorView?.windowToken, 0)
                        dialog.dismiss()
                    }
                }
            }
        }
    }
```
> 프로필 이미지 수정 시 이미지(저장소) 권한 확인 후 수정
```kotlin
//ProfileFragment.kt
//onViewCreated에서 권한 요청 및 이미지 선택 핸들러를 초기화
 private fun initActivityResultContracts() {
        permissionLauncher = registerForActivityResult(ActivityResultContracts.RequestPermission()) { isGranted ->
            if (isGranted) {
                getImg()
            } else {
                //권한이 거부되었을 때 다이얼로그의 확인 버튼을 통해 앱의 권한 설정 페이지로 이동하는 인텐트 실행
                val builder = AlertDialog.Builder(requireContext())
                builder.setMessage("프로필 이미지 수정을 하시려면\n파일 및 미디어 권한을 허용해주세요")
                    .setPositiveButton("확인", DialogInterface.OnClickListener { _, _ ->
                        val intent = Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS).setData(Uri.parse("package:" + requireActivity().packageName))
                        startActivity(intent)
                    })
                    .setNegativeButton("취소", null)
                builder.show()
            }
        }

        imageLauncher = registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->
            if (result.resultCode == Activity.RESULT_OK) {
                binding.btnProfileEdit.visibility = View.GONE
                profileImgUri = result.data?.data
                binding.ivProfileImg.scaleType = ImageView.ScaleType.CENTER_CROP
                Glide.with(binding.root).load(profileImgUri).into(binding.ivProfileImg)
            }
        }
    }

//Android13버전을 기준으로 해당하는 권한 요청
private fun checkPermissionVersion() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            requestPermission(android.Manifest.permission.READ_MEDIA_IMAGES)
        } else {
            requestPermission(android.Manifest.permission.READ_EXTERNAL_STORAGE)
        }
    }

//권한이 이미 존재하는지 확인
private fun requestPermission(permission: String) {
        if (ContextCompat.checkSelfPermission(requireContext(), permission) != PackageManager.PERMISSION_GRANTED) {
            permissionLauncher.launch(permission)
        } else {
            getImg()
        }
    }
```

<br/>

### +[ProfileBookmarkAdapter.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/profile/adapter/ProfileBookmarkAdapter.kt) & +[ProfilePostAdapter.kt](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/profile/adapter/ProfilePostAdapter.kt)

> 북마크 캠핑장(작성한 글) 목록 가져오기 및 클릭하면 상세페이지 이동
```kotlin
//ProfileFragment.kt
private val viewModel by lazy { ViewModelProvider(this)[ProfileViewModel::class.java] }
private val bookmarkAdapter: ProfileBookmarkAdapter by lazy { ProfileBookmarkAdapter() }

 private fun setBookmarkedAdapter(userId: String) = with(binding) {
        //리사이클러뷰 어댑터 연결
        rvBookmarked.adapter = bookmarkAdapter
        val layoutManager = LinearLayoutManager(requireContext(), LinearLayoutManager.VERTICAL, false)
        rvBookmarked.layoutManager = layoutManager
       
        //viewModel을 통해 일치하는 userId의 북마크 리스트를 가져오기
        viewModel.getBookmark(userId)
        //bookmarkedList를 observing하여 해당 리스트를 리사이클러뷰의 어댑터에서 사용
        viewModel.bookmarkedList.observe(viewLifecycleOwner) {
            val newList = mutableListOf<CampEntity>()
            newList.addAll(it)
            bookmarkAdapter.submitList(newList)
            //북마크 아이템 개수를 보여주고, 탭 버튼 클릭 시 화면 전환에 대한 코드 생략
            ...
            }
        }
    }


//ProfileViewModel.kt
private val _bookmarkedList: MutableLiveData<List<CampEntity>> = MutableLiveData()
val bookmarkedList: LiveData<List<CampEntity>> get() = _bookmarkedList
private val bookmarkCamp: MutableList<CampEntity> = mutableListOf()
    
//유저가 가지고있는 북마크한 캠핑장의 contentId를 리스트로 불러오고
fun getBookmark(userID: String) {
        val db = FirebaseFirestore.getInstance()
        val docRef = db.collection("users").document(userID)
        val contentIds = mutableListOf<String>()
        docRef.get().addOnSuccessListener {
            if (it.exists()) {
                val bookmarkData = it.get("bookmarked") as? List<*>
                if (bookmarkData != null) {
                    for (item in bookmarkData) {
                        contentIds.add(item.toString())
                    }
                }
                if (contentIds.isNotEmpty()) {
                    //화면이 로드될 때 마다 북마크 리스트가 누적되지 않도록 비워주기
                    bookmarkCamp.clear()
                    callBookmarkCamp(contentIds)
                } else {
                    //callBookmarCamp에서 whereIn함수에 nullException이 나지 않도록 초기값 설정
                    contentIds.add("0")
                    bookmarkCamp.clear()
                    callBookmarkCamp(contentIds)
                }
            }
        }
            .addOnFailureListener {
                Timber.tag("getBookmarkFail").d(it.toString())
            }
    }

//해당하는 contentId의 캠핑장정보를 toObject를 통해 CampEntity로 매핑하여 bookmarkedList에 저장
private fun callBookmarkCamp(bookmarkedItemList: MutableList<String>) {
        val db = Firebase.firestore
        val baseQuery: Query = db.collection("camps")
        val result = baseQuery.whereIn("contentId", bookmarkedItemList)
        result.get().addOnSuccessListener {
            for (doc in it) {
                val camp = doc.toObject(CampEntity::class.java)
                bookmarkCamp.add(camp)
            }
            _bookmarkedList.value = bookmarkCamp
        }
            .addOnFailureListener {
                Timber.tag("callBookmarkCampFail").d(it.toString())
            }
    }


//ProfileBookmarkAdapter.kt
//inner class를 통해 ViewHolder 생성
inner class Holder(val binding: ItemBookmarkedBinding) : RecyclerView.ViewHolder(binding.root) {
        // 가지고 있는 정보를 북마크 아이템 레이아웃에 할당
        fun bind(data: CampEntity) {
            with(binding) {
                if (data.firstImageUrl.isNullOrBlank()) {
                    ivCampImg.setImageResource(R.drawable.default_camping)
                } else {
                    Glide.with(binding.root).load(data.firstImageUrl).into(binding.ivCampImg)
                }
                tvCampName.text = data.facltNm
                tvCampAddr.text = data.addr1
                if (data.lctCl.toString() == "[]") {
                    tvCampType.text = "[일반]"
                } else {
                    tvCampType.text = data.lctCl.toString()
                }
                tvCampInduty.text = data.induty.toString()

                //아이템 클릭 camp정보를 가지고 상세 페이지로 이동할 수 있도록 intent 실행
                binding.root.setOnClickListener {
                    val campId = data.contentId
                    val intent = Intent(binding.root.context, CampDetailActivity::class.java).apply {
                        putExtra("campData", campId)
                    }
                    binding.root.context.startActivity(intent)
                }
            }
        }
    }
```

<br/>

> 작성한 글(북마크 캠핑장) 스와이프 삭제 및 스낵바를 통한 삭제 되돌리기
```kotlin
//ProfileFragment.kt
 private fun swipeRecyclerView(recyclerView: RecyclerView) {
        val itemTouchHelper = ItemTouchHelper(object : ItemTouchHelper.SimpleCallback(0, ItemTouchHelper.LEFT) {
            //드래그 앤 드롭은 지원 안함
            override fun onMove(recyclerView: RecyclerView, viewHolder: RecyclerView.ViewHolder, target: RecyclerView.ViewHolder): Boolean {
                return false
            }

            override fun onSwiped(viewHolder: RecyclerView.ViewHolder, direction: Int) {
                val position = viewHolder.adapterPosition
                when (recyclerView) {
                    binding.rvBookmarked -> {
                       //북마크 스와이프 코드 생략 ( binding.rvWriting의 코드와 동일)
                       ...
                    }

                    binding.rvWriting -> {
                        //선택한 아이템의 포지션 저장
                        val postID = postAdapter.currentList[position]
                        //되돌리기 스낵바가 보여지는 동안에는 뷰모델 리스트에서만 아이템 삭제
                        viewModel.removePostAdapter(postID.postId.toString())
                        // 5초의 되돌리기 스낵바 생성
                        undoSnackbar = Snackbar.make(binding.root, "해당 작성 글을 삭제했습니다.", 5000).apply {
                            //바텀네비게이션을 가리지 않도록 위치 설정
                            anchorView = (activity)?.findViewById(R.id.bottom_navigation)
                        }
                        undoSnackbar?.setAction("되돌리기") {
                            //되돌리기 클릭 시 뷰모델 리스트에 아이템 추가
                            viewModel.undoPost()
                           
                        undoSnackbar?.show()
                        //되돌리기 이외의 방법으로 스낵바가 사라진다면 데이터베이스(파이어스토어)에서도 삭제되도록 구현
                        val snackbarCallBack = object : BaseTransientBottomBar.BaseCallback<Snackbar>() {
                            override fun onDismissed(transientBottomBar: Snackbar?, event: Int) {
                                super.onDismissed(transientBottomBar, event)
                                if (event != DISMISS_EVENT_ACTION) {
                                    viewModel.removePostDB()
                                }
                            }
                        }
                        undoSnackbar?.addCallback(snackbarCallBack)
                    }
                }

            }

            //스와이프 시 삭제되고 있음을 알리는 휴지통 아이콘 설정
            override fun onChildDraw(c: Canvas, recyclerView: RecyclerView, viewHolder: RecyclerView.ViewHolder, dX: Float, dY: Float, actionState: Int, isCurrentlyActive: Boolean) {
                val icon: Bitmap
                if (actionState == ItemTouchHelper.ACTION_STATE_SWIPE) {
                    val itemView = viewHolder.itemView
                    val height = (itemView.bottom - itemView.top).toFloat()
                    val width = height / 4
                    val paint = Paint()
                    if (dX < 0) {
                        paint.color = Color.WHITE
                        val background = RectF(itemView.right.toFloat() + dX, itemView.top.toFloat(), itemView.right.toFloat(), itemView.bottom.toFloat())
                        c.drawRect(background, paint)

                        icon = BitmapFactory.decodeResource(resources, R.drawable.ic_post_comment_delete)
                        val iconTop = itemView.top.toFloat() + (height - width) / 2
                        val iconRight = itemView.right.toFloat() - width + dX
                        val iconDst = RectF(iconRight, iconTop, iconRight + width, iconTop + width)
                        c.drawBitmap(icon, null, iconDst, null)
                    }
                }
                super.onChildDraw(c, recyclerView, viewHolder, dX, dY, actionState, isCurrentlyActive)
            }
        })
        itemTouchHelper.attachToRecyclerView(recyclerView)
    }


//ProfileViewModel.kt
private val _postList: MutableLiveData<List<PostDTO>> = MutableLiveData()
val postList: LiveData<List<PostDTO>> get() = _postList
private var removePostItem: PostDTO? = null
private var removePostIndex: Int? = null

fun removePostAdapter(postID: String) {
        _postList.value = _postList.value?.toMutableList()?.apply {
            //일치하는 postId를 찾아서 removewPostItem에 저장하고, postList에서 삭제
            removePostItem = find { it.postId == postID }
            //되돌리기를 할 때에 똑같은 위치에 돌아갈 수 있도록 아이템 포지션 저장
            removePostIndex = indexOf(removePostItem)
            remove(removePostItem)
        } ?: mutableListOf()
    }

//데이터베이스에서도 완전히 삭제되도록 firestore연결
fun removePostDB() {
        val db = FirebaseFirestore.getInstance()
        val docRef = db.collection("posts")
        docRef.whereEqualTo("postId", removePostItem?.postId).get().addOnSuccessListener {
            for (doc in it) {
                doc.reference.delete()
            }
        }
    }

fun undoPost() {
        _postList.value = _postList.value?.toMutableList()?.apply {
            removePostItem?.let {
                if (removePostIndex != null && removePostIndex!! in 0 until size) {
                    //삭제하기 이전 위치에 되돌아가도록 해당 인덱스에 추가
                    add(removePostIndex!!, it)
                } else {
                    add(it)
                }
            }
        } ?: mutableListOf()
    }
```