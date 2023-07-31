# 📌 SNS 게시글 상세보기
- 사이드바 버튼을 통한 프로필 조회 및 게시글 수정 삭제
- 최대 이미지 개수 10개 슬라이드 구현
- 댓글 기능 구현

# 💻 code
<details>
<summary>SnsMapper.xml</summary>
<div markdown="">

````java
        // 게시글 사진 불러오기
       	<select id="snsFile" parameterType="_int" resultType="string">
		select sns_file_system_name, sns_number from tbl_sns_file 
		where sns_number = #{snsNumber}
	</select>

        // SNS 댓글 리스트
        <select id="snsCommentList" parameterType="_int" resultType="SnsCommentVO">
		select ts.sns_number , tsc.sns_comment_number , tsc.sns_comment_content ,
		tm.member_nickname , tc.channel_name  ,tsc.member_number ,
		tsc.sns_comment_date,
		tcf.channel_file_system_name 
		from tbl_sns ts left join tbl_sns_comment tsc
		on ts.sns_number = tsc.sns_number
		left join tbl_member tm
		on tsc.member_number = tm.member_number
		left join tbl_channel tc
		on tm.member_number = tc.member_number
		left join tbl_channel_file tcf 
		on tc.channel_number = tcf.channel_number 
		where ts.sns_number = #{snsNumber}
	</select>
````

</div>
</details>

<details>
<summary>mySns.js</summary>
<div markdown="">

````java
// 모달 게시글 댓글 조회
function showPostComment(result) {
  $('.comment').html('');
  let text = '';
  for (let i = 0; i < result.list.length; i++) {
    if (snsNumber == result.list[i].snsNumber && result.list[i].snsCommentNumber != 0) {
      text += `
        <div class="comment-wrap">
          <div class="comment-member-info-box">
            <div class="comment-member-info">
              <div class="comment-member-profile">
                <a href="/sns/snsOk.sn?memberNumber=${result.list[i].memberNumber}" class="comment-member-img">
                  <img class="comment-profile-img" src="/upload/${result.list[i].channelFileSystemName}" alt="" />
                </a> 
              </div>
              <div class="comment-member-name-wrap">
                <a href="/sns/snsOk.sn?memberNumber=${result.list[i].memberNumber}" class="comment-member-name"> 
                  ${result.list[i].channelName}
                </a>
              </div>
            </div>
      `;

      if (memberNumber == result.list[i].memberNumber) {
        text += `
          <div class="comment-option">
            <button class="comment-edit" type="button" data-number="${result.list[i].snsCommentNumber}">수정</button>
            <button class="comment-delete" type="button" data-number="${result.list[i].snsCommentNumber}">삭제</button>
          </div>
          <div class="comment-edit-option">
            <button class="comment-modify" type="button" data-number="${result.list[i].snsCommentNumber}">수정 완료</button>
          </div>
        `;
      }

      text += `
          </div>
          <div class="comment-content-wrap">
            <span class="comment-content"> 
              ${result.list[i].snsCommentContent}
            </span>
          </div>
          <div class="comment-date">
            <span> 
              ${result.list[i].snsCommentDate}
            </span>
          </div>
        </div>
      `;
    }
  }
  $('.comment').html(text);
}

````
</div>
</details>

<details>
<summary>SnsDAO.java</summary>
<div markdown="">

````java
        // sns 댓글 리스트
	public List<SnsCommentVO> snsCommentList(Map<String, Integer> pageMap){
		return sqlSession.selectList("sns.snsCommentList", pageMap);
	}
        
        // sns 사진 가져오기
	public List<String> snsFile(int snsNumber) {
		return sqlSession.selectList("sns.snsFile", snsNumber);
	}

````

</div>
</details>

<details>
<summary>SnsCommnetController.java</summary>
<div markdown="">

````java
HttpSession session = req.getSession();
SnsDAO snsDAO = new SnsDAO();

int snsNumber = Integer.parseInt(req.getParameter("snsNumber"));

List<SnsCommentVO> snsComment = snsDAO.snsCommentList(snsNumber);

Gson gson = new Gson();

JsonArray showCommentList = new JsonArray();

    snsComment.stream()
    .map(gson::toJson)
    .map(JsonParser::parseString)
    .forEach(showCommentList::add);

JsonObject result = new JsonObject();
result.add("list", JsonParser.parseString(showCommentList.toString()));

resp.setContentType("application/json; charSet=utf-8");

PrintWriter out = resp.getWriter();
out.print(result.toString());
out.close();

````

</div>
</details>

<details>
<summary>SnsFileController.java</summary>
<div markdown="">

````java
              SnsDAO snsDAO = new SnsDAO();
		SnsFileDTO snsFileDTO = new SnsFileDTO();
		List<String> snsFile = snsDAO.snsFile(Integer.parseInt(req.getParameter("snsNumber")));
	     
	      Gson gson = new Gson();
	    
	      JsonArray snsFileList = new JsonArray();
	      
	    
	      resp.setContentType("application/json; charSet=utf-8");
	      
	      
	      PrintWriter out = resp.getWriter();
	      out.print(JsonParser.parseString(gson.toJson(snsFile)));
	      out.close();
````

</div>
</details>

# 📷 View
<details>
<summary>Image</summary>
<div markdown="">
<img width="638" alt="SNS게시글상세보기" src="https://github.com/pandang-project/pandang/assets/126428434/005e2ba7-934d-47a2-937e-bc1b38a11050">
</div>
</details>