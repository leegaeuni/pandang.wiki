# 📌 SNS 페이지
- Session의 값을 조회해서 자신의 페이지면 프로필 편집, 게시글 작성 버튼 활성화 & 자신 페이지가 아닐 시 팔로우 버튼 활성화
- Ajax를 이용하여 게시글 & 스토어 탭을 통한 페이지 회원의 작성 게시글 조회 
- 비동기 통신을 활용한 페이징 처리
- 게시글 클릭시 해당 게시글 상세보기로 이동

# 💻 code
<details>
<summary>SnsDAO.xml</summary>
<div markdown="">

````java
package com.pandang.app.sns.dao;

import java.util.List;
import java.util.Map;

import org.apache.ibatis.session.SqlSession;

import com.mybatis.config.MyBatisConfig;
import com.pandang.app.member.vo.MemberVO;
import com.pandang.app.report.sns.dto.ReportSnsDTO;
import com.pandang.app.report.store.dto.ReportStoreDTO;
import com.pandang.app.sns.comment.dto.SnsCommentDTO;
import com.pandang.app.sns.comment.vo.SnsCommentVO;
import com.pandang.app.sns.comment.vo.SnsStoreCommentVO;
import com.pandang.app.sns.dto.SnsDTO;
import com.pandang.app.sns.vo.SnsFollowVO;

import com.pandang.app.sns.vo.SnsHeaderVO;
import com.pandang.app.sns.vo.SnsPostInfoVO;
import com.pandang.app.sns.vo.SnsPostVO;
import com.pandang.app.sns.vo.SnsStoreVO;
import com.pandang.app.sns.vo.SnsVO;

public class SnsDAO {
	public SqlSession sqlSession;
	
	public SnsDAO() {
		sqlSession = MyBatisConfig.getSqlSessionFactory().openSession(true);
	}
	
	// 세션에 있는 프로필 이미지 조회
	public String sessionProfileImg(int memberNumber) {
		return sqlSession.selectOne("sns.sessionProfileImg", memberNumber);
	}
	
	// 게시글 전체 조회
	public List<SnsVO> selectAll(int memberNumber) {
		return sqlSession.selectList("sns.selectAll", memberNumber);
	}
	
	// SNS 회원 정보
	public SnsHeaderVO memberInfo(int memberNumber) {
		return sqlSession.selectOne("sns.memberInfo", memberNumber);
	}
	
	// 게시글 hover시에 나오는 정보
	public List<SnsPostInfoVO> snsPostInfo(Map<String, Integer> pageMap) {
		return sqlSession.selectList("sns.snsPostInfo", pageMap);
	}
	
	// sns 댓글 리스트
	public List<SnsCommentVO> snsCommentList(Map<String, Integer> pageMap){
		return sqlSession.selectList("sns.snsCommentList", pageMap);
	}
	
	// sns 게시글 토탈
	public int getTotal(int memberNumber) {
		return sqlSession.selectOne("sns.getTotal", memberNumber);
	}
	
	// sns 게시글 읽기
	public SnsPostVO showSnsPost(int snsNumber){
		return sqlSession.selectOne("sns.showSnsPost", snsNumber);
	}
	
	// sns 조회수 업데이트
	public void updateSnsViewCnt(int snsNumber) {
		sqlSession.update("sns.updateSnsViewCnt", snsNumber);
	}
	
	// 스토어 조회수 업데이트
	public void updateStoreViewCnt(int storeNumber) {
		sqlSession.update("sns.updateStoreViewCnt", storeNumber);
	}
	
	// 좋아요 확인
	public int liked(Map<String,Integer> map) {
		return sqlSession.selectOne("sns.liked", map);
	}
	
	// sns 좋아요 수 업데이트
	public void updateSnsLikeCnt(SnsDTO snsDTO) {
		sqlSession.insert("sns.updateSnsLikeCnt", snsDTO);
	}
	
	// sns 좋아요 수 삭제
	public void deleteSnsLikeCnt(SnsDTO snsDTO) {
		sqlSession.delete("sns.deleteSnsLikeCnt", snsDTO);
	}
	
	// 팔로우 정보 확인
	public int followed(Map<String,Integer> map) {
		return sqlSession.selectOne("sns.followed", map);
	}
	
	// sns 팔로우 업데이트
	public void updateSnsFollow(SnsFollowVO snsFollowVO) {
		sqlSession.insert("sns.updateSnsFollow", snsFollowVO);
	}
	
	// sns 팔로우 삭제
	public void deleteSnsFollow(SnsFollowVO snsFollowVO) {
		sqlSession.delete("sns.deleteSnsFollow", snsFollowVO);
	}
	
	// sns 게시글 삭제
	public void deleteSnsPost(int snsNumber) {
		sqlSession.delete("sns.deleteSnsPost", snsNumber);
	}
	
	// 게시글 삭제를 위한 좋아요 삭제
	public void deleteSnsLikeFromHost(int snsNumber) {
		sqlSession.delete("sns.deleteSnsLikeFromHost", snsNumber);
	}
	// 게시글 삭제를 위한 사진 삭제
	public void deleteSnsFileFromHost(int snsNumber) {
		sqlSession.delete("sns.deleteSnsFileFromHost", snsNumber);
	}
	
	// 게시글 삭제를 위한 댓글 삭제
	public void deleteSnsCommentFromHost(int snsNumber) {
		sqlSession.delete("sns.deleteSnsCommentFromHost", snsNumber);
	}
	
	// 게시글 삭제를 위한 신고내역 삭제
	public void deleteSnsReportFromHost(int snsNumber) {
		sqlSession.delete("sns.deleteSnsReportFromHost", snsNumber);
	}
	
	// 스토어 게시글 삭제
	public void deleteStorePost(int storeNumber) {
		sqlSession.delete("sns.deleteStorePost", storeNumber);
	}
	// 게시글 삭제를 위한 좋아요 삭제
	public void deleteStoreLikeFromHost(int storeNumber) {
		sqlSession.delete("sns.deleteStoreLikeFromHost", storeNumber);
	}
	
	// 게시글 삭제를 위한 사진 삭제
	public void deleteStoreFileFromHost(int storeNumber) {
		sqlSession.delete("sns.deleteStoreFileFromHost", storeNumber);
	}
	
	// 게시글 삭제를 위한 스토어 댓글 삭제
	public void deleteStoreCommentFromHost(int storeNumber) {
		sqlSession.delete("sns.deleteStoreCommentFromHost", storeNumber);
	}
	
	// 게시글 삭제를 위한 장바구니 내역 삭제
	public void deleteStoreBasketFromHost(int storeNumber) {
		sqlSession.delete("sns.deleteStoreBasketFromHost", storeNumber);
	}
	
	// 게시글 삭제를 위한 구매내역 삭제
	public void deleteStoreBuyFromHost(int storeNumber) {
		sqlSession.delete("sns.deleteStoreBuyFromHost", storeNumber);
	}
	
	// 게시글 삭제를 위한 스토어 신고내역 삭제
	public void deleteStoreReportFromHost(int storeNumber) {
		sqlSession.delete("sns.deleteStoreReportFromHost", storeNumber);
	}
	
	// sns 댓글 추가
	public void snsCommentInsert(SnsCommentVO snsCommentVO){
		sqlSession.insert("sns.snsCommentInsert", snsCommentVO);
	}
	
	// sns 댓글 삭제
	public void snsCommentDelete(int snsCommentNumber) {
		sqlSession.delete("sns.snsCommentDelete", snsCommentNumber);
	}

	// 댓글 수정 
	public void snsCommentUpdate(SnsCommentDTO snsCommentDTO) {
		sqlSession.update("sns.snsCommentUpdate", snsCommentDTO);
	}
	
	// sns 사진 가져오기
	public List<String> snsFile(int snsNumber) {
		return sqlSession.selectList("sns.snsFile", snsNumber);
	}
	
	// 스토어 사진 가져오기
	public List<String> storeFile(int storeNumber) {
		return sqlSession.selectList("sns.storeFile", storeNumber);
	}
	
	// 스토어 게시글 수 토탈
	public int getStoreTotal(int memberNumber) {
		return sqlSession.selectOne("sns.getStoreTotal", memberNumber);
	}
	
	// 스토어 게시글 hover시에 보이는 내용
	public List<SnsStoreVO> storePostInfo(Map<String, Integer> pageMap){
		return sqlSession.selectList("sns.storePostInfo", pageMap);
	}
	
	// 스토어 게시글 헤더부분 정보
	public SnsStoreVO showStoreInfo(int storeNumber){
		return sqlSession.selectOne("sns.showStoreInfo", storeNumber);
	}
	
	// 스토어 게시글 좋아요 수 
	public int showStoreLikeCnt(int storeNumber) {
		return sqlSession.selectOne("sns.showStoreLikeCnt", storeNumber);
	}
	
	// 스토어 게시글 댓글 수 
	public int showStoreCommentCnt(int storeNumber) {
		return sqlSession.selectOne("sns.showStoreCommentCnt", storeNumber);
	}
	
	// 스토어 게시글 댓글 리스트
	public List<SnsStoreCommentVO> snsStoreCommentList(Map<String, Integer> pageMap){
		return sqlSession.selectList("sns.snsStoreCommentList", pageMap);
	}
	
	// 스토어 댓글 추가
	public void snsStoreCommentInsert(SnsStoreCommentVO snsStoreCommentVO){
		sqlSession.insert("sns.snsStoreCommentInsert", snsStoreCommentVO);
	}
	
	// 스토어 댓글 삭제
	public void snsStoreCommentDelete(int storeCommentNumber) {
		sqlSession.delete("sns.snsStoreCommentDelete", storeCommentNumber);
	}
	
	// 스토어 게시글 수정
	public void snsStoreCommentUpdate(SnsStoreCommentVO snsStoreCommentVO) {
		sqlSession.update("sns.snsStoreCommentUpdate", snsStoreCommentVO);
	}
	
	// 스토어 좋아요 업데이트
	public void updateStoreLikeCnt(SnsStoreVO snsStoreVO) {
		sqlSession.insert("sns.updateStoreLikeCnt", snsStoreVO);
	}
	
	// 스토어 좋아요 삭제
	public void deleteStoreLikeCnt(SnsStoreVO snsStoreVO) {
		sqlSession.delete("sns.deleteStoreLikeCnt", snsStoreVO);
	}
	
	// 스토어 좋아요 확인
	public int ifLiked(Map<String, Integer> pageMap) {
		return sqlSession.selectOne("sns.ifLiked", pageMap);
	}
	
	// 게시글 신고
	public void reportPost(ReportSnsDTO reportSnsDTO){
		sqlSession.insert("sns.reportPost", reportSnsDTO);
	}
	
	// 게시글 수정
	public void updatePost(SnsDTO snsDTO) {
		sqlSession.update("sns.updatePost", snsDTO);
	}
	
	// 스토어 게시글 신고
	public void reportStorePost(ReportStoreDTO reportStoreDTO){
		sqlSession.insert("sns.reportStorePost", reportStoreDTO);
	}
	
	// 게시글 작성자 가져오기
	public MemberVO getSnsWriter(int memberNumber) {
		return sqlSession.selectOne("member.snsWrite", memberNumber);
	}
	
	// 게시글 업로드
	public void snsWrite(SnsDTO snsDTO) {
		sqlSession.insert("sns.snsWrite", snsDTO);
	}
	
	// 게시글 전체 수
	public int getSequence() {
		return sqlSession.selectOne("sns.getSequence");
	}
}

````
</div>
</details>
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