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

        <!-- 전체 sns 게시글 수 가져오기 -->
	<select id="getTotal" parameterType="_int" resultType="_int">
		select count(sns_number) from tbl_sns ts
		where member_number = #{memberNumber}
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
<summary>SNS 게시글 모달 mySns.jsp</summary>
<div markdown="">

````java
<div class="modal-box">
  <div class="modal-background"></div>
  <div class="report-path">
    <div class="report-msg">
      <h1>신고 사유를 작성해주세요.</h1>
    </div>
      <div class="report-content-box">
        <div class="report-title">
          <input type="text" id="reportTitle" placeholder="제목을 입력해주세요."/>
        </div>
        <div class="report-content">
          <textarea name="reportContent" id="report-content" placeholder="신고 사유를 500자 이내로 작성해주세요." ></textarea>
        </div>
        <div class="report-btn">
          <button type="submit">작성 완료</button>
        </div>
      </div>
  </div>
  <div id="modal">
    <div class="slides-wrap">
      <ul class="slide-box">
      </ul>
      <div class="btn-box">
        <!-- 이전 이미지보기와 다음 이미지보기 버튼 -->
        <button class="post-img-prev">&lt</button>
        <button class="post-img-next">&gt</button>
      </div>
    </div>
    <!-- 모달 댓글창 영역 -->
    <div class="comment-container">
      <!-- 게시글 작성자 프로필 박스 -->
      <div class="host-profile">
        <div class="host-profile-img-box">
          <a href="#"> 
            <img class="host-profile-img" src="/upload/${snsMemberInfo.getChannelFileSystemName()}" alt="" />
          </a>
        </div>
        <div class="host-name-box">
          <span class="host-name"> 
            <c:out value="${snsMemberInfo.getChannelName()}"></c:out>
          </span>
        </div>
        <!-- 프로필 박스 끝 -->
      </div>
      <!-- 모달 댓글 영역 -->
      <div class="comment-list">
        <div class="host-comment-content-wrap">
          <span class="host-comment-content"></span>
        </div>
        <div class="comment">
        </div>
      </div>
      <!-- 모달 좋아요, 게시일 -->
      <div class="modal-like-date">
        <div class="like-wrap">
          <img class="before-like-btn" src="https://cdn.loud.kr/prod/LOUD_IMG/designer/new/heart-gray-fill.png" alt="heart" />
          <!-- 임시 좋아요 수 -->
          <div class="like-cnt"></div>
          개
        </div>
        <div class="post-date"></div>
      </div>
      <div class="mini-post-content">
        <input class="comment-box" type="text" id= "commentContent" placeholder="댓글을 입력해 주세요" />
        <input type="hidden" class="memberNumber" value="${sessionScope.memberNumber}" />
        <button type="submit" class="submit">게시</button>
      </div>
    </div>
  </div>
  <div id="modal-btn-box-wrap">
    <!-- @@@@@ 프로필 버튼 @@@@ -->
    <div class="modal-profile-btn-box">
      <div class="modal-profile-btn modal-btn-box">
        <a href="/sns/snsOk.sn?memberNumber=${snsMemberInfo.getMemberNumber()}" class="author-info">
          <div class="author-img-back"></div>
          <div class="author-profile">
            <img class="author-profile-img" src="/upload/${snsMemberInfo.getChannelFileSystemName()}" alt="" />
          </div>
        </a>
        <span class="modal-btn-list">프로필</span>
      </div>
    </div>
    <!-- 팔로우 버튼 -->
    <c:if test="${sessionScope.memberNumber != snsMemberInfo.getMemberNumber()}">
      <div class="modal-follow-btn-box modal-btn-box">
        <input class="memberNumberFrom" type="hidden" value="${sessionScope.memberNumber}">
        <input class="memberNumberTo" type="hidden" value="${snsMemberInfo.getMemberNumber()}"/>
        <button type="button" class="modal-follow-btn btn-color" id="modal-btn">
          <c:choose>
            <c:when test="${ifFollowed eq 'follow'}">
              <span class="material-symbols-outlined done">done</span>
            </c:when>
            <c:otherwise>
              <span class="material-symbols-outlined add">add</span> 
            </c:otherwise>
          </c:choose>
        </button>
        <span class="modal-btn-list">팔로우</span>
      </div>
    </c:if>
    <c:if test="${sessionScope.memberNumber == snsMemberInfo.getMemberNumber()}">
      <!-- 수정하기 버튼  -->
      <div class="modal-edit-btn-box modal-btn-box">
        <form action="/sns/snsWrite.sn" method="post">
          <input type="hidden" name="snsTitle" class="formSnsTitle">
          <input type="hidden" name="snsContent" class="formSnsContent">
          <input type="hidden" name="snsNumber" class="formSnsNumber">
          <button type="submit" class="modal-edit-btn btn-color" id="modal-btn">
            <span class="material-symbols-outlined">edit</span>
          </button>
        </form>
        <span class="modal-btn-list">수정하기</span>
      </div>
      <!-- 삭제하기 버튼 -->
      <div class="modal-delete-btn-box modal-btn-box">
        <a href="/sns/snsOk.sn">
          <button type="button" class="modal-delete-btn btn-color" id="modal-btn">
            <span class="material-symbols-outlined">delete</span>
          </button>
        </a>
        <span class="modal-btn-list">삭제하기</span>
      </div>
    </c:if>
    <!-- 신고하기 버튼  -->
    <c:if test="${sessionScope.memberNumber != snsMemberInfo.getMemberNumber()}">
      <div class="modal-report-btn-wrap modal-btn-box">
        <button type="button" class="modal-report-btn report-btn-color" id="modal-btn">
          <span class="material-symbols-outlined">error</span>
        </button>
        <span class="modal-btn-list">신고하기</span>
      </div>

````
</div>
</details>

<details>
<summary>mySns.js</summary>
<div markdown="">

````java
// 신고하기 기능
$('.report-btn').on('click', function(){
	$.ajax({
		url: '/sns/snsReportOk.sn',
		type: 'get',
		data: {
			reportNumber: snsNumber,
			reportTitle: $('#reportTitle').val(),
			reportContent: $('#report-content').val()
		}
	});
});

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

````
</div>
</details>