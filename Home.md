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
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/1d10bebe-ec24-4934-8ff0-1bae6e98be77"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/0e161ce4-a67d-4726-b659-162c19c5f0fa"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/aedbff08-7ef9-4104-87e0-2e53dd77e8df"> </img></td>
   </tr>
</table>

<details>
<summary> 👉🏻 login.jsp </summary>
  
```java
<%@page import="com.green.airline.utils.Define"%>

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

<br>

### 3️⃣ 아이디 / 비밀번호 찾기
💬 *네이버 

이메일 SMTP 프로토콜을 이용한 비밀번호 변경 기능*

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/733cef1b-1171-4d27-891b-00ece40a4af1"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/fdf02f6f-cf81-4e08-94cc-db8d5e8a0b07"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/99cef10d-a2a6-409e-b53c-9c78776fa125"> </img></td>
   </tr>
</table>


<details>
<summary> 👉🏻 userIdSearch.jsp  </summary>
  
```java

<%@ include file="/WEB-INF/view/layout/header.jsp"%>

<main>
   <form action="/findByUserId" method="get">
      <div>
         <h2 class="title">
            <a href="userIdSearch" style="color: #1A3C7E">아이디 찾기</a>
            &nbsp;&nbsp;
            <a href="userPwSearch" style="color: gray">비밀번호 찾기</a>
         </h2>
         <div class="form-group">
            <label for="usr">회원이름</label> <input type="text" class="form-control" id="korName" value="정다운" name="korName">
         </div>

         <div class="form-group">
            <label for="usr">이메일</label> <input type="text" class="form-control" id="email" value="ekdns8276@naver.com" name="email">
         </div>
         <div class="form-group">
            <label for="usr">생년월일</label> <input type="text" class="form-control" id="birthDate" value="1998-12-16" name="birthDate" class="datepicker input_cal" placeholder="생년월일 " data-dateformat="y.mm.dd D" data-type="single_infinite">
         </div>
         <button type="submit"class="btn">아이디 찾기</button>
      </div>
   <div class="serchId" id="serchId">
   <input type="text" value="${response.korName}님의 아이디는 ${response.id} 입니다." readonly="readonly">
   
   </div>
   </form>
</main>

<script type="text/javascript">
let korName = '<c:out value="${response.korName}"></c:out>';
let id = '<c:out value="${response.id}"></c:out>';
      $("#birthDate").datepicker({
            dateFormat: "yy.mm.dd",
            changeMonth: true,
            changeYear: true
            // 추가적인 옵션 설정
          });
      
      if(id == ''){
         $('#serchId').hide();
      } else{
         $('#serchId').show();
      }

</script>

<input type="hidden" name="menuName" id="menuName" value="">
<%@ include file="/WEB-INF/view/layout/footer.jsp"%>
```
</details>


<details>
<summary> 👉🏻 userPwSearch.jsp </summary>
  
```java

<%@ include file="/WEB-INF/view/layout/header.jsp"%>

<main>
   <div>
      <h2 class="title">
         <a href="/userIdSearch" style="color: gray">아이디 찾기</a>
         &nbsp;&nbsp;
         <a href="/userPwSearch" style="color: #1A3C7E">비밀번호 찾기</a>
      </h2>

      <form action="">
         <div class="form-group">
            <label for="id">id:</label> <input type="text" class="form-control" id="id" value="abc" name="id"> <label for="email">email:</label> <input type="text" class="form-control" id="email"
               value="ekdns8276@naver.com" name="email">
         </div>
      </form>
      <button id="findPassword" class="btn ">이메일 전송</button>
      <div class="form-group" id="checkCode" style="display: none;">
         <label for="code">인증 확인 : </label> <input type="text" class="form-control" id="code" value="" name="code">
         <button id="codeCheck" class="btn ">인증</button>
      </div>
      <div id="passwordInput" style="display: none;">
         <form action="updatePassword" method="post" id="updateForm">
            <label>변경할 비밀번호:</label> <input type="password" class="form-control" id="password" value="wjdekdns" name="password"> <label for="checkPassword">비밀번호 확인:</label> <input type="password"
               class="form-control" id="checkPassword" value="wjdekdns" name="checkPassword"> <input type="hidden" id="userId" name="userId">
            <button id="updatePwBtn" class="btn ">변경하기</button>
         </form>
      </div>
   </div>
</main>
<script type="text/javascript">
   $("#findPassword").on("click", function() {
      let form = $("form").serialize();

      $.ajax({
         url : "/searchId?" + form,
         type : "get",
         dataType : "text"
      }).done(function(response1) {
         console.log("response1: " + response1);
         $("#password").attr('type', 'text');
         $("#id").attr('readonly', 'readonly');
         $("#email").attr('readonly', 'readonly');
         $("#findPassword").attr("disabled", true);
         if (response1 == 0) {
            $.ajax({
               url : "/sendNewPw?" + form,
               type : "get",
               dataType : 'text'

            }).done(function(response) {
               $("#checkCode").show();
               $("#codeCheck").on("click", function() {
                  let writeCode = $("#code").val();
                  if (response == writeCode) {
                     $("#passwordInput").show();
                     $("#code").attr('readonly', 'readonly');
                     $("#codeCheck").attr("disabled", true);
                     let id = $("#id").val();
                     $("#userId").val(id);
                  } else {
                     alert("인증 코드를 확인하세요.");
                  }
               });
            }).fail(function(error) {
               alert("서버 오류");
            });
         } else {
            alert("아이디를 확인하세요.");
            location.reload();
         }
      }).fail(function(error) {
         alert("서버 오류");
      });
   });

   $("#updateForm").on("submit", function(e) {
      let checkPassword = $("#checkPassword").val();
      let password = $("#password").val();
      if (password != checkPassword) {
         e.preventDefault();
         alert("비밀번호를 확인해 주세요");
      } else {
         alert("비밀번호가 변경 되었습니다.");
      }
   });
</script>
<input type="hidden" name="menuName" id="menuName" value="">
<%@ include file="/WEB-INF/view/layout/footer.jsp"%>
```
</details>


<details>
<summary> 👉🏻 userApiController.java  </summary>
  
```java

@RestController
public class UserApiController {
	@Autowired
	private UserService userService;
	@Autowired
	private EmailService emailService;

	@GetMapping("/sendNewPw")
	public String sendNewPw(@RequestParam("email") String email) {
		String code = null;
		try {
			code = emailService.sendPwCodeMessage(email);
			System.out.println("인증코드 : " + code);
		} catch (Exception e) {
			e.printStackTrace();
		}

		return code;
	}

	@GetMapping("/searchId")
	public int sendNewPw1(@RequestParam("id") String id) {
		int result = 1;
		System.out.println("id : " + id);
		User user = userService.readByid(id);
		if (user.getId() != id) {
			result = 0;
		}
		return result;
	}

	@GetMapping("/existsById")
	public boolean existsById(@RequestParam String id) {
		User userId = userService.readUserById(id);

		if (userId == null) {
			return true;
		} else {
			return false;
		}
	}
	
}

```
</details>

<br>

### 4️⃣ 항공권 예약 / 날짜 선택
💬 *ajax를 이용하여 출발지 / 도착지 선택이 가능합니다. ( 나이 계산기 기능 추가 )*


<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/0831be29-1c67-401a-9d5d-877ed8e7fddd"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/0f968387-e379-47a7-9bb4-1bc43380b4f9"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/87c8175b-a23d-4441-bcd5-d7d3f798f5be"> </img></td>
         <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/accd2562-5406-4240-bcaf-e5118ad2028e"> </img></td>
   </tr>
</table>


<details>
<summary> 👉🏻selectSchedule.jsp  </summary>
  
```java
<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
		<script>let manager = 1</script>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
		<script>let manager = 0</script>
	</c:otherwise>
</c:choose>

<link rel="stylesheet" href="/css/ticket.css">

<!-- 항공권 선택 페이지 -->

<main>

	<h2 class="page--title">
		<c:choose>
			<c:when test="${\"관리자\".equals(principal.userRole)}">
				운항 스케줄 조회
			</c:when>
			<c:otherwise>
				항공권 예약
			</c:otherwise>
		</c:choose>
	</h2>
	<hr>
	<br>
	
	<!-- 왕복/편도, 출발지/도착지, 탑승일, 탑승객 수/연령 -->
	<div class="d-flex align-items-center flex-column" style="width: 100%;">
		<div style="width: 1016px" class="size--limit--div">
			<div>
				<h5>여정/날짜 선택</h5>
				<ul class="ticket--type">
					<li id="ticketType1" onclick="selectedType(1);" class="selected--type">왕복
					<li id="ticketType2" onclick="selectedType(2);">편도
				</ul>
			</div>
			
			<br>

			<div class="d-flex">
				<!-- 출발지 -->
				<div id="departureDiv">
					<input type="text" name="departure" placeholder="출발지" id="departure" autocomplete="off">
					<!-- 자동완성 및 공항 선택 -->
					<div class="airport--div" id="departureAirport">
						<div class="d-flex justify-content-between" style="margin-bottom: 15px;">
							<h5>자동 완성</h5>
							<button class="close--button" onclick="$('#departureAirport').hide();" type="button">
								<span class="material-symbols-outlined">close</span>
							</button>
						</div>
						<ul class="autocomplete--list" id="departureList"></ul>
						<div class="d-flex justify-content-center" style="width: 100%">
							<button class="all--airport departure--button" type="button">
								<ul class="d-flex justify-content-center" style="margin: 0;">
									<li><span class="material-symbols-outlined material--li" style="font-size: 22px;">location_on</span>
									<li style="font-size: 15px;">전체 공항 조회
								</ul>
							</button>
						</div>
					</div>
				</div>

				<!-- 출발지 도착지 서로 바꾸는 버튼 -->
				<button id="airportSwapBtn" onclick="airportSwap();" type="button">
					<span class="material-symbols-outlined" style="color: #4c4c4c; font-size: 28px;">swap_horiz</span>
				</button>

				<!-- 도착지 -->
				<div id="destinationDiv">
					<input type="text" name="destination" placeholder="도착지" id="destination" autocomplete="off">
					<!-- 자동완성 및 공항 선택 -->
					<div class="airport--div" id="destinationAirport">
						<div class="d-flex justify-content-between" style="margin-bottom: 15px;">
							<h5>자동 완성</h5>
							<button class="close--button" onclick="$('#destinationAirport').hide();" type="button">
								<span class="material-symbols-outlined">close</span>
							</button>
						</div>
						<ul class="autocomplete--list" id="destinationList"></ul>
						<div class="d-flex justify-content-center" style="width: 100%">
							<button class="all--airport destination--button" type="button">
								<ul class="d-flex justify-content-center" style="margin: 0;">
									<li><span class="material-symbols-outlined material--li" style="font-size: 22px;">location_on</span>
									<li style="font-size: 15px;">전체 공항 조회
								</ul>
							</button>
						</div>
					</div>
				</div>

				<!-- 탑승일 선택 -->
				<div id="flightDateDiv">
					<input type="text" name="flightDate" id="flightDate" placeholder="탑승일" readonly>
					<!-- 날짜 선택 -->
					<!-- 왕복 -->
					<div class="datepicker--div--type1">
						<div class="d-flex justify-content-between" style="margin-bottom: 15px;">
							<h5>날짜 선택</h5>
							<button class="close--button" onclick="$('.datepicker--div--type1').hide();" type="button">
								<span class="material-symbols-outlined">close</span>
							</button>
						</div>
						<div style="background-color: #f3f3f3; padding: 10px; margin-bottom: 10px;">
							<div class="datepicker--div">
								<label for="flightDate1">가는 날</label> <input type="text" class="datepicker flight--date1" id="flightDate1" readonly>
							</div>
							<div class="datepicker--div">
								<label for="flightDate2">오는 날</label> <input type="text" class="datepicker flight--date2" id="flightDate2" readonly>
							</div>
						</div>
					</div>
					<!-- 편도 -->
					<div class="datepicker--div--type2">
						<div class="d-flex justify-content-between" style="margin-bottom: 15px;">
							<h5>날짜 선택</h5>
							<button class="close--button" onclick="$('.datepicker--div--type2').hide();" type="button">
								<span class="material-symbols-outlined">close</span>
							</button>
						</div>
						<div class="datepicker--div" style="background-color: #f3f3f3; padding: 10px; margin-bottom: 10px;">
							<label for="flightDate0">가는 날</label> <input type="text" class="datepicker flight--date" id="flightDate0">
						</div>
					</div>
				</div>
			</div>
			<br> <br>
			<c:if test="${\"관리자\".equals(principal.userRole) == false}">
				<div>
					<h5>탑승 인원 선택</h5>
					<div id="ageTypeDiv">
						<!-- 탑승 인원 선택 -->
						<div style="margin-right: 58px;">
							<!-- 성인은 최소 1명 -->
							<label>성인 (만 12세 이상)</label><br>
							<div class="age--type--div">
								<button class="minus--button" type="button">-</button>
								<input type="number" min="0" max="99" value="1" id="ageType1" readonly>
								<button class="plus--button" type="button">+</button>
							</div>
						</div>
	
						<div style="margin-right: 58px;">
							<label>소아 (만 2세 이상 ~ 12세 미만)</label><br>
							<div class="age--type--div">
								<button class="minus--button" type="button">-</button>
								<input type="number" min="0" max="99" value="0" id="ageType2" readonly>
								<button class="plus--button" type="button">+</button>
							</div>
						</div>
	
						<div>
							<label>유아 (만 2세 미만)</label><br>
							<div class="age--type--div">
								<button class="minus--button" type="button">-</button>
								<input type="number" min="0" max="99" value="0" id="ageType3" readonly>
								<button class="plus--button" type="button">+</button>
							</div>
						</div>
					</div>
					<br>
					<button class="age--calculater" type="button">
						<ul class="d-flex justify-content-center" style="margin: 0;">
							<li><span class="material-symbols-outlined material--li" style="font-size: 22px;">calculate</span>
							<li style="font-size: 15px;">나이 계산기
						</ul>
					</button>
				</div>
			</c:if>
			<br>
			<div class="d-flex justify-content-end" style="width: 100%">
				<button class="blue--btn--big" id="selectScheduleBtn" type="button">
					<ul class="d-flex justify-content-center" style="margin: 0;">
						<li style="margin-right: 3px;">항공권 조회
						<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 25px; margin-top: 3px;">search</span>
					</ul>
				</button>
			</div>
		</div>

		<!-- 여기서부터 운항 스케줄 출력 -->
		<form action="/ticket/selectSeat" method="get">
			<div class="schedule--list--div" id="scheduleList1">
				<br>
				<hr style="width: 100%">
				<br>
				<h6 class="d-flex align-items-center" style="margin-bottom: 15px; color: #314f79">
					<span class="material-symbols-outlined" style="font-size: 20px;">flight</span>&nbsp;
					<!-- 왕복 : 첫 번째 여정 / 편도 : 편도로 표시 -->
					<span style="font-size: 18px;"></span>
				</h6>
				<h3 class="d-flex align-items-center" style="margin-bottom: 60px;">
					<!-- 출발지 -->
					<span style="width: 300px; text-align: right;"></span>
					<span style="font-size: 23px; margin: 0 50px;">▶</span>
					<!-- 도착지 -->
					<span style="width: 300px; text-align: left;"></span>
				</h3>
				<table border="1">
					<thead>
						<tr>
							<th>출도착시간</th>
							<th>항공편명</th>
							<th>이코노미</th>
							<th>비즈니스</th>
							<th>퍼스트</th>
						</tr>
					</thead>
					<tbody>
						<!-- AJAX로 행 추가 -->
					</tbody>
				</table>
			</div>
			<!-- 왕복 선택 시에만 출력 -->
			<div class="schedule--list--div" id="scheduleList2">
				<br>
				<hr style="width: 100%;">
				<br>
				<h6 class="d-flex align-items-center" style="margin-bottom: 15px; color: #314f79">
					<span class="material-symbols-outlined" style="font-size: 20px;">flight</span>&nbsp;
					<!-- 왕복 : 두 번째 여정 -->
					<span style="font-size: 18px;"></span>
				</h6>
				<h3 class="d-flex align-items-center" style="margin-bottom: 60px;">
					<!-- 출발지 -->
					<span style="width: 300px; text-align: right;"></span>
					<span style="font-size: 23px; margin: 0 50px;">▶</span>
					<!-- 도착지 -->
					<span style="width: 300px; text-align: left;"></span>
				</h3>
				<table border="1">
					<thead>
						<tr>
							<th>출도착시간</th>
							<th>항공편명</th>
							<th>이코노미</th>
							<th>비즈니스</th>
							<th>퍼스트</th>
						</tr>
					</thead>
					<tbody>
						<!-- AJAX로 행 추가 -->
					</tbody>
				</table>
			</div>
			<c:if test="${\"관리자\".equals(principal.userRole) == false}">
				<div id="selectSeatBtnDiv">
					<button type="submit" class="blue--btn--middle" id="selectSeatBtn">
						<ul class="d-flex justify-content-center" style="margin: 0;">
							<li style="margin-right: 4px;">좌석 선택
							<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 25px; margin-top: 3px;">airline_seat_recline_extra</span>
						</ul>
					</button>
				</div>
			</c:if>
		</form>
	</div>

	<!-- 전체 공항 조회 모달 -->
	<div class="modal fade header--modal all--airport--modal">
		<div class="modal-dialog">
			<div class="modal-content">
				<div class="modal--title--div">
					<h4 class="modal--title"></h4>
					<button class="close--button" onclick="$('.all--airport--modal').modal('hide');">
						<span class="material-symbols-outlined">close</span>
					</button>
				</div>
				<div class="modal-body d-flex">

					<!-- 지역 목록 -->
					<ul style="min-width: 210px; margin: 0 20px 0 0">
						<c:forEach var="r" items="${regionList}">
							<li class="region--li">${r.region}</li>
						</c:forEach>
					</ul>

					<!-- 지역을 선택하면 취항지 불러오기 -->
					<div style="width: 100%;">
						<h5 style="margin: 0">취항지</h5>
						<hr style="margin: 10px 0 20px;">
						<ul class="airport--ul">
						</ul>
					</div>

				</div>
			</div>
		</div>
	</div>

	<!-- 나이 계산기 모달 -->
	<div class="modal fade header--modal age--calculater--modal">
		<div class="modal-dialog" style="max-width: 350px;">
			<div class="modal-content">
				<div class="modal--title--div">
					<h4 class="modal--title">나이 계산기</h4>
					<button class="close--button" onclick="$('.age--calculater--modal').modal('hide');">
						<span class="material-symbols-outlined">close</span>
					</button>
				</div>
				<div class="modal-body">
					<div class="d-flex align-items-center justify-content-center" style="margin: 10px;">
						<div style="margin-right: 20px;">
							<div class="d-flex" style="margin-bottom: 10px;">
								<label for="birthDate" style="width: 80px; margin: 0">생년월일</label> <input type="text" id="birthDate" placeholder="yyyy-mm-dd">
							</div>
							<div class="d-flex">
								<label for="thisDate" style="width: 80px; margin: 0">탑승일</label> <input type="text" id="thisDate" placeholder="yyyy-mm-dd">
							</div>
						</div>
						<button class="search--btn" id="calculateBtn">
							<ul class="d-flex justify-content-center" style="margin: 0;">
								<li style="height: 24px; margin-right: 2px;">조회
								<li style="height: 24px;"><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 18px; padding-top: 4px;">touch_app</span>
							</ul>
						</button>
					</div>
					<div id="calculaterResult"></div>
				</div>
			</div>
		</div>
	</div>

</main>

<script src="/js/ticket.js"></script>
<script>
	// 출발날짜 - 현재날짜
	let curDate = new Date();
	let birthDate = stringToDate(`${memberBirthDate}`);
	let memberAgeType = calculateAgeType(birthDate, curDate);
</script>

<!-- 메인 페이지에서 넘어온 경우 -->
<c:if test="${option != null}">
	<script>
		let ticketType = ${option.ticketType};
	
		// 왕복, 편도 선택
		selectedType(ticketType);
		$("#departure").val(`${option.departure}`);
		$("#destination").val(`${option.destination}`);
		$("#ageType1").val(${option.adultCount});
		$("#ageType2").val(${option.childCount});
		$("#ageType3").val(${option.infantCount});
		$("#flightDate").addClass("flight--date--inserted");
		
		var date1 = `${option.flightDate1}`;
		var date2 = `${option.flightDate2}`;
		var date0 = `${option.flightDate0}`;
		
		// 왕복이면
		if (ticketType == 1) {
			$("#flightDate1").val(date1);
			$("#flightDate2").val(date2);
			$("#flightDate").val(date1 + " ~ " + date2);
			
		// 편도면
		} else {
			$("#flightDate0").val(date0);
			$("#flightDate").val(date0);
			
		}
		$("#selectScheduleBtn").click();
		
	</script>
</c:if>

<input type="hidden" name="menuName" id="menuName" value="항공권 예약">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<details>
<summary> 👉🏻 ticket.js </summary>
  
```java
	let noneResult = $("<li>검색 결과가 존재하지 않습니다.</li>");
let noneResultP = $(`<p class="none--result">해당하는 운항 스케줄이 존재하지 않습니다.</p>`);
	
// 키가 입력될 때마다 자동완성 불러오기
$("#departure").on("keyup focus change", function() {	
	// 만약 창이 숨겨진 상태라면
	if ($("#departureAirport").is(":hidden")) {
		$("#departureAirport").show();
		$(".datepicker--div--type1, .datepicker--div--type2").hide();
	}

	// 공백 입력 금지	
	let searchName = $("#departure").val().replaceAll(" ", "");
	$("#departure").val(searchName);

	// 공백일 때는 자동 완성 미작동
	if (searchName == "") {
		$("#departureList").empty();
		return;
		// 주소에 \가 들어가면 오류나서 막음
	} else if (searchName.indexOf("\\") != -1) {
		$("#departureList").html(noneResult);
		return;
	}

	$.ajax({
		type: "GET",
		url: `/airport/search?name=${searchName}`,

	}).done((res) => {
		$("#departureList").empty();

		if (res.length == 0) {
			$("#departureList").append(noneResult);
		} else {
			for (let i = 0; i < res.length; i++) {
				var el = $(`<li onclick="insertAutoComplete(${i}, 'departure');" class="departure--li">${res[i].name}</li>`);
				$("#departureList").append(el);
			}
		}
	}).fail((error) => {
		console.log(error);
	});
});

// 키가 입력될 때마다 자동완성 불러오기
$("#destination").on("keyup focus", function() {
	// 만약 창이 숨겨진 상태라면
	if ($("#destinationAirport").is(":hidden")) {
		$("#destinationAirport").show();
		$(".datepicker--div--type1, .datepicker--div--type2").hide();
	}

	// 공백 입력 금지	
	let searchName = $("#destination").val().replaceAll(" ", "");
	$("#destination").val(searchName);

	// 공백일 때는 자동 완성 미작동
	if (searchName == "") {
		$("#destinationList").empty();
		return;
		// 주소에 \가 들어가면 오류나서 막음
	} else if (searchName.indexOf("\\") != -1) {
		$("#destinationList").html(noneResult);
		return;
	}

	$.ajax({
		type: "GET",
		url: `/airport/search?name=${searchName}`,

	}).done((res) => {
		$("#destinationList").empty();

		if (res.length == 0) {
			$("#destinationList").append(noneResult);
		} else {
			for (var i = 0; i < res.length; i++) {
				var el = $(`<li onclick="insertAutoComplete(${i}, 'destination');" class="destination--li">${res[i].name}</li>`);
				$("#destinationList").append(el);
			}
		}
	}).fail((error) => {
		console.log(error);
	});
});

// 지역 선택하면 해당하는 취항지 출력
$(".region--li").on("click", function() {
	$(this).addClass("region--li--selected");
	$(this).siblings().removeClass("region--li--selected");

	let region = $(this).text();
	$.ajax({
		type: "GET",
		url: `/airport/list?region=${region}`,

	}).done((res) => {
		$(".airport--ul").empty();

		if ($(".all--airport--modal").is(".depa")) {
			for (var i = 0; i < res.length; i++) {
				var el = $(`<li onclick="insertAirport(${i}, 'departure');" class="departure--airport--li">${res[i].name}</li>`);
				$(".airport--ul").append(el);
			}
		} else if ($(".all--airport--modal").is(".dest")) {
			for (var i = 0; i < res.length; i++) {
				var el = $(`<li onclick="insertAirport(${i}, 'destination');" class="destination--airport--li">${res[i].name}</li>`);
				$(".airport--ul").append(el);
			}
		}

	}).fail((error) => {
		console.log(error);
	});
});

// input에 포커스를 두면 해당하는 팝업 보이게
$("#departure").on("focus", function() {
	$("#departureAirport").show();
	$(".datepicker--div--type1, .datepicker--div--type2").hide();
});

$("#destination").on("focus", function() {
	$("#destinationAirport").show();
	$(".datepicker--div--type1, .datepicker--div--type2").hide();
});

$("#passenger").on("click", function() {
	$("#ageTypeDiv").css("display", "flex");
	$(".datepicker--div--type1, .datepicker--div--type2").hide();
});

// 탑승일 선택 -> 왕복/편도에 따라
$("#flightDate").on("focus", function() {
	let ticketType = $(".selected--type").text();

	if (ticketType.match('왕복')) {
		$(".datepicker--div--type1").show();
	} else if (ticketType.match('편도')) {
		$(".datepicker--div--type2").show();
	}
});

// 전체 공항 조회 버튼
$(".all--airport").on("click", function() {
	$(".airport--ul").empty();
	$(".region--li").removeClass("region--li--selected");

	$(".all--airport--modal").modal();
	if ($(this).is(".destination--button")) {
		$(".all--airport--modal").addClass("dest");
		$(".all--airport--modal").removeClass("depa");
		$(".all--airport--modal .modal--title").text("도착지 선택");
		$("#destinationAirport").hide();
	} else if ($(this).is(".departure--button")) {
		$(".all--airport--modal").addClass("depa");
		$(".all--airport--modal").removeClass("dest");
		$(".all--airport--modal .modal--title").text("출발지 선택");
		$("#departureAirport").hide();
	}
});

$(".flight--date2").on("change", function() {

	// 가는 날을 선택하지 않았다면 오는 날 선택 불가능
	if ($(".flight--date1").val() == "") {
		alert("가는 날을 먼저 선택해주세요.");
		$(".flight--date1").focus();
		$(".flight--date2").val("");
		insertDatepicker(1);
		return;
		
	} else {

		// 가는 날 이전 날짜를 선택했다면
		if ($(".flight--date1").val() > $(".flight--date2").val()) {
			alert("가는 날 이후 날짜를 선택해주세요.");
			$(".flight--date2").focus();
			$(".flight--date2").val("");
			insertDatepicker(1);
			return;
		}
		insertDatepicker(1);
		$(".datepicker--div--type1").hide();
		$("#flightDate").addClass("flight--date--inserted");
	}
});

$(".flight--date1").on("change", function() {

	// 오는 날 이후 날짜를 선택했다면
	if ($(".flight--date2").val() != "" && $(".flight--date1").val() > $(".flight--date2").val()) {
		$(".flight--date2").val("");
		insertDatepicker(1);
		return;
	}
	insertDatepicker(1);
	$("#flightDate").addClass("flight--date--inserted");
});

// 편도
$(".flight--date").on("change", function() {

	insertDatepicker(2);
	$(".datepicker--div--type2").hide();
	$("#flightDate").addClass("flight--date--inserted");
});

// 나이 계산기 버튼
$(".age--calculater").on("click", function() {
	$("#calculaterResult").text("생년월일과 탑승일을 입력해주세요.");
	$('.age--calculater--modal').modal();
	$(".datepicker--div--type1, .datepicker--div--type2").hide();
})

// 나이 계산기 thisDate birthDate
$("#calculateBtn").on("click", function() {
	// 날짜가 입력되지 않았다면
	if ($("#birthDate").val() == "" || $("#thisDate").val() == "") {
		$("#calculaterResult").text("날짜가 입력되지 않았습니다.");
		return;
	}

	// 날짜 형식으로 변환
	let birthDate = stringToDate($("#birthDate").val());
	let thisDate = stringToDate($("#thisDate").val());

	if (birthDate == "error" || thisDate == "error") {
		$("#calculaterResult").text("유효하지 않은 날짜입니다.");
		return;

		// 유효한 날짜 형식이라면 나이 계산
	} else {
		let result = calculateAgeType(birthDate, thisDate);

		let thisDateStr = $("#thisDate").val();
		$("#calculaterResult").html(`탑승일 <span>(${thisDateStr})</span> 기준으로 <span>${result}</span>입니다.`);

	}
});

$("#selectSeatBtn").on("click", function() {
	
	// 성인이 아니면 예매 불가능
	if (memberAgeType != '성인') {
		alert("만 12세 이상의 성인만 항공권 예매가 가능합니다.");
		location.href="/";
		return false;
	}
	
	let list = $(`.schedule--list--div input[type="radio"]`);
	// 왕복 편도 여부 확인 (2 : 왕복, 1 : 편도)
	let type = 0;
	for (let j = 0; j < 2; j++) {
		if ($(".schedule--list--div").eq(j).is(":visible")) {
			type++;
		}
	}
	
	// 라디오버튼 체크 개수 확인
	let checkCount = 0;
	for (let i = 0; i < list.length; i++) {
		if (list.eq(i).is(":checked")) {
			checkCount++;
		}	
	}		

	// 선택되지 않은 일정이 있다면 submit하지 않음
	if (type != checkCount) {
		alert("선택되지 않은 일정이 존재합니다.");
		return false;
	}
	
	// 왕복일 때, 첫 번째 여정과 두 번째 여정의 운항시간이 겹치지 않는지 확인
	if (type == 2) {
		
		let sch1Id = $("input[name=\"schedule1\"]:checked").val().split("_")[1];
		console.log(sch1Id);
		let sch2Id = $("input[name=\"schedule2\"]:checked").val().split("_")[1];
		console.log(sch2Id);
		
		let data = {
			scheduleId1: sch1Id,
			scheduleId2: sch2Id
		};
		
		let result = true;
		
		$.ajax({
			type: 'POST',
			url: '/ticket/checkDate',
			contentType: "application/json; charset=UTF-8",
			data: JSON.stringify(data),
			dataType: 'json',
			async: false   // 이거 해주니까 ajax 기다렸다가 아래에 return result 실행
		})
		.done((res) => {
			// 일정 선택에 문제가 있다면
			if (res.code == -1) {
				alert(res.message);
				result = false;
			}
		})
		.fail((error) => {
			console.log(error);
		});
		
		return result;			
	}
	
});

// 인원 수 감소 버튼
$(".minus--button").on("click", function() {
	var currentNumber = $(this).next().val();
	$(".datepicker--div--type1, .datepicker--div--type2").hide();

	if (currentNumber > 0) {

		// 성인 수 감소 버튼일 때
		if ($(this).next().is("#ageType1")) {
			// 성인 수가 1이라면 감소 불가능
			if ($("#ageType1").val() == 1) {
				alert("최소 1명의 성인이 필요합니다.");
				return;
				// 성인 수가 유아 수와 같다면 감소 불가능
			} else if ($("#ageType3").val() == $("#ageType1").val()) {
				alert('유아의 수는 동반 성인의 수보다 많을 수 없습니다.');
				return;
			}
		}
		$(this).next().val(currentNumber - 1);
	}
});

// 인원 수 증가 버튼
$(".plus--button").on("click", function() {
	var currentNumber = $(this).prev().val();
	$(".datepicker--div--type1, .datepicker--div--type2").hide();
	// 유아 수 증가 버튼일 때 유아 수가 성인 수와 같다면 증가 불가능
	if ($(this).prev().is("#ageType3") && $("#ageType3").val() == $("#ageType1").val()) {
		alert('유아의 수는 동반 성인의 수보다 많을 수 없습니다.');
		return;
	}
	$(this).prev().val(parseInt(currentNumber) + 1);
});

// 스케줄 조회
$("#selectScheduleBtn").on("click", function() {
	$(".error--prevent").remove();
	$(".none--result").remove();
	// 1 : 왕복, 2 : 편도
	let ticketType = $(".selected--type").index() + 1;
	// 취항지 1
	let airport1 = $("#departure").val();
	if (airport1 == "") {
		alert("출발지가 선택되지 않았습니다.");
		return;
	}

	// 취항지 2
	let airport2 = $("#destination").val();
	if (airport2 == "") {
		alert("도착지가 선택되지 않았습니다.");
		return;
	}

	// 성인
	let ageType1 = parseInt($("#ageType1").val());
	if (ageType1 == 0) {
		alert("최소 1명의 성인이 필요합니다.");
		return;
	}
	// 소아
	let ageType2 = parseInt($("#ageType2").val());
	let passengerCount = ageType1 + ageType2;

	// 유아
	let ageType3 = parseInt($("#ageType3").val());
	if (ageType3 > ageType1) {
		alert('유아의 수는 동반 성인의 수보다 많을 수 없습니다.');
		return;
	}

	// 왕복
	if (ticketType == 1) {
		// 왕복 - 탑승일 1 (가는 날)
		let flightDate1 = $("#flightDate1").val();
		// 왕복 - 탑승일 2 (오는 날)
		let flightDate2 = $("#flightDate2").val();

		// 선택하지 않은 날짜가 있다면
		if (flightDate1 == "" || flightDate2 == "") {
			alert("선택되지 않은 날짜가 존재합니다.");
			return;
		}

		let data = {
			airport1: airport1,
			airport2: airport2,
			flightDate1: stringToDate(flightDate1),
			flightDate2: stringToDate(flightDate2)
		};

		$.ajax({
			type: "POST",
			url: `/ticket/flightSchedule/1`,
			contentType: "application/json; charset=UTF-8",
			data: JSON.stringify(data),
			dataType: 'json'

		}).done((res) => {
			
			$("#scheduleList1 h6 span").eq(1).text("첫 번째 여정");
			$("#scheduleList2 h6 span").eq(1).text("두 번째 여정");
			$("#scheduleList1 h3 span").eq(0).text(airport1);
			$("#scheduleList1 h3 span").eq(2).text(airport2);
			$("#scheduleList2 h3 span").eq(0).text(airport2);
			$("#scheduleList2 h3 span").eq(2).text(airport1);
			
			if (res.length == 0) {
				$("main .size--limit--div").append(noneResultP);
				$("#scheduleList1, #scheduleList2").hide();
				$("#selectSeatBtnDiv").hide();
				return;
			}
			
			$("#scheduleList1, #scheduleList2").css("display", "flex");
			$("#selectSeatBtnDiv").show();
			$("#scheduleList1 tbody, #scheduleList2 tbody").empty();

			for (let i = 0; i < res.length; i++) {
				let tr = $("<tr>");
				let td1 = $("<td class=\"td--flight--time\">");
				let td1Ul = $("<ul class=\"ul--flight--time\">");
				let td1Li2 = $("<li>");
				let td1Div = $("<div class=\"d-flex flex-column align-item-center\">");
				let td1DivDiv = $("<div>");
				let td1DivDivUl = $("<ul>");
				td1DivDivUl.append(`<li><span class="material-symbols-outlined">schedule</span>`);
				let td2 = $("<td class=\"td--airplane--name\">");
				let td3 = $("<td class=\"td--economy td--seat\">");
				let td4 = $("<td class=\"td--business td--seat\">");
				let td5 = $("<td class=\"td--first td--seat\">");
				
				// 첫 번째 여정
				if (res[i].departureAirport == airport1) {
					td1Ul.append(`<li>${res[i].strDepartureDate}</li>`);
					td1DivDivUl.append(`<li>${res[i].flightTime}</li>`);
					td1DivDiv.append(td1DivDivUl);
					td1Div.append(td1DivDiv);
					td1Div.append(`<img src="/images/ticket/arrow.png">`);
					td1Li2.append(td1Div);
					td1Ul.append(td1Li2);
					td1Ul.append(`<li>${res[i].strArrivalDate}</li>`);
					td1.append(td1Ul);
					td2.text(res[i].airplaneName);
					
					// 좌석이 존재하지 않는다면 '미운영'으로 표시
					if (res[i].ecTotalCount == 0) {
						td3.text("미운영");
						td3.addClass("td--none--seat");
					} else {
						// 잔여 좌석 수가 없다면 '매진'으로 표시
						if (res[i].ecCurCount == 0) {
							td3.text("매진");
							td3.addClass("td--none--seat");
						} else {
							td3.append(seatNode1(1, "이코노미", i, res, ageType1, ageType2, ageType3));
							td3.append(seatNode2(1, "이코노미", i, new Intl.NumberFormat('en-US').format(res[i].ecPrice), res[i].ecCurCount));
						}
					}
					
					// 좌석이 존재하지 않는다면 '미운영'으로 표시
					if (res[i].buTotalCount == 0) {
						td4.text("미운영");
						td4.addClass("td--none--seat");
						
					} else {
						// 잔여 좌석 수가 없다면 '매진'으로 표시
						if (res[i].buCurCount == 0) {
							td4.text("매진");
							td4.addClass("td--none--seat");
						} else {
							td4.append(seatNode1(1, "비즈니스", i, res, ageType1, ageType2, ageType3));
							td4.append(seatNode2(1, "비즈니스", i, new Intl.NumberFormat('en-US').format(res[i].buPrice), res[i].buCurCount));
						}
					}
					
					// 좌석이 존재하지 않는다면 '미운영'으로 표시
					if (res[i].fiTotalCount == 0) {
						td5.text("미운영");
						td5.addClass("td--none--seat");
					} else {
						// 잔여 좌석 수가 없다면 '매진'으로 표시
						if (res[i].fiCurCount == 0) {
							td5.text("매진");
							td5.addClass("td--none--seat");
						} else {
							td5.append(seatNode1(1, "퍼스트", i, res, ageType1, ageType2, ageType3));
							td5.append(seatNode2(1, "퍼스트", i, new Intl.NumberFormat('en-US').format(res[i].fiPrice), res[i].fiCurCount));
						}
					}
					tr.append(td1).append(td2).append(td3).append(td4).append(td5);
					$("#scheduleList1 tbody").append(tr);

					for (let i = 0; i < res.length; i++) {
						// 좌석 수 확인해서 5석 이하라면 빨간색으로 표시
						if (res[i].ecCurCount <= 5) {
							$(`#scheduleList1Ec${i}`).next().next().children().eq(3).css("color", "#ce2424");
						}
						if (res[i].buCurCount <= 5) {
							$(`#scheduleList1Bu${i}`).next().next().children().eq(3).css("color", "#ce2424");
						}
						if (res[i].fiCurCount <= 5) {
							$(`#scheduleList1Fi${i}`).next().next().children().eq(3).css("color", "#ce2424");
						}
						// 신청 인원 수보다 좌석 수가 적다면 라디오 버튼을 비활성화함 (유아는 좌석을 차지하지 않음)
						if (res[i].ecCurCount < passengerCount) {
							$(`#scheduleList1Ec${i}`).prop("disabled", true);
							$(`#scheduleList1Ec${i}`).parent().children().addClass("td--disabled--seat");
						}
						if (res[i].buCurCount < passengerCount) {
							$(`#scheduleList1Bu${i}`).prop("disabled", true);
							$(`#scheduleList1Bu${i}`).parent().children().addClass("td--disabled--seat");
						}
						if (res[i].fiCurCount < passengerCount) {
							$(`#scheduleList1Fi${i}`).prop("disabled", true);
							$(`#scheduleList1Fi${i}`).parent().children().addClass("td--disabled--seat");
						}
					}

					// 두 번째 여정
				} else {
					td1Ul.append(`<li>${res[i].strDepartureDate}</li>`);
					td1DivDivUl.append(`<li>${res[i].flightTime}</li>`);
					td1DivDiv.append(td1DivDivUl);
					td1Div.append(td1DivDiv);
					td1Div.append(`<img src="/images/ticket/arrow.png">`);
					td1Li2.append(td1Div);
					td1Ul.append(td1Li2);
					td1Ul.append(`<li>${res[i].strArrivalDate}</li>`);
					td1.append(td1Ul);
					td2.text(res[i].airplaneName);

					// 좌석이 존재하지 않는다면 '미운영'으로 표시
					if (res[i].ecTotalCount == 0) {
						td3.text("미운영");
						td3.addClass("td--none--seat");
					} else {
						// 잔여 좌석 수가 없다면 '매진'으로 표시
						if (res[i].ecCurCount == 0) {
							td3.text("매진");
							td3.addClass("td--none--seat");
						} else {
							td3.append(seatNode1(2, "이코노미", i, res, ageType1, ageType2, ageType3));
							td3.append(seatNode2(2, "이코노미", i, new Intl.NumberFormat('en-US').format(res[i].ecPrice), res[i].ecCurCount));
						}
					}
					// 좌석이 존재하지 않는다면 '미운영'으로 표시
					if (res[i].buTotalCount == 0) {
						td4.text("미운영");
						td4.addClass("td--none--seat");
					} else {
						// 잔여 좌석 수가 없다면 '매진'으로 표시
						if (res[i].buCurCount == 0) {
							td4.text("매진");
							td4.addClass("td--none--seat");
						} else {
							td4.append(seatNode1(2, "비즈니스", i, res, ageType1, ageType2, ageType3));
							td4.append(seatNode2(2, "비즈니스", i, new Intl.NumberFormat('en-US').format(res[i].buPrice), res[i].buCurCount));
						}
					}
					// 좌석이 존재하지 않는다면 '미운영'으로 표시
					if (res[i].fiTotalCount == 0) {
						td5.text("미운영");
						td5.addClass("td--none--seat");
					} else {
						// 잔여 좌석 수가 없다면 '매진'으로 표시
						if (res[i].fiCurCount == 0) {
							td5.text("매진");
							td5.addClass("td--none--seat");
						} else {
							td5.append(seatNode1(2, "퍼스트", i, res, ageType1, ageType2, ageType3));
							td5.append(seatNode2(2, "퍼스트", i, new Intl.NumberFormat('en-US').format(res[i].fiPrice), res[i].fiCurCount));
						}
					}
					tr.append(td1).append(td2).append(td3).append(td4).append(td5);
					$("#scheduleList2 tbody").append(tr);

					for (let i = 0; i < res.length; i++) {
						// 좌석 수 확인해서 5석 이하라면 빨간색으로 표시
						if (res[i].ecCurCount <= 5) {
							$(`#scheduleList2Ec${i}`).next().next().children().eq(3).css("color", "#ce2424");
						}
						if (res[i].buCurCount <= 5) {
							$(`#scheduleList2Bu${i}`).next().next().children().eq(3).css("color", "#ce2424");
						}
						if (res[i].fiCurCount <= 5) {
							$(`#scheduleList2Fi${i}`).next().next().children().eq(3).css("color", "#ce2424");
						}
						// 신청 인원 수보다 좌석 수가 적다면 라디오 버튼을 비활성화함 (유아는 좌석을 차지하지 않음)
						if (res[i].ecCurCount < passengerCount) {
							$(`#scheduleList2Ec${i}`).prop("disabled", true);
							$(`#scheduleList2Ec${i}`).parent().children().addClass("td--disabled--seat");
						}
						if (res[i].buCurCount < passengerCount) {
							$(`#scheduleList2Bu${i}`).prop("disabled", true);
							$(`#scheduleList2Bu${i}`).parent().children().addClass("td--disabled--seat");
						}
						if (res[i].fiCurCount < passengerCount) {
							$(`#scheduleList2Fi${i}`).prop("disabled", true);
							$(`#scheduleList2Fi${i}`).parent().children().addClass("td--disabled--seat");
						}
					}
				}
			}
			// 선택된 셀의 배경 색 변경
			$(".schedule--list--div input[type='radio']").on("change", function() {
				let divId = "scheduleList" + $(this).val().charAt(0);
				$(`#${divId} .td--seat`).css("background-color", "white");
				$(this).parent().css("background-color", "#F8FCFD");
			});
			
			if (manager == 0) {
				window.scrollTo(0, 880);				
			}

		}).fail((error) => {
			console.log(error);
		});

		// 편도
	} else {
		// 탑승일
		let flightDate = $("#flightDate0").val();
		// 선택하지 않은 날짜가 있다면
		if (flightDate == "") {
			alert("선택되지 않은 날짜가 존재합니다.");
			return;
		}

		let data = {
			airport1: airport1,
			airport2: airport2,
			flightDate1: stringToDate(flightDate)
		};

		$.ajax({
			type: "POST",
			url: `/ticket/flightSchedule/2`,
			contentType: "application/json; charset=UTF-8",
			data: JSON.stringify(data),
			dataType: 'json'

		}).done((res) => {
			
			$("#scheduleList1 h6 span").eq(1).text("편도");
			$("#scheduleList1 h3 span").eq(0).text(airport1);
			$("#scheduleList1 h3 span").eq(2).text(airport2);
			
			if (res.length == 0) {
				$("main .size--limit--div").append(noneResultP);
				$("#scheduleList1, #scheduleList2").hide();
				$("#selectSeatBtnDiv").hide();
				return;
			}
			
			$("#scheduleList1").css("display", "flex");
			$("#scheduleList2").hide();
			$("#selectSeatBtnDiv").show();
			$("#scheduleList1 tbody").empty();
			$("#scheduleList2 tbody").empty();

			for (let i = 0; i < res.length; i++) {
				let tr = $("<tr>");
				let td1 = $("<td class=\"td--flight--time\">");
				let td1Ul = $("<ul class=\"ul--flight--time\">");
				let td1Li2 = $("<li>");
				let td1Div = $("<div class=\"d-flex flex-column align-item-center\">");
				let td1DivDiv = $("<div>");
				let td1DivDivUl = $("<ul>");
				td1DivDivUl.append(`<li><span class="material-symbols-outlined">schedule</span>`);
				let td2 = $("<td class=\"td--airplane--name\">");
				let td3 = $("<td class=\"td--economy td--seat\">");
				let td4 = $("<td class=\"td--business td--seat\">");
				let td5 = $("<td class=\"td--first td--seat\">");

				td1Ul.append(`<li>${res[i].strDepartureDate}</li>`);
				td1DivDivUl.append(`<li>${res[i].flightTime}</li>`);
				td1DivDiv.append(td1DivDivUl);
				td1Div.append(td1DivDiv);
				td1Div.append(`<img src="/images/ticket/arrow.png">`);
				td1Li2.append(td1Div);
				td1Ul.append(td1Li2);
				td1Ul.append(`<li>${res[i].strArrivalDate}</li>`);
				td1.append(td1Ul);
				td2.text(res[i].airplaneName);
				
				// 좌석이 존재하지 않는다면 '미운영'으로 표시
				if (res[i].ecTotalCount == 0) {
					td3.text("미운영");
					td3.addClass("td--none--seat");
				} else {
					// 잔여 좌석 수가 없다면 '매진'으로 표시
					if (res[i].ecCurCount == 0) {
						td3.text("매진");
						td3.addClass("td--none--seat");
					} else {
						td3.append(seatNode1(1, "이코노미", i, res, ageType1, ageType2, ageType3));
						td3.append(seatNode2(1, "이코노미", i, new Intl.NumberFormat('en-US').format(res[i].ecPrice), res[i].ecCurCount));
					}
				}
				// 좌석이 존재하지 않는다면 '미운영'으로 표시
				if (res[i].buTotalCount == 0) {
					td4.text("미운영");
					td4.addClass("td--none--seat");
				} else {
					// 잔여 좌석 수가 없다면 '매진'으로 표시
					if (res[i].buCurCount == 0) {
						td4.text("매진");
						td4.addClass("td--none--seat");
					} else {
						td4.append(seatNode1(1, "비즈니스", i, res, ageType1, ageType2, ageType3));
						td4.append(seatNode2(1, "비즈니스", i, new Intl.NumberFormat('en-US').format(res[i].buPrice), res[i].buCurCount));
					}
				}
				// 좌석이 존재하지 않는다면 '미운영'으로 표시
				if (res[i].fiTotalCount == 0) {
					td5.text("미운영");
					td5.addClass("td--none--seat");
				} else {
					// 잔여 좌석 수가 없다면 '매진'으로 표시
					if (res[i].fiCurCount == 0) {
						td5.text("매진");
						td5.addClass("td--none--seat");
					} else {
						td5.append(seatNode1(1, "퍼스트", i, res, ageType1, ageType2, ageType3));
						td5.append(seatNode2(1, "퍼스트", i, new Intl.NumberFormat('en-US').format(res[i].fiPrice), res[i].fiCurCount));
					}
				}
				tr.append(td1).append(td2).append(td3).append(td4).append(td5);
				$("#scheduleList1 tbody").append(tr);

				for (let i = 0; i < res.length; i++) {
					// 좌석 수 확인해서 5석 이하라면 빨간색으로 표시
					if (res[i].ecCurCount <= 5) {
						$(`#scheduleList1Ec${i}`).next().next().children().eq(3).css("color", "#ce2424");
					}
					if (res[i].buCurCount <= 5) {
						$(`#scheduleList1Bu${i}`).next().next().children().eq(3).css("color", "#ce2424");
					}
					if (res[i].fiCurCount <= 5) {
						$(`#scheduleList1Fi${i}`).next().next().children().eq(3).css("color", "#ce2424");
					}
					// 신청 인원 수보다 좌석 수가 적다면 라디오 버튼을 비활성화함 (유아는 좌석을 차지하지 않음)
					if (res[i].ecCurCount < passengerCount) {
						$(`#scheduleList1Ec${i}`).prop("disabled", true);
						$(`#scheduleList1Ec${i}`).parent().children().addClass("td--disabled--seat");
					}
					if (res[i].buCurCount < passengerCount) {
						$(`#scheduleList1Bu${i}`).prop("disabled", true);
						$(`#scheduleList1Bu${i}`).parent().children().addClass("td--disabled--seat");
					}
					if (res[i].fiCurCount < passengerCount) {
						$(`#scheduleList1Fi${i}`).prop("disabled", true);
						$(`#scheduleList1Fi${i}`).parent().children().addClass("td--disabled--seat");
					}
				}
			}
			// 선택된 셀의 배경 색 변경
			$(".schedule--list--div input[type='radio']").on("change", function() {
				let divId = "scheduleList" + $(this).val().charAt(0);
				$(`#${divId} .td--seat`).css("background-color", "white");
				$(this).parent().css("background-color", "#F8FCFD");
			});
			// 에러 방지용
			$("#scheduleList1").append(`<input type="hidden" name="schedule2" value="0" class="error--prevent">`);
			
			if (manager == 0) {
				window.scrollTo(0, 880);				
			}
	
		}).fail((error) => {
			console.log(error);
		});
	}
});
	

// 다른 곳을 클릭하면 팝업 닫기
$(document).on("click", function(e) {

	if ($("#departureDiv").has(e.target).length === 0) {
		$("#departureAirport").hide();
	}

	if ($("#destinationDiv").has(e.target).length === 0) {
		$("#destinationAirport").hide();
	}

	if ($(".age--calculater--modal").has(e.target).length === 0) {
		$(".age--calculater--modal input").val("");
	}

});

function selectedType(i) {
	// 이미 선택되어 있다면
	if ($(`#ticketType${i}`).hasClass("selected--type")) {
		return;
		// 선택되어 있지 않다면
	} else if ($(`#ticket--type${i}`).hasClass("selected--type") == false) {
		$(`#ticketType${i}`).addClass("selected--type");
		$(`#ticketType${i}`).siblings().removeClass("selected--type");
		// 첫 탑승일은 넘김

		// 왕복이라면
		if (i == 1) {
			let dateVal = $(".flight--date").val();
			$(".flight--date1").val(dateVal);
			$(".flight--date").val("");
			$("#flightDate").attr("placeholder", "가는 날 ~ 오는 날");
			if (dateVal == "") {
				$("#flightDate").val("");			
			} else {
				$("#flightDate").val(dateVal + " ~ ");			
			}
		} else {
			let dateVal = $(".flight--date1").val();
			$(".flight--date").val(dateVal);
			$(".flight--date1").val("");
			$("#flightDate").val(dateVal);
			$("#flightDate").attr("placeholder", "가는 날");
		}
		$(".flight--date2").val("");
		$(".datepicker--div--type1, .datepicker--div--type2").hide();
	}
}

// 출발지 도착지 스왑
function airportSwap() {
	let departureName = $("#departure").val();
	let destinationName = $("#destination").val();
	$("#destination").val(departureName);
	$("#departure").val(destinationName);
}

// 자동 완성 항목 클릭하면 input에 value 들어감
function insertAutoComplete(i, target) {
	let liValue = $(`.${target}--li`).eq(i).text();

	// 반대 취항지에 존재하는 값이면 들어가지 못하게 함
	if (target == "departure") {
		if ($("#destination").val() == liValue) {
			alert("도착지와 동일한 취항지입니다.");
			return;
		}
	} else {
		if ($("#departure").val() == liValue) {
			alert("출발지와 동일한 취항지입니다.");
			return;
		}
	}

	$(`#${target}`).val(liValue);
	$(`#${target}Airport`).hide();
}


// 취항지 클릭하면 input에 value 들어감
function insertAirport(i, target) {
	let liValue = $(`.${target}--airport--li`).eq(i).text();

	// 반대 취항지에 존재하는 값이면 들어가지 못하게 함
	if (target == "departure") {
		if ($("#destination").val() == liValue) {
			alert("도착지와 동일한 취항지입니다.");
			return;
		}
	} else {
		if ($("#departure").val() == liValue) {
			alert("출발지와 동일한 취항지입니다.");
			return;
		}
	}

	$(`#${target}`).val(liValue);
	$('.all--airport--modal').modal('hide');
}

function insertDatepicker(type) {
	// 왕복
	if (type == 1) {
		var dateValue1 = $(".flight--date1").val();
		var dateValue2 = $(".flight--date2").val();
		$("#flightDate").val(dateValue1 + " ~ " + dateValue2);

		// 편도
	} else if (type == 2) {
		var dateValue = $(".flight--date").val();
		$("#flightDate").val(dateValue);

	}
}

function insertPassenger() {
	let passenger = "성인" + $("input[id=\"ageType1\"]").val();
	
	let type2 = $("input[id=\"ageType2\"]").val();
	let type3 = $("input[id=\"ageType3\"]").val();
	
	if (type2 != 0) {
		passenger = passenger + "  소아" + type2;
	}
	
	if (type3 != 0) {
		passenger = passenger + "  유아" + type3;
	} 
	$("input[id=\"passenger\"]").val(passenger);
}

// 날짜 차이 계산해서 연 단위로 환산해서 성인/소아/유아 구분
function calculateAgeType (date1, date2) {
	let bTime = date1.getTime();
	let tTime = date2.getTime();
	let timeDiff = tTime - bTime;

	if (timeDiff < 0) {
		$("#calculaterResult").text("입력된 생년월일이 탑승일 이후입니다.");
		return;
	}

	let age = Math.floor(timeDiff / (1000 * 60 * 60 * 24 * 365));
	let result;

	if (age < 2) {
		result = "유아";
	} else if (age < 12) {
		result = "소아";
	} else {
		result = "성인";
	}
	return result;
}

// 하드코딩을 줄이기 위한 코드
function seatNode1(number, grade, i, res, ageType1, ageType2, ageType3) {
	let node;
	if (grade == "이코노미") {
		node = `<input type="radio" name="schedule${number}" id="scheduleList${number}Ec${i}" value="${number}_${res[i].id}_이코노미_${ageType1}_${ageType2}_${ageType3}"><br>`;
	} else if (grade == "비즈니스") {
		node = `<input type="radio" name="schedule${number}" id="scheduleList${number}Bu${i}" value="${number}_${res[i].id}_비즈니스_${ageType1}_${ageType2}_${ageType3}"><br>`;
	} else {
		node = `<input type="radio" name="schedule${number}" id="scheduleList${number}Fi${i}" value="${number}_${res[i].id}_퍼스트_${ageType1}_${ageType2}_${ageType3}"><br>`;
	}
	return node;
}

// 하드코딩을 줄이기 위한 코드
function seatNode2(number, grade, i, strPrice, curCount) {
	let node;
	if (grade == "이코노미") {
		node = `<label for="scheduleList${number}Ec${i}" id="scheduleList${number}EcLabel${i}"><span>KRW </span><span>${strPrice}</span><br><span>잔여 ${curCount}석</span></label>`;	
	} else if (grade == "비즈니스") {
		node = `<label for="scheduleList${number}Bu${i}" id="scheduleList${number}BuLabel${i}"><span>KRW </span><span>${strPrice}</span><br><span>잔여 ${curCount}석</span></label>`;	
	} else {
		node = `<label for="scheduleList${number}Fi${i}" id="scheduleList${number}FiLabel${i}"><span>KRW </span><span>${strPrice}</span><br><span>잔여 ${curCount}석</span></label>`;	
	}
	return node;
}

$.datepicker.setDefaults({
	dateFormat: 'yy-mm-dd',
	prevText: '이전 달',
	nextText: '다음 달',
	minDate: '0',
	monthNames: ['1월', '2월', '3월', '4월', '5월', '6월', '7월', '8월', '9월', '10월', '11월', '12월'],
	monthNamesShort: ['1월', '2월', '3월', '4월', '5월', '6월', '7월', '8월', '9월', '10월', '11월', '12월'],
	dayNames: ['일', '월', '화', '수', '목', '금', '토'],
	dayNamesShort: ['일', '월', '화', '수', '목', '금', '토'],
	dayNamesMin: ['일', '월', '화', '수', '목', '금', '토'],
	showMonthAfterYear: true,
	yearSuffix: '년'
});

$(function() {
	$('.datepicker').datepicker();
});
```
</details>


<details>
<summary> 👉🏻 selectSeat.jsp </summary>
  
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

<link rel="stylesheet" href="/css/seat.css">

<!-- 좌석 선택 페이지 -->

<main class="d-flex flex-column">
	<h2 class="page--title">항공권 예약</h2>
	<hr>
	<br>
	<div class="d-flex" style="width: 100%;">
		<div class="airplane--div" id="sch1Airplane">
			<div class="airplane--background airplane--${ticketList.get(0).airplaneId}">
				<div class="seat--list">
					<div class="top--blank--div"></div>
					<!-- 퍼스트 좌석 -->
					<c:if test="${sch1FiList.isEmpty() == false}">
						<div class="f--seat">
							<c:set var="f" value="1" />
							<c:forEach var="first" items="${sch1FiList}">
								<c:choose>
									<%-- 홀수 번째라면 --%>
									<c:when test="${f % 2 == 1}">
										<c:if test="${f == 1}">
											<span style="margin: 13px;"> </span>
										</c:if>
										<c:choose>
											<c:when test="${ticketList.get(0).seatGrade.equals(\"퍼스트\") == false}">
												<img alt="" src="/images/ticket/first_r_false.png" class="seat--1--${first.name}" onclick="selectSeat(1, 'f', '${first.name}');">
											</c:when>
											<c:when test="${first.status == true}">
												<img alt="" src="/images/ticket/first_r_pre.png" class="seat--1--${first.name}" onclick="selectSeat(1, 'f', '${first.name}');">
											</c:when>
											<c:otherwise>
												<img alt="" src="/images/ticket/first_r_not.png" class="seat--1--${first.name}" onclick="selectSeat(1, 'f', '${first.name}');">
											</c:otherwise>
										</c:choose>
									</c:when>
									<%-- 짝수 번째라면 --%>
									<c:otherwise>
										<c:choose>
											<c:when test="${ticketList.get(0).seatGrade.equals(\"퍼스트\") == false}">
												<img alt="" src="/images/ticket/first_l_false.png" class="seat--1--${first.name}" onclick="selectSeat(1, 'f', '${first.name}');">
											</c:when>
											<c:when test="${first.status == true}">
												<img alt="" src="/images/ticket/first_l_pre.png" class="seat--1--${first.name}" onclick="selectSeat(1, 'f', '${first.name}');">
											</c:when>
											<c:otherwise>
												<img alt="" src="/images/ticket/first_l_not.png" class="seat--1--${first.name}" onclick="selectSeat(1, 'f', '${first.name}');">
											</c:otherwise>
										</c:choose>
									</c:otherwise>
								</c:choose>
								<%-- 좌석별 여백 --%>
								<c:choose>
									<c:when test="${f == 1}">
										<span style="margin: 160px;"> </span>
									</c:when>
									<c:when test="${f % 2 == 1}">
										<span style="margin: 184px;"> </span>
									</c:when>
									<c:otherwise>
										<div style="height: 25px;"></div>
									</c:otherwise>
								</c:choose>
								<c:set var="f" value="${f + 1}" />
							</c:forEach>
						</div>
						<div class="f--blank--div"></div>
					</c:if>

					<!-- 비즈니스 좌석 -->
					<c:if test="${sch1BuList.isEmpty() == false}">
						<div class="b--seat">
							<c:set var="b" value="1" />
							<c:forEach var="business" items="${sch1BuList}">
								<c:choose>
									<c:when test="${ticketList.get(0).seatGrade.equals(\"비즈니스\") == false}">
										<img alt="" src="/images/ticket/business_false.png" class="seat--1--${business.name}" onclick="selectSeat(1, 'b', '${business.name}');">
									</c:when>
									<c:when test="${business.status == true}">
										<img alt="" src="/images/ticket/business_pre.png" class="seat--1--${business.name}" onclick="selectSeat(1, 'b', '${business.name}');">
									</c:when>
									<c:otherwise>
										<img alt="" src="/images/ticket/business_not.png" class="seat--1--${business.name}" onclick="selectSeat(1, 'b', '${business.name}');">
									</c:otherwise>
								</c:choose>
								<%-- 좌석별 여백 --%>
								<c:choose>
									<c:when test="${b % 6 == 0}">
										<div style="height: 53px;"></div>
									</c:when>
									<c:when test="${b % 2 == 0}">
										<span style="margin: 37px;"> </span>
									</c:when>
									<c:when test="${b % 2 == 1}">
										<span style="margin: 1px;"> </span>
									</c:when>
								</c:choose>
								<c:set var="b" value="${b + 1}" />
							</c:forEach>
						</div>
						<div class="b--blank--div"></div>
					</c:if>

					<!-- 이코노미 좌석 -->
					<div class="e--seat">
						<c:set var="e" value="1" />
						<c:forEach var="economy" items="${sch1EcList}">
							<c:choose>
								<c:when test="${ticketList.get(0).seatGrade.equals(\"이코노미\") == false}">
									<img alt="" src="/images/ticket/economy_false.png" class="seat--1--${economy.name}" onclick="selectSeat(1, 'e', '${economy.name}');">
								</c:when>
								<c:when test="${economy.status == true}">
									<img alt="" src="/images/ticket/economy_pre.png" class="seat--1--${economy.name}" onclick="selectSeat(1, 'e', '${economy.name}');">
								</c:when>
								<c:otherwise>
									<img alt="" src="/images/ticket/economy_not.png" class="seat--1--${economy.name}" onclick="selectSeat(1, 'e', '${economy.name}');">
								</c:otherwise>
							</c:choose>

							<c:choose>
								<c:when test="${e % 9 == 0}">
									<div style="height: 26px;"></div>
								</c:when>
								<c:when test="${e % 3 == 0}">
									<span style="margin: 25px;"> </span>
								</c:when>
							</c:choose>
							<c:set var="e" value="${e + 1}" />
						</c:forEach>
					</div>
				</div>
			</div>
		</div>
	
		<c:if test="${ticketList.size() == 2}">
		<!-- 왕복 시 2번째 여정 좌석 선택 -->
			<div class="airplane--div" id="sch2Airplane">
				<div class="airplane--background airplane--${ticketList.get(1).airplaneId}">
	
					<div class="seat--list">
						<div class="top--blank--div"></div>
						<!-- 퍼스트 좌석 -->
						<c:if test="${sch2FiList.isEmpty() == false}">
							<div class="f--seat">
								<c:set var="f" value="1" />
								<c:forEach var="first" items="${sch2FiList}">
									<c:choose>
										<%-- 홀수 번째라면 --%>
										<c:when test="${f % 2 == 1}">
											<c:if test="${f == 1}">
												<span style="margin: 13px;"> </span>
											</c:if>
											<c:choose>
												<c:when test="${ticketList.get(1).seatGrade.equals(\"퍼스트\") == false}">
													<img alt="" src="/images/ticket/first_r_false.png" class="seat--2--${first.name}" onclick="selectSeat(2, 'f', '${first.name}');">
												</c:when>
												<c:when test="${first.status == true}">
													<img alt="" src="/images/ticket/first_r_pre.png" class="seat--2--${first.name}" onclick="selectSeat(2, 'f', '${first.name}');">
												</c:when>
												<c:otherwise>
													<img alt="" src="/images/ticket/first_r_not.png" class="seat--2--${first.name}" onclick="selectSeat(2, 'f', '${first.name}');">
												</c:otherwise>
											</c:choose>
										</c:when>
										<%-- 짝수 번째라면 --%>
										<c:otherwise>
											<c:choose>
												<c:when test="${ticketList.get(1).seatGrade.equals(\"퍼스트\") == false}">
													<img alt="" src="/images/ticket/first_l_false.png" class="seat--2--${first.name}" onclick="selectSeat(2, 'f', '${first.name}');">
												</c:when>
												<c:when test="${first.status == true}">
													<img alt="" src="/images/ticket/first_l_pre.png" class="seat--2--${first.name}" onclick="selectSeat(2, 'f', '${first.name}');">
												</c:when>
												<c:otherwise>
													<img alt="" src="/images/ticket/first_l_not.png" class="seat--2--${first.name}" onclick="selectSeat(2, 'f', '${first.name}');">
												</c:otherwise>
											</c:choose>
										</c:otherwise>
									</c:choose>
									<%-- 좌석별 여백 --%>
									<c:choose>
										<c:when test="${f == 1}">
											<span style="margin: 160px;"> </span>
										</c:when>
										<c:when test="${f % 2 == 1}">
											<span style="margin: 184px;"> </span>
										</c:when>
										<c:otherwise>
											<div style="height: 25px;"></div>
										</c:otherwise>
									</c:choose>
									<c:set var="f" value="${f + 1}" />
								</c:forEach>
							</div>
							<div class="f--blank--div"></div>
						</c:if>
	
						<!-- 비즈니스 좌석 -->
						<c:if test="${sch2BuList.isEmpty() == false}">
							<div class="b--seat">
								<c:set var="b" value="1" />
								<c:forEach var="business" items="${sch2BuList}">
									<c:choose>
										<c:when test="${ticketList.get(1).seatGrade.equals(\"비즈니스\") == false}">
											<img alt="" src="/images/ticket/business_false.png" class="seat--2--${business.name}" onclick="selectSeat(2, 'b', '${business.name}');">
										</c:when>
										<c:when test="${business.status == true}">
											<img alt="" src="/images/ticket/business_pre.png" class="seat--2--${business.name}" onclick="selectSeat(2, 'b', '${business.name}');">
										</c:when>
										<c:otherwise>
											<img alt="" src="/images/ticket/business_not.png" class="seat--2--${business.name}" onclick="selectSeat(2, 'b', '${business.name}');">
										</c:otherwise>
									</c:choose>
									<%-- 좌석별 여백 --%>
									<c:choose>
										<c:when test="${b % 6 == 0}">
											<div style="height: 53px;"></div>
										</c:when>
										<c:when test="${b % 2 == 0}">
											<span style="margin: 37px;"> </span>
										</c:when>
										<c:when test="${b % 2 == 1}">
											<span style="margin: 1px;"> </span>
										</c:when>
									</c:choose>
									<c:set var="b" value="${b + 1}" />
								</c:forEach>
							</div>
							<div class="b--blank--div"></div>
						</c:if>
	
						<!-- 이코노미 좌석 -->
						<div class="e--seat">
							<c:set var="e" value="1" />
							<c:forEach var="economy" items="${sch2EcList}">
								<c:choose>
									<c:when test="${ticketList.get(1).seatGrade.equals(\"이코노미\") == false}">
										<img alt="" src="/images/ticket/economy_false.png" class="seat--2--${economy.name}" onclick="selectSeat(2, 'e', '${economy.name}');">
									</c:when>
									<c:when test="${economy.status == true}">
										<img alt="" src="/images/ticket/economy_pre.png" class="seat--2--${economy.name}" onclick="selectSeat(2, 'e', '${economy.name}');">
									</c:when>
									<c:otherwise>
										<img alt="" src="/images/ticket/economy_not.png" class="seat--2--${economy.name}" onclick="selectSeat(2, 'e', '${economy.name}');">
									</c:otherwise>
								</c:choose>
	
								<c:choose>
									<c:when test="${e % 9 == 0}">
										<div style="height: 25.5px;"></div>
									</c:when>
									<c:when test="${e % 3 == 0}">
										<span style="margin: 25px;"> </span>
									</c:when>
								</c:choose>
								<c:set var="e" value="${e + 1}" />
							</c:forEach>
						</div>
					</div>
				</div>
			</div>
		</c:if>
		<!-- 오른쪽 -->
		<div style="width: 100%; margin-left: 20px" class="d-flex flex-column">
			<!-- 스케줄 정보 -->
			<!-- 첫 번째 스케줄 -->
			<div class="schedule--info" id="scheduleInfo1">
				<div>
					<ul class="info--title">
						<li><span class="material-symbols-outlined">flight</span>
						<li id="firstScheduleTitle">
							<c:choose>
								<c:when test="${ticketList.size() == 2}">
									첫 번째 여정
								</c:when>
								<c:otherwise>
									편도
								</c:otherwise>
							</c:choose>
						</li>
					</ul>
					<div class="departure--destination--airport">
						<ul>
							<li>출발지
							<li>${sch1Info.departureAirport}
						</ul>
						<span>▶</span>
						<ul>
							<li>도착지
							<li>${sch1Info.destinationAirport}
						</ul>
					</div>
					<p class="departure--destination--date">
						${sch1Info.strDepartureDate} ~ ${sch1Info.strArrivalDate}
					</p>
					<p class="seat--grade">
						${ticketList.get(0).seatGrade}					
					</p>
					<p class="seat--count">
						성인 ${ticketList.get(0).adultCount}&nbsp;<span style="color:#585858">ㅣ</span>&nbsp;
						소아 ${ticketList.get(0).childCount}&nbsp;<span style="color:#585858">ㅣ</span>&nbsp;
						유아 ${ticketList.get(0).infantCount}
					</p>
				</div>
			</div>
			<!-- 두 번째 스케줄 -->
			<c:if test="${ticketList.size() == 2}">
				<div class="schedule--info" id="scheduleInfo2">
					<div>
						<ul class="info--title">
							<li><span class="material-symbols-outlined">flight</span>
							<li>두 번째 여정
						</ul>
						<div class="departure--destination--airport">
							<ul>
								<li>출발지
								<li>${sch2Info.departureAirport}
							</ul>
							<span>▶</span>
							<ul>
								<li>도착지
								<li>${sch2Info.destinationAirport}
							</ul>
						</div>
						<p class="departure--destination--date">
							${sch2Info.strDepartureDate} ~ ${sch2Info.strArrivalDate}
						</p>
						<p class="seat--grade">
							${ticketList.get(1).seatGrade}					
						</p>
						<p class="seat--count">
							성인 ${ticketList.get(1).adultCount}&nbsp;<span style="color:#585858">ㅣ</span>&nbsp;
							소아 ${ticketList.get(1).childCount}&nbsp;<span style="color:#585858">ㅣ</span>&nbsp;
							유아 ${ticketList.get(1).infantCount}
						</p>
					</div>
				</div>
			</c:if>
				
			<hr>
			<!-- 선택된 좌석 정보 -->
			<!-- 첫 번째 스케줄 -->
			<div class="seat--info" id="seatInfo1">
				<ul class="info--title">
					<li><span class="material-symbols-outlined">airline_seat_recline_extra</span>
					<li>선택된 좌석 정보 <span class="seat--count--span">(현재 <span id="seatCount1" class="seat--count--span">0</span>석)</span>
				</ul>
				<div class="seat--name--list"></div>
			</div>
			<div class="seat--info" id="seatInfo2">
				<ul class="info--title">
					<li><span class="material-symbols-outlined">airline_seat_recline_extra</span>
					<li>선택된 좌석 정보 <span class="seat--count--span">(현재 <span id="seatCount2" class="seat--count--span">0</span>석)</span>
				</ul>
				<br>
				<div class="seat--name--list"></div>
			</div>
			
			<!-- 다음 페이지 or 선택 완료 버튼 -->
			<div class="btn--div">
				<button type="button" class="blue--btn--middle" id="nextSeatBtn">
					<ul class="d-flex justify-content-center" style="margin: 0;">
						<li style="margin-right: 4px;">다음
						<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 25px; margin-top: 3px;">arrow_forward</span>
					</ul>
				</button>
				<button type="button" class="blue--btn--middle" id="prevSeatBtn">
					<ul class="d-flex justify-content-center" style="margin: 0;">
						<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 25px; margin-top: 3px;">arrow_back</span>
						<li style="margin-left: 4px;">이전
					</ul>
				</button>
				<form action="/ticket/payment" method="get">
					<input type="hidden" name="adultCount">
					<input type="hidden" name="childCount">
					<input type="hidden" name="infantCount">
					<input type="hidden" name="scheduleId">
					<input type="hidden" name="seatNames">
					<input type="hidden" name="seatGrade">
					<!-- 왕복일 때에만 -->
					<c:if test="${ticketList.size() == 2}">
						<input type="hidden" name="scheduleId2">
						<input type="hidden" name="seatNames2">
						<input type="hidden" name="seatGrade2">
					</c:if>
					
					<button type="submit" class="blue--btn--middle" id="choiceCompleteBtn">
						<ul class="d-flex justify-content-center" style="margin: 0;">
							<li style="margin-right: 4px;">선택 완료
							<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 25px; margin-top: 3px;">done</span>
						</ul>
					</button>
				</form>
			</div>		
		</div>
	</div>

</main>

<script>
	// 좌석 선택 완료 버튼 누르면 같이 보낼 데이터들
	let adultCount = ${ticketList.get(0).adultCount};
	let childCount = ${ticketList.get(0).childCount};
	let infantCount = ${ticketList.get(0).infantCount};
	let scheduleId1 = ${ticketList.get(0).scheduleId};
	let seatNames1 = new Array();
	let seatGrade1 = `${ticketList.get(0).seatGrade}`;

	// 1번 스케줄에 운항하는 비행기
	let airplaneId1 = ${ticketList.get(0).airplaneId};
	// 스케줄별로 선택할 좌석 수
	let totalSeatCount = ${totalSeatCount};
	// 1번 스케줄에 현재 선택한 좌석 개수
	let seatCount1 = 0;
	// 여정 개수 (1 == 편도, 2 == 왕복)
	let scheduleCount = ${ticketList.size()};
	// 현재 여정 순서
	let scheduleNumber = 1;
	
	// 예외 방지
	let airplaneId2;
	let scheduleId2;
	let seatNames2;
	let seatGrade2;
	let seatCount2 = 0;
</script>

<!-- 왕복인 경우 -->	
<c:if test="${ticketList.size() == 2}">
	<script>
		$("#nextSeatBtn").show();
		$("#choiceCompleteBtn").hide();
	
		// 좌석 선택 완료 버튼 누르면 같이 보낼 데이터들
		scheduleId2 = ${ticketList.get(1).scheduleId};
		seatNames2 = new Array();
		seatGrade2 = `${ticketList.get(1).seatGrade}`;
		// 2번 스케줄에 운항하는 비행기
		airplaneId2 = ${ticketList.get(1).airplaneId};
		
		// 2번 스케줄에 현재 선택한 좌석 개수
		seatCount2 = 0;
	</script>
</c:if>

<script src="/js/ticket.js"></script>
<script src="/js/seat.js"></script>

<input type="hidden" name="menuName" id="menuName" value="항공권 예약">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>


<details>
<summary> 👉🏻 seat.js </summary>
  
```java
	
$(document).ready(function() {
	
	// 항공기별 좌석 여백 세팅
	if (airplaneId1 == 1) {
		$("#sch1Airplane .f--blank--div").css("height", "258px");
		$("#sch1Airplane .b--blank--div").css("height", "263px");
		$("#sch1Airplane .b--seat").css("margin-left", "89px");
		$("#sch1Airplane .e--seat").css("margin-left", "80px");
	} else if (airplaneId1 == 2) {
		$("#sch1Airplane .top--blank--div").css("height", "580px");
		$("#sch1Airplane .b--blank--div").css("height", "230px");
	} else if (airplaneId1 == 3) {
		$("#sch1Airplane .top--blank--div").css("height", "580px");
		$("#sch1Airplane .b--blank--div").css("height", "247px");
	} else {
		$("#sch1Airplane .top--blank--div").css("height", "577px");
	}
	
	if (airplaneId2 == 1) {
		$("#sch2Airplane .f--blank--div").css("height", "258px");
		$("#sch2Airplane .b--blank--div").css("height", "263px");
		$("#sch2Airplane .b--seat").css("margin-left", "89px");
		$("#sch2Airplane .e--seat").css("margin-left", "80px");
	} else if (airplaneId2 == 2) {
		$("#sch2Airplane .top--blank--div").css("height", "580px");
		$("#sch2Airplane .b--blank--div").css("height", "230px");
	} else if (airplaneId2 == 3) {
		$("#sch2Airplane .top--blank--div").css("height", "580px");
		$("#sch2Airplane .b--blank--div").css("height", "247px");
	} else {
		$("#sch2Airplane .top--blank--div").css("height", "577px");
	}
	
	// (왕복 시에만 활성화) 다음 스케줄 좌석 선택으로
	$("#nextSeatBtn").on("click", function() {
		scheduleNumber = 2;
		$("#sch1Airplane, #nextSeatBtn, #scheduleInfo1, #seatInfo1").hide();
		$("#sch2Airplane, #choiceCompleteBtn, #scheduleInfo2, #seatInfo2, #prevSeatBtn").show();
	});
	
	// (왕복 시에만 활성화) 이전 스케줄 좌석 선택으로
	$("#prevSeatBtn").on("click", function() {
		scheduleNumber = 1;
		$("#sch1Airplane, #nextSeatBtn, #scheduleInfo1, #seatInfo1").show();
		$("#sch2Airplane, #choiceCompleteBtn, #scheduleInfo2, #seatInfo2, #prevSeatBtn").hide();
	});
	
	// 좌석 선택 완료 버튼
	$("#choiceCompleteBtn").on("click", function() {
		if (scheduleCount == 2) {
			if (seatCount1 != totalSeatCount || seatCount2 != totalSeatCount) {
				alert("선택되지 않은 좌석이 존재합니다.");
				return false;
			}
		} else {
			if (seatCount1 != totalSeatCount) {
				alert("선택되지 않은 좌석이 존재합니다.");
				return false;
			}
		}
		
		// 좌석 정보 정렬
		seatNames1.sort();
		
		// 데이터 넘기기
		$(`input[name="adultCount"]`).val(adultCount);
		$(`input[name="childCount"]`).val(childCount);
		$(`input[name="infantCount"]`).val(infantCount);
		
		$(`input[name="scheduleId"]`).val(scheduleId1);
		$(`input[name="seatNames"]`).val(seatNames1);
		$(`input[name="seatGrade"]`).val(seatGrade1);
		
		// 왕복일 때에만
		if (scheduleCount == 2) {
			// 좌석 정보 정렬
			seatNames2.sort();
			$(`input[name="scheduleId2"]`).val(scheduleId2);
			$(`input[name="seatNames2"]`).val(seatNames2);
			$(`input[name="seatGrade2"]`).val(seatGrade2);
		}
		
	});
});

// 좌석 선택
function selectSeat(sch, type, seatName) {
	
	if (type == 'e') {
		// 선택
		if ($(`.seat--${sch}--${seatName}`).attr("src") == "/images/ticket/economy_not.png") {
			if (sch == 1 && seatCount1 < totalSeatCount) {
				seatNames1.push(seatName);
				seatCount1 ++;
			} else if (sch == 2 && seatCount2 < totalSeatCount) {
				seatNames2.push(seatName);
				seatCount2 ++;
			} else {
				return;
			}
			$(`.seat--${sch}--${seatName}`).attr("src", "/images/ticket/economy_sel.png");
			showSeatInfo(seatName, "이코노미");
		
		// 선택 취소
		} else if ($(`.seat--${sch}--${seatName}`).attr("src") == "/images/ticket/economy_sel.png") {
			if (sch == 1) {
				seatNames1 = seatNames1.filter((n) => n != (seatName));
				seatCount1 --;
			} else {
				seatNames2 = seatNames2.filter((n) => n != (seatName));
				seatCount2 --;
			} 
			$(`.seat--${sch}--${seatName}`).attr("src", "/images/ticket/economy_not.png");
			$(`#${sch}ul${seatName}`).remove();
			
		}
		
	// 비즈니스 좌석이라면
	} else if (type == 'b') {
		
		// 선택
		if ($(`.seat--${sch}--${seatName}`).attr("src") == "/images/ticket/business_not.png") {
			if (sch == 1 && seatCount1 < totalSeatCount) {
				seatNames1.push(seatName);
				seatCount1 ++;
			} else if (sch == 2 && seatCount2 < totalSeatCount) {
				seatNames2.push(seatName);
				seatCount2 ++;
			} else {
				return;
			}
			$(`.seat--${sch}--${seatName}`).attr("src", "/images/ticket/business_sel.png");
			showSeatInfo(seatName, "비즈니스");
			
		// 선택 취소
		} else if ($(`.seat--${sch}--${seatName}`).attr("src") == "/images/ticket/business_sel.png") {
			if (sch == 1) {
				seatNames1 = seatNames1.filter((n) => n != (seatName));
				seatCount1 --;
			} else {
				seatNames2 = seatNames2.filter((n) => n != (seatName));
				seatCount2 --;
			}
			$(`.seat--${sch}--${seatName}`).attr("src", "/images/ticket/business_not.png");
			$(`#${sch}ul${seatName}`).remove();
			
		}
		
	// 퍼스트 좌석이라면
	} else if (type == 'f') {
		
		// 선택 (r)
		if ($(`.seat--${sch}--${seatName}`).attr("src") == "/images/ticket/first_r_not.png") {
			if (sch == 1 && seatCount1 < totalSeatCount) {
				seatNames1.push(seatName);
				seatCount1 ++;
			} else if (sch == 2 && seatCount2 < totalSeatCount) {
				seatNames2.push(seatName);
				seatCount2 ++;
			} else {
				return;
			}
			$(`.seat--${sch}--${seatName}`).attr("src", "/images/ticket/first_r_sel.png");
			showSeatInfo(seatName, "퍼스트");
			
		// 선택 취소 (r)
		} else if ($(`.seat--${sch}--${seatName}`).attr("src") == "/images/ticket/first_r_sel.png") {
			if (sch == 1) {
				seatNames1 = seatNames1.filter((n) => n != (seatName));
				seatCount1 --;	
			} else {
				seatNames2 = seatNames2.filter((n) => n != (seatName));
				seatCount2 --;	
			}
			$(`.seat--${sch}--${seatName}`).attr("src", "/images/ticket/first_r_not.png");
			$(`#${sch}ul${seatName}`).remove();
			
		// 선택 (l)
		} else if ($(`.seat--${sch}--${seatName}`).attr("src") == "/images/ticket/first_l_not.png") {
			if (sch == 1 && seatCount1 < totalSeatCount) {
				seatNames1.push(seatName);
				seatCount1 ++;
			} else if (sch == 2 && seatCount2 < totalSeatCount) {
				seatNames2.push(seatName);
				seatCount2 ++;
			} else {
				return;
			}
			$(`.seat--${sch}--${seatName}`).attr("src", "/images/ticket/first_l_sel.png");
			showSeatInfo(seatName, "퍼스트");
			
		// 선택 취소 (l)
		} else if ($(`.seat--${sch}--${seatName}`).attr("src") == "/images/ticket/first_l_sel.png") {
			if (sch == 1) {
				seatNames1 = seatNames1.filter((n) => n != (seatName));
				seatCount1 --;
			} else {
				seatNames2 = seatNames2.filter((n) => n != (seatName));
				seatCount2 --;
			}
			$(`.seat--${sch}--${seatName}`).attr("src", "/images/ticket/first_l_not.png");
			$(`#${sch}ul${seatName}`).remove();
			
		}
	}
	$("#seatCount1").text(seatCount1);
	$("#seatCount2").text(seatCount2);
}

// 선택된 좌석 정보 보이게
function showSeatInfo(seatName, seatGrade) {
	let newUl = $(`<ul class="seat--ul">`);
	newUl.attr("id", `${scheduleNumber}ul${seatName}`);
	newUl.append(`<li><div>좌석번호 : ${seatName}</div><button class="close--button" id="close--${scheduleNumber}--${seatName}">
					<span class="material-symbols-outlined">close</span></button></li>`);
	
	newUl.append(`<li>좌석등급 : ${seatGrade}</li>`);
	$(`#seatInfo${scheduleNumber} .seat--name--list`).append(newUl);
	
	$(`#close--${scheduleNumber}--${seatName}`).on("click", function() {
		$(`.seat--${scheduleNumber}--${seatName}`).click();
	});
}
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
