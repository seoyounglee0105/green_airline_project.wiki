<br><br>
## ✈️ 프로젝트 소개 순서
<details>
<summary> 👉🏻 Contents  </summary>
  
- [🚀 프로젝트 개요]
- [🎮 기술 스택]
  - [✨ Front-End]
  - [💻 Back-End]
  - [ 협업툴]
- [🚀 서비스 소개]
- [🚀 주요기능]
  - [항공권 예매 및 환불]
  - [마일리지 샵 구매 및 환불]
  - [외부 API를 활용한 로그인, 결제 기능]
  - [네이버 이메일 SMTP 프로토콜을 활용한 기프티콘 발송]
- [🚀 프로젝트 합성 이미지]

</details>

## 



## 🚀 프로젝트 개요
- *모든 팀원이 풀스택으로 개발에 참여했으며, 주 포지션은 아래와 같습니다.*
<br>

|   Name   | 이서영 | 강민정 | 이치승 | 정다운 
| :------: | --- | --- | --- | --- |
| Position | 팀장 & 예약기능 | 여행준비관련기능 | 여행일지 관련 기능 | 마일리지 관련 기능 | Backend & UI |

- 프로젝트 기간: 2023년 5월 15일 ~ 2023년 6월 7일
- 소개 및 시연 영상: 




<br> 

## 🎮 기술 스택

### ✨ Front-End

<details>
    <summary>⚡️ FE 자세히 살펴보기</summary>
    <ul>
        <li>bootstrap : 4.6.2 </li>
        <li>HTML5 </li>
        <li>CSS3 </li>
        <li>JavaScript : 1.16.1 </li>
        <li>JQuery : 3.6.4 </li>
        <li>Chart.js </li>
        <li>summernote : 0.8.18 </li>
    </ul>
</details>

### 💻 Back-End

<details>
      <summary>⚡️ BE 자세히 살펴보기</summary>
      <ul>
          <li>springboot : 4.18.0 </li>
          <li>MySQL : 8.0.32 </li>
          <li>jdk : 11.0.17 </li>
          <li>lombok </li>
          <li>MyBatis </li>
          <li>JSP </li>
          <li>BCrypt HASH </li>
          <li>H2 </li>
          <li>Apache Tomcat : 9.0 </li>
      </ul>
  </details>
  

### 🙌🏻 Collaboration
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=Jira&logoColor=white"/> <img src="https://img.shields.io/badge/SpringBoot-6DB33F?style=flat&logo=Slack&logoColor=white"/> <img src="https://img.shields.io/badge/Github-181717?style=flat&logo=Github&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=Notion&logoColor=white"/> <img src="https://img.shields.io/badge/Char.js-FF6384?style=flat&logo=Notion&logoColor=white"/> <img src="https://img.shields.io/badge/Eclipse-2C2255?style=flat&logo=Notion&logoColor=white"/> <img src="https://img.shields.io/badge/Jira-0052CC?style=flat&logo=Notion&logoColor=white"/> <br><img src="https://img.shields.io/badge/JQuery-0769AD?style=flat&logo=Notion&logoColor=white"/> <img src="https://img.shields.io/badge/Gradle-02303A?style=flat&logo=Notion&logoColor=white"/> <img src="https://img.shields.io/badge/Tomcat-F8DC75?style=flat&logo=Notion&logoColor=white"/> <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=Notion&logoColor=white"/> <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=Notion&logoColor=white"/> <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=Notion&logoColor=white"/>

<br>


## 🚀 프로젝트 소개

> 저희 팀은 가장 많은 기능을 구현하기 위한 사이트가 무엇일까 고민하였습니다.
> 항공권 예매, 좌석 선택, 마일리지 샵, 결제 및 환불, 외부 API 등
> 핵심 기능을 가장 많이 구현할 수 있는 항공권 예매 사이트를 선택하게 되었습니다.
> 저희 Green Air는 아시아나 항공, 대한항공을 벤치마킹하여 개발하였습니다.

<br>

## 🚀 주요기능 <member>

### 1️⃣ 회원가입

💬 *사이트 이용을 위한 고객 정보 기입*

<details>
<summary> 👉🏻 Contents  </summary>

<ul>
    <li>회원가입 Validation 처리 </li>
    <li>아이디 중복 확인 (AJAX 통신) </li>
    <li>비밀번호 암호화 처리 </li>
    <li>주소찾기 DAUM 우편번호 서비스 API </li>
    <li>비밀번호 확인(AJAX 통신)</li>
    <li>국가코드 API 활용 국적 가져오기</li>
</ul>
</details>


<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/78a6ef49-b65f-4076-8468-8ca468c549bf"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/dbfb5c41-385a-48ff-b90a-d338d62fb5ab"> </img>
<img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/60c14723-05e9-4f6f-99b9-ade5add2a872"> </img></td>
   </tr>
</table>

<details>
<summary> 👉🏻 join.jsp 회원가입  </summary>
  
```java
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>

<script src="//t1.daumcdn.net/mapjsapi/bundle/postcode/prod/postcode.v2.js"></script>
        <script>
	let gender = `${joinFormDto.gender}`;
</script>
<main>
	<div class="join--border--wrap">
		<div class="join--head--wrap">
			<h2>회원가입</h2>
			<p>회원이 되어 다양한 혜택을 경험해 보세요!</p>
		</div>
		<form action="/joinProc" method="post" id="join--form">
			<div class="join--all--wrap">
				<c:choose>
					<%-- validation에 걸려서 돌아왔을 때 --%>
					<c:when test="${joinFormDto != null}">
						<div class="join--id--class">
							아이디
							<div class="join--input--btn--class">
								<div style="position: relative;">
									<input type="text" name="id" id="member--id" value="${joinFormDto.id}" placeholder="7 ~ 20자">
									<button type="button" id="exists--id" class="btn btn--primary" style="position: absolute; right: 5px; top: -14px; width: 90px; height: 38px;">중복 확인</button>
									<div class="validation--check" style="font-size: 16px;">
										<c:if test="${idValid != null}">
										${idValid}
										</c:if>
									</div>
								</div>
							</div>
						</div>
					</c:when>
					<%-- 일반 회원가입 처리 --%>
					<c:otherwise>
						<div class="join--id--class">
							아이디
							<div class="join--input--btn--class">
								<div style="position: relative;">
									<input type="text" name="id" id="member--id" placeholder="7 ~ 20자">
									<button type="button" class="btn btn--primary" id="exists--id" style="position: absolute; right: 5px; top: -14px; width: 90px; height: 38px;">중복 확인</button>
								</div>
							</div>
						</div>
					</c:otherwise>
				</c:choose>

				<c:choose>
					<c:when test="${joinFormDto != null}">
						<div class="password--wrap">
							<div>
								비밀번호 <br> <input type="password" name="password" required="required" id="password" placeholder="7~20자">
							</div>
							<div class="validation--check">
								<c:if test="${passwordValid != null}">
									${passwordValid}
								</c:if>
							</div>
							<div style="margin-top: 20px">
								비밀번호 확인 <br> <input type="password" required="required" id="password--check">
							</div>
						</div>
					</c:when>
					<c:otherwise>
						<div class="password--wrap">
							<div>
								비밀번호 <br> <input type="password" name="password" required="required" id="password" placeholder="7~20자">
							</div>
							<div style="margin-top: 20px">
								비밀번호 확인 <br> <input type="password" required="required" id="password--check">
							</div>
						</div>
					</c:otherwise>
				</c:choose>
				<c:choose>
					<c:when test="${joinFormDto != null}">
						<div class="korName--wrap">
							한글 이름 <br> <input type="text" name="korName" required="required" value="${joinFormDto.korName}">
							<div class="validation--check">
								<c:if test="${korNameValid != null}">
							${korNameValid}
							</c:if>
							</div>
						</div>
					</c:when>
					<c:otherwise>
						<div class="korName--wrap">
							한글 이름 <br> <input type="text" name="korName" required="required">
						</div>
					</c:otherwise>
				</c:choose>

				<c:choose>
					<c:when test="${joinFormDto != null}">
						<div class="engName--wrap">
							영어 이름 <br> <input type="text" name="engName" required="required" value="${joinFormDto.engName}">
							<div class="validation--check">
								<c:if test="${engNameValid != null}">
							${engNameValid}
							</c:if>
							</div>
						</div>
					</c:when>
					<c:otherwise>
						<div class="engName--wrap">
							영어 이름 <br> <input type="text" name="engName" required="required">
						</div>
					</c:otherwise>
				</c:choose>

				<c:choose>
					<c:when test="${joinFormDto != null}">
						<div class="birthDate--wrap">
							생년월일 <input type="text" id="datepicker" name="birthDate" required="required" value="${joinFormDto.birthDate}">
							<div class="validation--check">
								<c:if test="${birthDateValid != null}">
							${birthDateValid}
							</c:if>
							</div>
						</div>
					</c:when>
					<c:otherwise>
						<div class="birthDate--wrap">
							생년월일 <input type="text" id="datepicker" name="birthDate" required="required">
						</div>
					</c:otherwise>
				</c:choose>

				<div>
					<c:choose>
						<c:when test="${joinFormDto != null}">
							<div class="gender--wrap">
								성별<br>
								<label><input type="radio" name="gender" value="M" required="required" value="${joinFormDto.gender}" class="gender--input">&nbsp;남성</label>
								<label><input type="radio" name="gender" value="F" required="required" value="${joinFormDto.gender}" class="gender--input">&nbsp;여성</label>
								<div class="validation--check">
									<c:if test="${genderValid != null}">
										${genderValid}
									</c:if>
								</div>
							</div>
						</c:when>
						<c:otherwise>
							<div class="gender--wrap">
								성별<br>
								<label><input type="radio" name="gender" value="M" required="required">&nbsp;남성</label>
								<label><input type="radio" name="gender" value="F" required="required">&nbsp;여성</label>
							</div>
						</c:otherwise>
					</c:choose>

				</div>
				<c:choose>
					<c:when test="${joinFormDto != null}">
						<div class="phoneNumber--wrap">
							휴대전화 <input type="text" name="phoneNumber" placeholder="010-0000-0000" required="required" value="${joinFormDto.phoneNumber}">
							<div class="validation--check">
								<c:if test="${phoneNumberValid != null}">
							${phoneNumberValid}
							</c:if>
							</div>
						</div>
					</c:when>
					<c:otherwise>
						<div class="phoneNumber--wrap">
							휴대전화 <input type="text" name="phoneNumber" placeholder="예:010-0000-0000" required="required">
						</div>
					</c:otherwise>
				</c:choose>

				<c:choose>
					<c:when test="${joinFormDto != null}">
						<div class="email--wrap">
							이메일 <input type="email" name="email" required="required" value="${joinFormDto.email}">
							<div class="validation--check">
								<c:if test="${emailValid != null}">
							${emailValid}
							</c:if>
							</div>
						</div>
					</c:when>
					<c:otherwise>
						<div class="email--wrap">
							이메일 <input type="email" name="email" required="required">
						</div>
					</c:otherwise>
				</c:choose>

				<c:choose>
					<c:when test="${joinFormDto != null}">
						<div style="position: relative;" class="address--wrap">
							주소 <input type="text" id="address" name="address" placeholder="주소" required="required" value="${joinFormDto.address}"> <input type="button" class="btn btn--primary"
								onclick="execDaumPostcode()" value="주소 찾기" required="required" style="position: absolute; right: -35px; top: 12px; width: 90px; height: 38px;"> <br> <input type="text" id="detailAddress"
								name="detailAddress" placeholder="상세주소">
							<div class="validation--check">
								<c:if test="${addressValid != null}">
							${addressValid}
							</c:if>
							</div>
						</div>
					</c:when>
					<c:otherwise>
						<div style="position: relative;" class="address--wrap">
							주소 <input type="text" id="address" name="address" placeholder="주소"> <input type="button" class="btn btn--primary" onclick="execDaumPostcode()" value="주소 찾기"
								style="position: absolute; right: -35px; top: 12px; width: 90px; height: 38px;"> <br> <input type="text" id="detailAddress" name="detailAddress" placeholder="상세주소">
						</div>
					</c:otherwise>
				</c:choose>

				<c:choose>
					<c:when test="${joinFormDto != null}">
						<div class="nationality--wrap">
							국적 <select name="nationality" required="required" id="join--nation--select">
								<c:forEach var="countryNm" items="${countryNm}">
									<option value="${countryNm}" <c:if test="${countryNm.equals(\'대한민국\')}"> selected </c:if>>${countryNm}</option>
								</c:forEach>
							</select>
						</div>
						<div class="validation--check">
							<c:if test="${nationalityValid != null}">
							${nationalityValid}
							</c:if>
						</div>
					</c:when>
					<c:otherwise>
						<div class="nationality--wrap">
							국적 <select name="nationality" required="required" id="join--nation--select">
								<c:forEach var="countryNm" items="${countryNm}">
									<option value="${countryNm}" <c:if test="${countryNm.equals(\'대한민국\')}"> selected </c:if>>${countryNm}</option>
								</c:forEach>
							</select>
						</div>
					</c:otherwise>
				</c:choose>


				<input type="hidden" name="grade">
				<div class="join--btn--wrap">
					<button type="submit" class="btn btn--primary" id="join--btn">회원가입</button>
					<button type="button" onclick="location.href='/'" class="btn btn--danger">취소</button>
				</div>
			</div>
		</form>
	</div>

	<script src="/js/join.js"></script>
</main>

<input type="hidden" name="menuName" id="menuName" value="">
<%@ include file="/WEB-INF/view/layout/footer.jsp"%>
```
</details>

<details>
<summary> 👉🏻 UserController.java 회원가입  </summary>
  
```java
       // 회원가입 (join.jsp에 회원가입 버튼으로 회원가입하는 경우 무조건 여기로 옴)
	@PostMapping("/joinProc")
	public String joinProc(@Validated JoinFormDto joinFormDto, Errors errors, Model model) {
		// 인증검사
		// post 요청시 넘어온 user 입력값에서 Validation에 걸리는 경우
		if (errors.hasErrors()) {
			// 회원가입 실패시 입력 데이터 유지
			model.addAttribute("joinFormDto", joinFormDto);

			// 회원가입 실패시 message 값들을 모델에 매핑해서 View로 전달
			Map<String, String> validateResult = userService.validateHandler(errors);

			// map.keySet() 모든 key값을 갖고 온다.
			// 그 갖고 온 키로 반복문을 통해 키와 에러 메세지로 매핑
			for (String key : validateResult.keySet()) {

				// ex) model.addAttribute("valid_id", "아이디는 필수 입력사항입니다.")
				model.addAttribute(key, validateResult.get(key));
			}
			ArrayList<String> countryNm = nationalityApi();
			model.addAttribute("countryNm", countryNm);
			// 에러가 발생했을 경우
			return "/user/join";
		}

		// 몰라 입력받은 id와 원래 있는 아이디가 같다면 회원가입 안 되도록 예외처리

		userService.createMember(joinFormDto);

		return "redirect:/login";
	}

	@GetMapping("/apiSocialJoin")
	public String apiSocialJoinPage(@RequestParam(name = "id") String id,
			@RequestParam(defaultValue = "none") String email, @RequestParam(defaultValue = "none") String gender,
			Model model) {

		ArrayList<String> countryNm = nationalityApi();
		model.addAttribute("countryNm", countryNm);

		model.addAttribute("id", id);
		model.addAttribute("email", email);
		model.addAttribute("gender", gender);

		int notCategory = 1;
		model.addAttribute("notCategory", notCategory);

		return "/user/socialJoin";
	}

	// 이거를 타게 하면 된다.
	@PostMapping("/apiSocialJoinProc")
	public String apiSocialJoinProc(@Validated SocialJoinFormDto socialJoinFormDto, Errors errors, Model model) {

		if (errors.hasErrors()) {
			// 회원가입 실패시 입력 데이터 유지
			model.addAttribute("socialJoinFormDto", socialJoinFormDto);

			// 회원가입 실패시 message 값들을 모델에 매핑해서 View로 전달
			Map<String, String> validateResult = userService.validateHandler(errors);

			// map.keySet() 모든 key값을 갖고 온다.
			// 그 갖고 온 키로 반복문을 통해 키와 에러 메세지로 매핑
			for (String key : validateResult.keySet()) {

				// ex) model.addAttribute("valid_id", "아이디는 필수 입력사항입니다.")
				model.addAttribute(key, validateResult.get(key));
			}
			ArrayList<String> countryNm = nationalityApi();
			model.addAttribute("countryNm", countryNm);
			// 에러가 발생했을 경우
			return "/user/socialJoin";
		}

		try {
			userService.createSocialMember(socialJoinFormDto);
		} catch (Exception e) {
			e.printStackTrace();
		}
		// 로그인이 된 채로 redirect가 되지 않음
		return "redirect:/";
	}

	// 국적 api
	public ArrayList<String> nationalityApi() {
		RestTemplate restTemplate = new RestTemplate();
		URI uri = null;

		try {
			uri = new URI(
					"http://apis.data.go.kr/1262000/CountryCodeService2/getCountryCodeList2?serviceKey=Cuo5MmMb2QEiC58RNfbyKZ3q7MF%2F5mvNSC%2FXcSI%2F9mkEK8Blx2zD5dULoP9UK0MaSi049JL%2BUmo7K%2FHXgEH9dQ%3D%3D&numOfRows=300&pageNo=1");
		} catch (URISyntaxException e) {
			e.printStackTrace();
		}

		ResponseEntity<NationDto> response = restTemplate.getForEntity(uri, NationDto.class);
		ArrayList<String> countryNm = new ArrayList<>();

		for (int i = 0; i < response.getBody().getData().size(); i++) {
			countryNm.add(response.getBody().getData().get(i).getCountryNm());
		}
		return countryNm;
	}

```
</details>

<details>
<summary> 👉🏻 UserService.java 회원가입  </summary>
  
```java
        @Transactional
	public MemberInfoDto readMemberById(String id) {
		MemberInfoDto memberEntity = memberRepository.selectById(id);
		return memberEntity;
	}

	// 일반 회원가입 처리
	@Transactional
	public void createMember(JoinFormDto joinFormDto) {

		int result = memberRepository.insertMember(joinFormDto);
		String rawPwd = joinFormDto.getPassword();
		String hashPwd = passwordEncoder.encode(rawPwd);
		joinFormDto.setPassword(hashPwd); // 암호화 처리

		int result2 = userRepository.insertByUser(joinFormDto.getId(), joinFormDto.getPassword(), UserRole.DEFAULT);
		if (result == 1 && result2 == 1) {
			System.out.println("회원가입 성공");
		}
	}

	// 소셜 회원가입 처리
	@Transactional
	public void createSocialMember(SocialJoinFormDto socialJoinFormDto) {

		// update 처리로 바꾸기
		int result = memberRepository.insertSocialMember(socialJoinFormDto);
		// 소셜 회원가입 (email, gender, id 중 하나라도 동의하지 않은 경우)
		int result2 = userRepository.insertByUser(socialJoinFormDto.getId(), greenKey, UserRole.SOCIAL);
		if (result == 1 && result2 == 1) {
			System.out.println("회원가입 성공");
		}
	}

	@Transactional
	public SocialDto readBySocialUserInfo(String id) {
		SocialDto socialMember = memberRepository.selectBySocialUserInfo(id);

		return socialMember;
	}

	// 소셜회원 회원가입 (email, gender, id 모두 동의한 경우, 회원가입 페이지를 거치지 않고 카카오 로그인 동의하기 누르자마자
	// 회원가입이 된 경우)
	@Transactional
	public void createByUser(SocialDto socialDto) {

		if ("male".equals(socialDto.getKakaoAccount().getGender())) {
			socialDto.getKakaoAccount().setGender("M");
		} else {
			socialDto.getKakaoAccount().setGender("F");
		}

		// member_tb에 저장
		int result = memberRepository.insertBySocialDto(socialDto.getId(), socialDto.getProperties().getNickname(),
				socialDto.getKakaoAccount().getEmail(), socialDto.getKakaoAccount().getGender());

		// user_tb에 저장
		int result2 = userRepository.insertByUser(socialDto.getId(), greenKey, UserRole.SOCIAL);
		if (result == 1 && result2 == 1) {
			System.out.println("insert 성공");
		}

	}

	@Transactional
	public User readSocialDtoById(String id) {
		// 본인 데이터 베이스에 조회
		User userEntity = userRepository.selectSocialDtoById(id);
		return userEntity;
	}

	// 회원가입 시 에러메세지 내려주기
	@Transactional
	public Map<String, String> validateHandler(Errors errors) {
		// 회원가입 실패시 message 값들을 모델에 매핑해서 View로 전달
		Map<String, String> validateResult = new HashMap<>();

		for (FieldError error : errors.getFieldErrors()) { // 유효성 검사에 실패한 필드 목록
			String validKeyName = error.getField() + "Valid"; // 유효성 검사에 실패한 필드명
			validateResult.put(validKeyName, error.getDefaultMessage()); // 유효성 검사에 실패한 필드에 정의된 메세지
		}

		return validateResult;
	}

	// 아이디 중복 확인
	@Transactional
	public Member readById(String id) {
		Member memberEntity = memberRepository.existsById(id);
		return memberEntity;
	}
```
</details>

<details>
<summary> 👉🏻 user.xml 회원가입 </summary>
  
```java
       <select id="selectByIdAndPassword" resultType="com.green.airline.repository.model.User">
		SELECT * FROM user_tb WHERE id = #{id} AND password = #{password}
	</select>
	
	<insert id="insertByUser">
		INSERT INTO user_tb (id, password, user_role)
		VALUES(#{id}, #{password}, #{userRole.userRole})
	</insert>
	
	<select id="selectSocialDtoById" resultType="com.green.airline.repository.model.User">
		SELECT * FROM user_tb WHERE id = #{id}
	</select>
```
</details>


<br>

### 2️⃣ 카카오 로그인 API
💬 *편리한 로그인을 위한 외부 API 활용*

<details>
<summary> 👉🏻 Contents  </summary>

<ul>
    <li>OAuth2.0 인증을 위한 카카오톡 로그인 구현 </li>
    <li>동의항목 체크 후 카카오 로그인</li>
</ul>
</details>

<table border="0" >
    <tr>
        <td>    <img width="400" src="(https://github.com/seoyounglee0105/green_airline_project/assets/124985978/1d10bebe-ec24-4934-8ff0-1bae6e98be77"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/0e161ce4-a67d-4726-b659-162c19c5f0fa"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/aedbff08-7ef9-4104-87e0-2e53dd77e8df"> </img></td>
   </tr>
</table>

<details>
<summary> 👉🏻 login.jsp </summary>
  
```java
<%@page import="com.green.airline.utils.Define"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>

<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>
<main>
	<div class="d-flex justify-content-center">
		<form id="login--form" action="/login" method="post">
			<div class="login--head--wrap">
				<h2>로그인</h2>
			</div>
			<div class="d-flex login--wrap">
				<div class="login--id--class">
					<label for="id">아이디</label>
				</div>
				<div class="login--id--input--class">
					<input type="text" id="id" name="id">
				</div>
			</div>
			<br>
			<div class="d-flex login--wrap">
				<div>
					<label for="password">비밀번호</label> <br>
				</div>
				<div>
					<input type="password" id="password" name="password">
				</div>
			</div>
			<br>
			<div class="justify-content-center">
				<div class="login--kakao--btn--wrap">
					<button type="submit" class="btn btn--primary login--btn">로그인</button>
				</div>
				<div class="login--idPwSearch--class">
						<a href="/userIdSearch" style="font-size: 15px;">아이디/비밀번호 찾기 </a> 
					<div>
						<a href="https://kauth.kakao.com/oauth/authorize?client_id=9761c68538850881c74f5d9643d99c09&redirect_uri=http://${Define.IP_ADDRESS}/auth/kakao/callback&response_type=code">
						<img alt="" src="/images/kakao_login_medium.png" style="margin-left: 70px;"> </a>
					</div>
					<div>
						<button type="button" class="btn join--btn" onclick="location.href='/join'" style="width: 90px; height: 45px;">회원가입</button>
					</div>
				</div>
			</div>
		</form>
	</div>
</main>

<input type="hidden" name="menuName" id="menuName" value="">
<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<details>
<summary> 👉🏻 UserController.java </summary>
  
```java
@GetMapping("/login")
	public String loginPage(Model model) {

		int notCategory = 1;
		model.addAttribute("notCategory", notCategory);

		return "/user/login";
	}

```
</details>
=======================================================
<details>
<summary> 👉🏻 OrderController.jsp </summary>
  
```java
@GetMapping("/purchase")
	public String orderPage(HttpServletRequest request, Model model) {
		// 세션에서 아이디 가져오기
		LoginResponseDto principal = (LoginResponseDto)session.getAttribute(Define.PRINCIPAL);
		// 쿠키에서 구매자가 선택한 사이즈와 상품 가져오기
		String sizeName = "";
		String prodId = "";
		String modelNumber = "";
		Cookie[] cookies = request.getCookies();
		if(cookies != null) {
			for(Cookie c : cookies) {
				if(c.getName().equals("size")) {
					sizeName = c.getValue();
				} else if (c.getName().equals("product")) {
					prodId = c.getValue();
				} else if (c.getName().equals("modelNumber")) {
					modelNumber = c.getValue();
				}
			}
		}
		User loginUser = userService.readUserByUsername(principal.getUsername());
		ProductResponseDto responseProduct = productService.readProductByModelNumberAndSize(modelNumber, sizeName);
		model.addAttribute("product", responseProduct);
		model.addAttribute("loginUser", loginUser);
			
		return "/product/order";
	}
	
	@GetMapping("/goPurchase")
	public String gotoOrderPage() {
		return "redirect:/order/purchase";
	}
	
	@GetMapping("/purchase/{cartId}")
	public String orderPage(@PathVariable Integer cartId, Model model) {
		Cart responseCart = cartService.readCartById(cartId);
		ProductResponseDto responseProduct = productService.readProductById(responseCart.getProdId());
		User responseUser = userService.readUserByUserId(responseCart.getUserId());
		model.addAttribute("cart", responseCart);
		model.addAttribute("product", responseProduct);
		model.addAttribute("loginUser", responseUser);
		
		return "/product/order";
	}
	
	@PostMapping("/purchase")
	public void purchase(String size, Integer prodId, String modelNumber, HttpServletResponse response) {
		Cookie sizeCookie = new Cookie("size", size);
		sizeCookie.setMaxAge(60 * 60); // 1시간 쿠키 유지
		Cookie prodCookie = new Cookie("product", prodId + "");
		prodCookie.setMaxAge(60 * 60); // 1시간 쿠키 유지
		Cookie modelNumCookie = new Cookie("modelNumber", modelNumber);
		prodCookie.setMaxAge(60 * 60); // 1시간 쿠키 유지
		response.addCookie(sizeCookie);
		response.addCookie(prodCookie);
		response.addCookie(modelNumCookie);
	}
	
	@PostMapping("/input-order")
	public String inputOrder(OrderRequestDto orderRequestDto, Model model) {
		LoginResponseDto principal = (LoginResponseDto)session.getAttribute(Define.PRINCIPAL);
		orderService.createOrder(orderRequestDto, principal.getUsername());
		User user = userService.readUserByUsername(principal.getUsername());
		OrderCompleteDto order = orderService.readByUserIdLimitOne(user.getId());
		model.addAttribute("order", order);
		
		return "/product/orderComplete";
	}
	
	// 구매 확정 기능 
	@GetMapping("/updateDeliveryStatus")
	public String updateDeliveryStatus(@RequestParam Integer id) {
		orderService.updateDeliveryStatus(id);
		return "redirect:/user/myinfoProc?currentPage=1&begin=0&range=5";
	}
```
</details>
<details>
<summary> 👉🏻 OrderService.jsp </summary>
  
```java
@Transactional
	public void createOrder(OrderRequestDto orderRequestDto, String username) {
		if (orderRequestDto.getCartId() != null) {
			Cart inputCart = cartRepository.findById(orderRequestDto.getCartId());
			User user = userRepository.findByUsername(username);
			int userId = user.getId();
			orderRequestDto.setCartId(inputCart.getId());
			orderRequestDto.setUserId(userId);
		} else {
			User user = userRepository.findByUsername(username);
			int userId = user.getId();
			orderRequestDto.setUserId(userId);
		}
		int resultRow = orderRepository.insertOrder(orderRequestDto);
		if (resultRow != 1) {
			System.out.println("구매 실패");
		}
	}

	/**
	 * 구매확정기능
	 * @param id
	 * @return
	 */
	@Transactional
	public int updateDeliveryStatus(Integer id) {
		int result = orderRepository.updateDeliveryStatus(id);
		if (result == 0) {
			System.out.println("구매 확정 실패 ");
		}
		return result;
	}
	
	@Transactional
	public Order readById(Integer id) {
		Order orderEntity = orderRepository.findById(id);
		return orderEntity;
	}

	// 구매 확인 페이지
	@Transactional
	public OrderCompleteDto readByUserIdLimitOne(Integer userId) {
		OrderCompleteDto orderEntity = orderRepository.findByUserIdLimitOne(userId);
		return orderEntity;
	}
```
</details>
<details>
<summary> 👉🏻 ReviewController.jsp </summary>
  
```java
// 리뷰 게시물 조회 기능
	@GetMapping("/style")
	public String styleOrder(@RequestParam(name = "type", defaultValue = "orderByRecent", required = false) String type,
			Model model) {
		List<ReviewResponseDto> reviewList = reviewService.readReviewByType(type);
		List<ReviewCategory> reviewCategoryList = reviewCategoryService.readCategorys();

		// 리뷰 게시물 조회 기능
		model.addAttribute("reviewList", reviewList);
		// 리뷰 카테고리
		model.addAttribute("reviewCategoryList", reviewCategoryList);

		return "/review/style";
	}

	// 상품 카테고리 별 출력
	@GetMapping("/prod-category/{reviewCategoryId}")
	public String categoryProd(Model model, @PathVariable Integer reviewCategoryId) {
		List<ReviewResponseDto> reviewList = reviewService.readReviewByProdId(reviewCategoryId);
		List<ReviewCategory> reviewCategoryList = reviewCategoryService.readCategorys();

		model.addAttribute("reviewList", reviewList);
		model.addAttribute("reviewCategoryList", reviewCategoryList);

		return "/review/style";
	}

	// 리뷰 상세 페이지
	@GetMapping("/detail/{id}")
	public String style(Model model, @PathVariable Integer id) {
		List<ReviewCategory> reviewCategoryList = reviewCategoryService.readCategorys();
		ReviewResponseDto review = reviewService.readDetailById(id);
		
		LoginResponseDto principal = (LoginResponseDto) session.getAttribute(Define.PRINCIPAL);
		if (principal != null) {
			User user = userService.readUserByUsername(principal.getUsername());
			Liketo heart = liketoService.readByUserIdAndReviewId(user.getId(), id);
			model.addAttribute("heart", heart);
			model.addAttribute("reviewCategoryList", reviewCategoryList);
			model.addAttribute("review", review);
			
		} else {
			model.addAttribute("reviewCategoryList", reviewCategoryList);
			model.addAttribute("review", review);
			model.addAttribute("heart", null);
		}
		
		return "/review/detail";
	}

	// myInfo의 내 후기로 들어가기
	@GetMapping("/myReview")
	public String myReview(Model model) {
		// list 받아야 됨 id
		LoginResponseDto principal = (LoginResponseDto) session.getAttribute(Define.PRINCIPAL);

		List<ReviewResponseDto> reviewList = reviewService.findMyReviewByUserName(principal.getUsername());
		if (reviewList.isEmpty()) {
			model.addAttribute("reviewList", null);
		} else {
			model.addAttribute("reviewList", reviewList);
		}

		return "/review/myReview";
	}

	// 후기 작성 페이지로 이동
	@GetMapping("/reviewInsert/{orderId}")
	public String reviewInsert(Model model, @PathVariable Integer orderId) {

		ProductResponseDtoForReview product = reviewService.readByOrderId(orderId);
		List<ReviewCategory> reviewCategoryList = reviewCategoryService.readCategorys();

		model.addAttribute("product", product);
		model.addAttribute("orderId", orderId);
		model.addAttribute("reviewCategoryList", reviewCategoryList);

		return "/review/reviewInsert";
	}

	// 후기 올리는 기능
	@PostMapping("/reviewInsert-proc")
	public String reviewInsertProc(ReviewRequestDto reviewRequestDto, BindingResult bindingResult) {
		
		LoginResponseDto principal = (LoginResponseDto) session.getAttribute(Define.PRINCIPAL);
		
		MultipartFile file = reviewRequestDto.getFile();
		if (file.isEmpty() == false) {
			
			if (file.getSize() > Define.MAX_FILE_SIZE) {
				throw new CustomRestfullException("파일 크기가 50MB 이상일 수 없습니다.", HttpStatus.BAD_REQUEST);
			}

			try {
				String saveDirectory = Define.UPLOAD_DIRECTORY;
				File dir = new File(saveDirectory);

				if (dir.exists() == false) {
					dir.mkdirs();
				}

				UUID uuid = UUID.randomUUID();
				String fileName = uuid + "_" + file.getOriginalFilename();
				String uploadPath = Define.UPLOAD_DIRECTORY + File.separator + fileName;

				File destiination = new File(uploadPath);
				file.transferTo(destiination);

				reviewRequestDto.setOriginFileName(file.getOriginalFilename());
				reviewRequestDto.setUploadFileName(fileName);
			} catch (Exception e) {
				System.out.println("파일 업로드 오류");
			}
		}
		
		if(reviewRequestDto.getOriginFileName() == null || reviewRequestDto.getOriginFileName().isEmpty()) {
			throw new CustomRestfullException("사진을 첨부해주세요", HttpStatus.BAD_REQUEST);
		}
		// orderId 기반으로 상품 id 검색
		Order responseOrder = orderService.readById(reviewRequestDto.getOrderId());
		reviewRequestDto.setProdId(responseOrder.getProductId());
		reviewService.createReview(principal.getUsername(), reviewRequestDto);
		return "redirect:/user/myinfoProc?currentPage=1&begin=0&range=5";
	}

	// 내 리뷰 수정페이지로 이동
	@GetMapping("/reviewUpdate/{id}")
	public String reviewUpdate(Model model, @PathVariable Integer id) {
		List<ReviewCategory> reviewCategoryList = reviewCategoryService.readCategorys();
		model.addAttribute("reviewCategoryList", reviewCategoryList);
		model.addAttribute("reviewId", id);

		return "/review/myReviewUpdate";
	}

	@PostMapping("/reviewUpdate-proc")
	public String reviewUpdateProc(Model model, Integer id, ReviewRequestDto reviewRequestDto, BindingResult bindingResult) {
		List<ReviewCategory> reviewCategoryList = reviewCategoryService.readCategorys();
		MultipartFile file = reviewRequestDto.getFile();

		if (file.isEmpty() == false) {

			if (file.getSize() > Define.MAX_FILE_SIZE) {
				throw new CustomRestfullException("파일 크기가 50MB 이상일 수 없습니다.", HttpStatus.BAD_REQUEST);
			}

			try {
				String saveDirectory = Define.UPLOAD_DIRECTORY;
				File dir = new File(saveDirectory);

				if (dir.exists() == false) {
					dir.mkdirs();
				}

				UUID uuid = UUID.randomUUID();
				String fileName = uuid + "_" + file.getOriginalFilename();
				String uploadPath = Define.UPLOAD_DIRECTORY + File.separator + fileName;

				File destiination = new File(uploadPath);
				file.transferTo(destiination);

				reviewRequestDto.setOriginFileName(file.getOriginalFilename());
				reviewRequestDto.setUploadFileName(fileName);
			} catch (Exception e) {
				System.out.println("파일 업로드 오류");
			}
		}
		
		if(reviewRequestDto.getOriginFileName() == null || reviewRequestDto.getOriginFileName().isEmpty()) {
			throw new CustomRestfullException("사진을 첨부해주세요", HttpStatus.BAD_REQUEST);
		}
		reviewService.updateMyReviewById(id, reviewRequestDto);
		model.addAttribute("reviewCategoryList", reviewCategoryList);

		return "redirect:/review/myReview";
	}

	// 리뷰 삭제 기능
	@GetMapping("/delete/{id}")
	public String delete(@PathVariable Integer id) {
		reviewService.deleteMyReviewById(id);

		return "redirect:/review/myReview";
	}
```
</details>
<details>
<summary> 👉🏻 ReviewService.jsp </summary>
  
```java
// 최신순, 인기순 기능
	public List<ReviewResponseDto> readReviewByType(String type) {
		List<ReviewResponseDto> list = reviewRepository.findByType(type);
		return list;
	}

	// 리뷰 카테고리 아이디 기반 게시물 출력
	public List<ReviewResponseDto> readReviewByProdId(Integer reviewCategoryId) {
		List<ReviewResponseDto> list = reviewRepository.findByProdCategoryId(reviewCategoryId);
		return list;
	}

	// id 기반 상세 페이지 출력
	public ReviewResponseDto readDetailById(Integer id) {
		ReviewResponseDto reviewDto = reviewRepository.findDetailById(id);
		return reviewDto;
	}

	// userId 기반 리뷰 페이지 출력
	public ReviewResponseDto readReviewByUserId(Integer userId) {
		ReviewResponseDto reviewDto = reviewRepository.findReviewByUserId(userId);
		return reviewDto;
	}

	// 리뷰 작성 페이지에 넘길 상품 정보 조회 기능
	@Transactional
	public ProductResponseDtoForReview readByOrderId(Integer orderId) {
		Integer prodId = reviewRepository.findByOrderId(orderId);
		ProductResponseDtoForReview product = productRepository.findProductById(prodId);
		return product;
	}

	@Transactional
	public void createReview(String username, ReviewRequestDto reviewRequestDto) {
		User user = userRepository.findByUsername(username);
		reviewRequestDto.setUserId(user.getId());
		int resultCnt = reviewRepository.insertReview(reviewRequestDto);
		if (resultCnt != 1) {
			System.out.println("insert 실패");
		}
	}

	public List<ReviewResponseDto> findReviewByUsername(String userName) {
		List<ReviewResponseDto> list = reviewRepository.findReviewListByUserName(userName);

		return list;
	}

	// userName 기반 내 리뷰 확인하기
	@Transactional
	public List<ReviewResponseDto> findMyReviewByUserName(String userName) {

		List<ReviewResponseDto> list = reviewRepository.findMyReviewByUserName(userName);
		return list;
	}

	// 리뷰 삭제 기능
	public void deleteMyReviewById(Integer id) {
		int resultCnt = reviewRepository.deleteMyReviewById(id);

		if (resultCnt != 1) {
			System.out.println("리뷰 삭제 실패");
		}

	}

	@Transactional
	public void updateMyReviewById(Integer id, ReviewRequestDto reviewRequestDto) {
		int resultCnt = reviewRepository.updateMyReviewById(reviewRequestDto);

		if (resultCnt != 1) {
			System.out.println("리뷰 수정 실패");
		}
	}
```
</details>
<br>

### 3️⃣ Paging 처리
💬 *상품이 너무 많을 때는 페이지를 이용하여 깔끔하게 정리할 수 있습니다.*

![paging](https://user-images.githubusercontent.com/124985978/235826694-d612aa17-4b4a-4d1d-afa2-fa3ffe42240f.png)


- 페이지를 숫자를 눌러 편하게 이동할 수 있습니다.

<details>
<summary> 👉🏻 shop.jsp  </summary>
  
```java
         <div class="page">
         <c:choose>
            <c:when test="${currentPage==1}">
            </c:when>
            <c:otherwise>
               <a href="/shopCategorySelect?currentPage=1&type=${type}&begin=${8*(1-1)}&range=8"><p><</p></a>
            </c:otherwise>
         </c:choose>
         <c:forEach var="i" begin="${startPage}" end="${endPage}">
            <a href="/shopCategorySelect?currentPage=${i}&type=${type}&begin=${8*(i-1)}&range=8"><p>${i}</p></a>
         </c:forEach>
         <c:choose>
            <c:when test="${currentPage==page}">
            </c:when>
            <c:otherwise>
               <a href="/shopCategorySelect?currentPage=${page}&type=${type}&begin=${8*(page-1)}&range=8"><p>></p></a>
            </c:otherwise>
         </c:choose>
      </div>
   </div>
</div>
```
</details>
<details>
<summary> 👉🏻 productController.java </summary>
  
```java
        // 브랜드 전체 보기 페이지 들어가기
	@GetMapping("/brandPage")
	public String brandPage(@RequestParam(required = false) Integer currentPage,
			@RequestParam(required = false) Integer begin, @RequestParam(required = false) Integer range, Model model) {
		List<BrandResponseDto> brandList = productService.readBrandAll(begin, range);
		Double productCount = productService.readBrandAllCount();
		Double count = Math.ceil(productCount);
		Integer page = (int) Math.ceil(count / 8);
		Integer startPage = currentPage - 5;
		if (startPage <= 0) {
			startPage = 1;
		}
		Integer endPage = startPage + 9;
		if (endPage >= page) {
			endPage = page;
		}
		model.addAttribute("currentPage", currentPage);
		model.addAttribute("page", page);
		model.addAttribute("startPage", startPage);
		model.addAttribute("endPage", endPage);
		model.addAttribute("page", page);
		model.addAttribute("brandList", brandList);
		return "/user/brandPage";
	}
```
</details>
<details>
<summary> 👉🏻 productService.java </summary>
  
```java
        // 브랜드 모두 보기
	public List<BrandResponseDto> readBrandAll(Integer begin, Integer range) {
		List<BrandResponseDto> responseProductList = productRepository.findBrandAll(begin, range);
		return responseProductList;
	}
	// 브랜드 모두 보기 카운터
	public Double readBrandAllCount() {
		Double responseProductListCount = productRepository.findBrandAllCount();
		return responseProductListCount;
	}
```
</details>
<details>
<summary> 👉🏻 product.xml  </summary>
  
```java
        <select id="findBrandAll" resultType="com.tenco.tencoshop.dto.BrandResponseDto">
		select *
		from brand_tb
		limit #{begin},
		#{range}
	</select>

	<select id="findBrandAllCount" resultType="Double">
		select count(*)
		from brand_tb
	</select>
```
</details>
<br>

### 4️⃣ 검색 기능
💬 *찾고싶은 상품이 있을 때 검색기능을 이용하여 쉽게 찾을 수 있습니다.*

![search](https://user-images.githubusercontent.com/124985978/235826706-d6cc388b-021c-49fd-93d6-dd9ca7df0ec6.png)

- 페이지가 너무 많아 상품을 찾기 힘들 때 검색 기능을 이용할 수 있습니다.

<details>
<summary> 👉🏻search.jsp  </summary>
  
```java
   <div class="search-container">
      <form action="/product/search-proc" method = "get">
      <div class="search">
        <input type="text" id="search" name="title" placeholder="브랜드명,모델명 등"> 
            <input type="hidden" id="search" name="currentPage" value="1"> 
            <input type="hidden" id="search" name="begin" value="0"> 
            <input type="hidden" id="search" name="range" value="8" >
            <input type="submit" value="검색">
      </div>
      <div class="producct">
         </div>
      </form>
   </div>
```
</details>
<details>
<summary> 👉🏻 searchProc </summary>
  
```java
	<div class="search-container">
		<form action="/product/search-proc" method="get">
			<div class="search">
				<input type="text" id="search" name="title" placeholder="브랜드명,모델명 등"> <input type="hidden" id="search" name="currentPage" value="1"> <input type="hidden" id="search" name="begin"
					value="0"> <input type="hidden" id="search" name="range" value="8"> <input type="submit" value="검색">
			</div>
		</form>
	</div>
	<div class="product">
		<c:forEach var="list" items="${list}">
			<div class="product-search">
				<a href="/product/prod-info/${list.modelNumber}"><img class="img" src="/static/images/prodImages/${list.imgRoute}" width="210" height="250"/></a>
				<p>${list.engName}</p>
				<p>${list.korName}</p>
				<p>${list.purchaseFormat()}원</p>
			</div>
		</c:forEach>
	</div>
```
</details>
<details>
<summary> 👉🏻 productController.java </summary>
  
```java
// 검색 페이지
	@GetMapping("/search")
	public String search() {

		return "/product/search";
	}

	@GetMapping("/search-proc")
	public String searchProduct(@RequestParam(required = false) String title,
			@RequestParam(required = false) Integer currentPage, @RequestParam(required = false) Integer begin,
			@RequestParam(required = false) Integer range, Model model) {
		List<ProductResponseDto> list = productService.searchProduct(title, begin, range);
		Double productCount = productService.readProductCount(title);
		Double count = Math.ceil(productCount);
		Integer page = (int) Math.ceil(count / 8);
		Integer startPage = currentPage - 5;
		if (startPage <= 0) {
			startPage = 1;
		}
		Integer endPage = startPage + 9;
		if (endPage >= page) {
			endPage = page;
		}
		model.addAttribute("currentPage", currentPage);
		model.addAttribute("page", page);
		model.addAttribute("startPage", startPage);
		model.addAttribute("endPage", endPage);
		model.addAttribute("title", title);
		model.addAttribute("page", page);
		if (list.isEmpty()) {
			model.addAttribute("list", null);
		} else {
			model.addAttribute("list", list);
		}
		return "/product/searchProc";
	}
```
</details>
<details>
<summary> 👉🏻 productService.java </summary>
  
```java
	// 제품 검색 기능
	@Transactional
	public List<ProductResponseDto> searchProduct(String title, Integer begin, Integer range) {
		title = "%" + title + "%";
		List<ProductResponseDto> list = productRepository.findProduct(title, begin, range);
		return list;
	}
```
</details>
<details>
<summary> 👉🏻 product.xml </summary>
  
```java
	<select id="findProduct" resultType="com.tenco.tencoshop.dto.ProductResponseDto">
		select * from product_tb where kor_name LIKE #{title} OR
		eng_name LIKE
		#{title}
		group by eng_name
		limit #{begin}, #{range}
	</select>
```
</details>

<br>

### 5️⃣ 공지사항 및 FAQ
💬 *서비스를 이용하는 클라이언트의 편의성을 위한 카테고리입니다.*

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235826210-08287157-7f48-4fa4-a3d5-98bc646db9bd.png"> </img></td>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235826302-08393b31-762d-4989-b116-27990bd31fce.png"> </img></td>
   </tr>
</table>

- 클라이언트의 궁금한 점을 바로 해소 시킬 수 있는 FAQ 카테고리가 있습니다.
  - 관리자가 클라이언트에게 공지할 수 있는 공지사항 카테고리가 있습니다.


<details>
<summary> 👉🏻 notice.jsp </summary>
  
```java
<%
LoginResponseDto user = (LoginResponseDto) session.getAttribute("principal");
if (user != null) {
	String role = user.getRole();
	if (role.equals("admin")) {
%>
<%@ include file="/WEB-INF/view/layout/adminHeader.jsp"%>
<%
} else {
%>
<%@ include file="/WEB-INF/view/layout/header.jsp"%>
<%
}
} else {
%>
<%@ include file="/WEB-INF/view/layout/header.jsp"%>
<%
}
%>
<div class="container">
	<%
	if (user == null || user.getRole().equals("user")) {
	%>
	<div class="side-menu">
		<h2 class="side-menu-title">고객센터</h2>
		<div class="side-menu-list">
			<a href="list">공지사항</a> <a href="faq">자주 묻는 질문</a>
		</div>
	</div>
	<%
	}
	%>
	<div class="content-area">
		<div class="content-title-border">
			<h3>공지사항</h3>
		</div>
		<div class="customer-notice">
			<c:forEach var="list" items="${list}">
				<li><a href="/notice/${list.id}">[${list.categoryName}]
						${list.title}</a></li>
			</c:forEach>
		</div>
		<c:if test="${principal.role eq 'admin'}">
			<button onclick="location.href='/notice/noticeForm'">글쓰기</button>
			<button onclick="location.href='/notice/deleteForm'">삭제하기</button>
		</c:if>
	</div>
</div>
```
</details>
<details>
<summary> 👉🏻 faq.jsp </summary>
  
```java
<%
LoginResponseDto user = (LoginResponseDto) session.getAttribute("principal");
if (user != null) {
	String role = user.getRole();
	if (role.equals("admin")) {
%>
<%@ include file="/WEB-INF/view/layout/adminHeader.jsp"%>
<%
} else {
%>
<%@ include file="/WEB-INF/view/layout/header.jsp"%>
<%
}
} else {
%>
<%@ include file="/WEB-INF/view/layout/header.jsp"%>
<%
}
%>
<div class="container">
		<c:choose>
			<c:when test="${principal.role eq 'admin'}">
			</c:when>
			<c:otherwise>
				<div class="side-menu">
					<h2 class="side-menu-title">고객센터</h2>
					<div class="side-menu-list">
						<a href="list">공지사항</a> <a href="faq">자주 묻는 질문</a>
					</div>
				</div>
			</c:otherwise>
		</c:choose>
		<div class="content-area">
			<div class="content-title-border">
				<h3>자주 묻는 질문(FAQ)</h3>
			</div>
			<div class="search-faq">
				<form action="/notice/findProc" method="get">
					<input type="text" name="find" placeholder="검색">
				</form>
			</div>
			<div class="category-list-table">
				<table>
					<tr>
						<td class="category-list">
							<button type="submit" name="category" value="all" onclick="location.href='/notice/categorySelect'">전체</button>
						</td>
						<td class="category-list">
							<button type="submit" name="category" value="이용정책" onclick="location.href='/notice/categorySelect?type=이용정책'">이용정책</button>
						</td>
						<td class="category-list">
							<button type="submit" name="category" value="공통" onclick="location.href='/notice/categorySelect?type=공통'">공통</button>
						</td>
						<td class="category-list">
							<button type="submit" name="category" value="구매" onclick="location.href='/notice/categorySelect?type=구매'">구매</button>
						</td>

					</tr>
				</table>
			</div>
			<div class="customer-notice">
				<c:forEach var="faqList" items="${faqList}">
					<div class="faqTitle" id="show-${faqList.id}">
						<ul class="show">
							<li>[${faqList.category}] ${faqList.title}</li>
							<li><span class="material-symbols-outlined">expand_more</span></li>
						</ul>
					</div>
					<div class="faqContent">
						<p id="hide-${faqList.id}">${faqList.content}</p>
					</div>
				</c:forEach>
			</div>
		</div>
	</div>
	<script>
		$(document).ready(function() {
			$('[id^="show-"]').each(function() {
				let id = $(this).attr("id");
				let num = id.split("-")[1];
				$(this).click(function() {
					$("#hide-" + num).toggle();
				});
			});
		});
	</script>
```
</details>
## 🚀 합성 이미지

  <table border="0" >
    <tr>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235613820-53b248e0-83eb-4f2a-b3d0-454fba08d840.png"> </img></td>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235613835-3bca9143-9780-4c82-aa5b-5869d337c9ff.png"> </img></td>
        <td>    <img width="400" src="https://user-images.githubusercontent.com/124985978/235613840-0970c268-ed0c-4920-9b2f-91bed44f6fc9.png"> </img></td>
   </tr>
</table>
