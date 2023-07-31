# 📌 SNS 페이지
- Session의 값을 조회해서 자신의 페이지면 프로필 편집, 게시글 작성 버튼 활성화 & 자신 페이지가 아닐 시 팔로우 버튼 활성화
- Ajax를 이용하여 게시글 & 스토어 탭을 통한 페이지 회원의 작성 게시글 조회 
- 비동기 통신을 활용한 페이징 처리
- 게시글 클릭시 해당 게시글 상세보기로 이동

# 💻 code

<details>
<summary>SnsMapper.xml</summary>
<div markdown="">

````java
	<!-- snsHostHeader 부분 -->
	<select id="memberInfo" resultType="SnsHeaderVO" parameterType="_int">
		select
		m.member_number,
		m.member_nickname,
		c.channel_name ,
		(select count(*) from tbl_follow where member_number_from = m.member_number)
		as from_count,
		(select count(*) from tbl_follow where member_number_to = m.member_number) as
		to_count,
		count(distinct s.sns_number) as sns_count,
		c.channel_comment,
		tcf.channel_file_system_name 
		from
		tbl_member m
		left join tbl_follow f on m.member_number = f.member_number_from
		left join tbl_sns s on m.member_number = s.member_number
		left join tbl_channel c on m.member_number = c.member_number
		left join tbl_channel_file tcf on c.channel_number =tcf.channel_number 
		where
		m.member_number = #{memberNumber}
		group by
		m.member_number,
		m.member_nickname,
		c.channel_name ,
		from_count,
		to_count,
		channel_comment,
		tcf.channel_file_system_name 
	</select>

       	<!-- post hover시에 보이는 정보들 -->
	<select id="snsPostInfo" resultType="SnsPostInfoVO" parameterType="map">
          select ts.sns_number, ts.sns_title as snsTitle, ts.sns_date as snsDate, ts.sns_view_cnt as snsViewCnt,
          count(tsl.sns_number) as likeCnt,
  	  (select sns_file_system_name  from tbl_sns_file tsf
  	  where sns_number= ts.sns_number
  	  limit 0, 1) sns_file_system_name 
          from tbl_sns ts
          left join tbl_sns_like tsl
          on ts.sns_number = tsl.sns_number
          where ts.member_number = #{memberNumber}
          group by ts.sns_number, ts.sns_title, ts.sns_date, ts.sns_view_cnt
          order by ts.sns_number desc
          limit #{startRow}, #{rowCount}
	</select>

       <!-- sns store탭 게시글 불러오기 -->
	<select id="storePostInfo" parameterType="map" resultType="SnsStoreVO">
		select ts.store_number , ts.store_title as storeTitle, ts.store_date as
		storeDate, ts.store_view_cnt as storeViewCnt,
		count(tsl.store_number) as likeCnt,
		(select store_file_system_name  from tbl_store_file tsf
  	 	where store_number= ts.store_number
  	 	limit 0, 1) store_file_system_name 
		from tbl_store ts
		left join tbl_store_like tsl
		on ts.store_number = tsl.store_number
		where ts.member_number = #{memberNumber}
		group by ts.store_number , ts.store_title , ts.store_date ,
		ts.store_view_cnt
		order by ts.store_date desc
	</select>
````

</div>
</details>

<details>
<summary>SnsDAO.java</summary>
<div markdown="">

````java
        // 게시글 전체 조회
	public List<SnsVO> selectAll(int memberNumber) {
		return sqlSession.selectList("sns.selectAll", memberNumber);
	}
	
	// SNS 헤더 부분 회원 정보
	public SnsHeaderVO memberInfo(int memberNumber) {
		return sqlSession.selectOne("sns.memberInfo", memberNumber);
	}
	
	// 게시글 hover시에 나오는 정보
	public List<SnsPostInfoVO> snsPostInfo(Map<String, Integer> pageMap) {
		return sqlSession.selectList("sns.snsPostInfo", pageMap);
	}

	// 스토어 게시글 수 토탈
	public int getStoreTotal(int memberNumber) {
		return sqlSession.selectOne("sns.getStoreTotal", memberNumber);
	}
	
	// 스토어 게시글 hover시에 보이는 내용
	public List<SnsStoreVO> storePostInfo(Map<String, Integer> pageMap){
		return sqlSession.selectList("sns.storePostInfo", pageMap);
	}
	

````
</div>
</details>


<details>
<summary>mySns.jsp</summary>
<div markdown="">

````java
       <!-- SNS계정 정보 -->
<div id="main-part">
  <div class="info-part">
    <div class="profile-img-wrap">
      <!-- 프로필 이미지 wrap -->
      <div class="profile-img-box">
        <img class="profile-img"
          src="${pageContext.request.contextPath}/upload/${snsMemberInfo.getChannelFileSystemName()}" />
      </div>
      <!-- 프로필 이미지 wrap 끝 -->
    </div>
    <div class="info-user">
      <!-- 멤버 이름 -->
      <div class="member-name-box">
        <input type="hidden" id="hostMemberNumber" value="${snsMemberInfo.getMemberNumber()}">
        <div class="name-follow">
          <h2 class="info-name">
            <c:out value="${snsMemberInfo.getChannelName()}"></c:out>
          </h2>
          <c:if test="${sessionScope.memberNumber != snsMemberInfo.getMemberNumber()}">
            <div class="follow-btn-box">
              <c:choose>
                <c:when test="${ifFollowed eq 'follow'}">
                  <button class="following-btn">
                    팔로잉
                    <span class="material-symbols-outlined"> check </span>
                  </button>
                </c:when>
                <c:otherwise>
                  <button class="follow-btn">팔로우</button>
                </c:otherwise>
              </c:choose>
            </div>
          </c:if>
        </div>
        <c:if test="${sessionScope.memberNumber == snsMemberInfo.getMemberNumber()}">
          <div class="post-writing-box">
            <a href="/sns/snsWrite.sn">
              <button class="sns-writing-btn">SNS 글 작성</button>
            </a>
            <a href="/store/storeWrite.st">
              <button class="store-writing-btn">스토어 글 작성</button>
            </a>
          </div>
          <div class="profile-edit-path-box">
            <a href="${pageContext.request.contextPath}/member/mypageOk.me">
              <button class="profile-edit-path-btn">프로필 편집</button>
            </a>
          </div>
        </c:if>
      </div>
      <div class="member-cnt">
        <div class="post-cnt-box">
          게시물
          <span class="post-cnt">
            <c:out value="${snsMemberInfo.getSnsCount()}"></c:out>
          </span>
        </div>
        <div class="follower-cnt-box">
          팔로워
          <span class="follower-cnt">
            <c:out value="${snsMemberInfo.getToCount()}"></c:out>
          </span>
        </div>
        <div class="following-cnt-box">
          팔로우
          <span class="following-cnt">
            <c:out value="${snsMemberInfo.getFromCount()}"></c:out>
          </span>
        </div>
      </div>
      <div class="member-info-msg-box">
        <span>
          <c:out value="${snsMemberInfo.getChannelComment()}"></c:out>
        </span>
      </div>
    </div>
  </div>
</div>

// 게시글 전체 조회
<section id="post">
  <ul class="list-box">
    <li class="slide-part">
      <div class='snsList'>
        <input class="realEndPage" type="hidden" value="${realEndPage}">
        <c:choose>
          <c:when test="${not empty snsPostInfo}">
            <c:forEach var="sns" items="${snsPostInfo}" varStatus="loopStatus">
              <c:if test="${loopStatus.index % 3 == 0}">
                <div class="post-section"></div>
              </c:if>
              <div class="post-part">
                <input class="snsNumber" type="hidden" value="${sns.getSnsNumber()}">
                <input class="storeNumber" type="hidden" value="${store.getStoreNumber()}">
                <img class="post-image" src="/upload/${sns.getSnsFileSystemName()}" />
                <div class="post-info">
                  <div class="post-name-box">
                    <span class="post-name">
                      <c:out value="${sns.getSnsTitle()}"></c:out>
                    </span>
                  </div>
                  <div class="date-like-wrap">
                    <div class="post-date-box">
                      <span class="post-date">
                        <c:out value="${sns.getSnsDate()}"></c:out>
                      </span>
                    </div>
                    <div class="post-like-cnt-box">
                      <span class="heart">♥</span>
                      <span class="like-cnt">
                        <c:out value="${sns.getLikeCnt()}"></c:out>
                      </span>
                    </div>
                    <div class="post-view-cnt-box">
                      <span class="material-symbols-outlined">visibility</span>
                      <span class="view-cnt">
                        <c:out value="${sns.getSnsViewCnt()}"></c:out>
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </c:forEach>
          </c:when>
        </c:choose>
      </div>
    </li>
  </ul>
</section>


````

</div>
</details>


<details>
<summary>mySns.js</summary>
<div markdown="">

````java
// 이미지 클릭 했을 때 모달 창 띄우기 (SNS 와 스토어 탭의 모달이 구분 되어 있어서 네비 중 선택 되어 있는 카테고리의 모달을 불러오기 위해 CSS 색으로 카테고리 설정)
$('.snsList').on('click', $('.post-part') ,function(){
	if($('#store').css('color') ==  'rgb(42, 197, 198)'){
		 $(".s-post-modal").css("display", "flex");

  		$(".s-modal-background").css("display", "inline-block");
	} else {
		$(".modal-box").css("display", "flex");

		$(".modal-background").css("display", "inline-block");
	}
});

// 게시글 리스트 반복 생성 js 코드
function showSnsList(result) {
	$(".snsList").html('');
	if (result.list.length == 0) {
		$('.snsList').append(`
			<div>
				<h1>아직 등록된 게시글이 없습니다!</h1>
			</div>
		`);
	} else {
		for (let i = 0; i < result.list.length; i++) {
			if (i % 3 == 0) {
				$('.snsList').append(`
					<div class="post-section">
				`);
			}

			$('.snsList').append(`
				<div class="post-part">
					<input class="snsNumber" type="hidden" value="${result.list[i].snsNumber}"> 
					<img class="post-image" src="/upload/${result.list[i].snsFileSystemName}" />
					<div class="post-info">
						<div class="post-name-box">
							<span class="post-name"> 
								${result.list[i].snsTitle}
							</span>
						</div>
						<div class="date-like-wrap">
							<div class="post-date-box">
								<span class="post-date"> 
									${result.list[i].snsDate}
								</span>
							</div>
							<div class="post-like-cnt-box">
								<span class="heart">♥</span>
								<span class="like-cnt"> 
									${result.list[i].likeCnt}
								</span>
							</div>
							<div class="post-view-cnt-box">
								<span class="material-symbols-outlined"> visibility </span>
								<span class="view-cnt"> 
									${result.list[i].snsViewCnt}
								</span>
							</div>
						</div>
					</div>
				</div>
			`);

			if (i % 3 == 2) {
				$('.snsList').append(`
					</div>
				`);
			}
		}
	}
}

// 게시글 클릭시 보여지는 정보들 form이 들어가있는 val들은 게시글 수정을 위해 담아두었다. 
$('.snsList').on('click', function() {
  if ($('#store').css('color') ==  'rgb(42, 197, 198)') {
    $.ajax({
      url: "/sns/snsStoreReadOk.sn",
      type: 'get',
      dataType: 'json',
      data: { storeNumber: storeNumber },
      success: function(result) {
        showStorePost(result);
        showStoreContent(result);
        showLike(result);
        $('.formStoreTitle').val(result.list.storeTitle);
        $('.formStoreContent').val(result.list.storeContent);
        $('.formStoreNumber').val(storeNumber);
        $('.formStorePrice').val(result.list.storePrice);
        $('.hashtagName').val(result.list.hashtagName);
        $('.hashtagNumber').val(result.list.hashtagNumber);
      }
    });
  
    $.ajax({
      url: '/sns/snsStoreFileReadOk.sn',
      type: 'get',
      dataType: 'json',
      data: { storeNumber : storeNumber },
      success: function(result) {
        showStoreFile(result);
      },
      error: function(a, b, c) {
        console.log(c);
      }
    });
  } else {
    currentIdx = 0;
    $.ajax({
      url: '/sns/snsReadOk.sn',
      type: 'get',
      dataType: 'json',
      data: {
        snsNumber: snsNumber,
        memberNumber: memberNumber,
      },
      success: function(result) {
        showSnsLikeDate(result);
        showPostContent(result);
        $('.formSnsTitle').val(result.list.snsTitle);
        $('.formSnsContent').val(result.list.snsContent);
        $('.formSnsNumber').val(snsNumber);
      },
      error: function(a, b, c) {
        console.log(c);
      }
    });
  
    $.ajax({
      url: '/sns/snsFileReadOk.sn',
      type: 'get',
      dataType: 'json',
      data: { snsNumber: snsNumber },
      success: function(result) {
        showSnsFile(result);
      },
      error: function(a, b, c) {
        console.log(c);
      }
    });
  }
});

````
</div>
</details>


<details>
<summary>SnsOkController.java</summary>
<div markdown="">

````java
		// sns 게시글 전체 조회
		List<SnsVO> snsVO = snsDAO.selectAll(memberNumber);
		req.setAttribute("sns", snsVO);

		// sns memberInfo
		snsHeaderVO = snsDAO.memberInfo(memberNumber);
                req.setAttribute("snsMemberInfo", snsHeaderVO);
    
                // sns 게시글 읽기
                snsPostVO = snsDAO.showSnsPost(Integer.parseInt(req.getParameter("snsNumber")));
                Gson gson = new Gson();
                
                // 좋아요 정보 담을 변수
                String ifLiked = "";
      
                JsonObject liked = new JsonObject();
                liked.add("list", JsonParser.parseString(gson.toJson(snsPostVO)));

                // 좋아요 확인을 위한 map 생성
                Map<String, Integer> map = new HashMap<>();
                map.put("snsNumber", Integer.parseInt(req.getParameter("snsNumber")));
                map.put("memberNumber", (Integer)session.getAttribute("memberNumber"));

                // 좋아요 누른 게시글인지 확인
                if(snsDAO.liked(map) != 0) {
                     ifLiked = "like";
                }

                liked.addProperty("likeTest", ifLiked);
                liked.addProperty("channelFileSystemName", reportDAO.profileImg(req.getParameter("memberId")));

                resp.setContentType("application/json; charSet=utf-8");

                PrintWriter out = resp.getWriter();
                out.print(liked.toString());
                out.close();


````

</div>
</details>