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
💬 *네이버 이메일 SMTP 프로토콜을 이용한 비밀번호 변경 기능*

<details>
<summary> 👉🏻 Contents  </summary>

<ul>
    <li>사용자 정보를 이용해 아이디 찾기 </li>
    <li>이메일 입력 후 발송된 인증 코드와 입력한 인증 코드가 같으면 비밀번호 변경 가능 </li>
</ul>
</details>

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

### 4️⃣ 항공권 예약
💬 *날짜 / 좌석 선택*

<details>
<summary> 👉🏻 Contents  </summary>
<ul>
    <li>출발지 / 도착지 선택 기능(ajax 통신) </li>
    <li>나이 계산기 </li>
    <li>스케줄 운항에 따라 항공기 종류와 좌석 배치가 다르게 출력 되도록 설계 </li>
    <li>이미 예약된 좌석은 선택 불가능 </li>
</ul>
</details>

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/0831be29-1c67-401a-9d5d-877ed8e7fddd"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/0f968387-e379-47a7-9bb4-1bc43380b4f9"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/87c8175b-a23d-4441-bcd5-d7d3f798f5be"> </img></td>
         <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/accd2562-5406-4240-bcaf-e5118ad2028e"> </img></td>
   </tr>
   <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/bcfe2aa3-8ff3-4703-b6a3-3af78eb1514a"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/aa2db3e8-c960-49d3-8a0d-8386521b9e34"> </img></td>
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
<br>

### 💬 *항공권 예약 - 결제*

<details>
<summary> 👉🏻 Contents  </summary>

<ul>
    <li>선택한 티켓 옵션과 좌석 번호 조회 </li>
    <li>탑승객 정보 입력 </li>
    <li>결제 요청 시 예약 내역, 탑승객 정보, 예약 좌석 내역, 결제 내역 데이터 추가 </li>
</ul>
</details>

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/1f31fce9-5082-4322-ba55-b0c887f4d61d"> </img></td>
   </tr>
</table>

<details>
<summary> 👉🏻 detail.jsp </summary>
  
```java

<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>

<link rel="stylesheet" href="/css/ticket.css">

<!-- 구매한 항공권 상세 페이지 -->

<main class="d-flex flex-column">
	<h2 class="page--title">항공권 구매 내역</h2>
	<hr>
	<br>
	
	<div class="d-flex flex-column align-items-center" style="width: 100%;">
		
			<h5 class="small--title" style="margin-bottom: 35px;">
				<span class="material-symbols-outlined">airplane_ticket</span>
				<span>항공권 정보</span>
			</h5>
			<div id="ticketBackground">
				<div class="d-flex flex-column justify-content-between" style="height: 100%; width: 690px; margin-right: 30px">
					<p>
						<span class="var--span">출발지/도착지</span> 
						<span class="var--span--eng">FROM/TO</span>
						<span class="value--span" style="font-size: 20px; font-weight: 600">${ticket.departure} → ${ticket.destination}</span>
					</p>
					<p>
						<span class="var--span">항공편명</span>
						<span class="var--span--eng">FLIGHT</span>
						<span class="value--span">${ticket.airplaneName}</span>
					</p>
					<p>
						<span class="var--span">출발일/도착일</span> 
						<span class="var--span--eng">DATE</span>
						<span class="value--span">${ticket.formatDepartureDate2()} ~ ${ticket.formatArrivalDate()}</span>
					</p>
					<p>
						<span class="var--span">좌석</span>
						<span class="var--span--eng">SEAT</span>
						<span class="value--span">
							<c:choose>
								<c:when test="${reservedSeatList.isEmpty()}">
									-
								</c:when>
								<c:otherwise>
									<c:forEach var="seat" items="${reservedSeatList}">
										${seat.seatName}&nbsp;	
									</c:forEach>
								</c:otherwise>
							</c:choose>
						</span>
					</p>
					<p style="text-align: right; color: #595959">${ticket.id}</p>
				</div>
				
				<div style="width: 228px;">
					<p class="grade--p">
						<c:choose>
							<c:when test="${ticket.seatGrade.equals(\"이코노미\")}">
								Economy
							</c:when>
							<c:when test="${ticket.seatGrade.equals(\"비즈니스\")}">
								Business
							</c:when>
							<c:otherwise>
								First
							</c:otherwise>
						</c:choose>
					</p>
					<p>
						<span class="var--span--eng--s">FROM</span>
						<span class="value--span--s">${ticket.departure}</span>
					</p>
					<p>
						<span class="var--span--eng--s">TO</span>
						<span class="value--span--s">${ticket.destination}</span>
					</p>
					<p>
						<span class="var--span--eng--s">FLIGHT</span>
						<span class="value--span--s">${ticket.airplaneName}</span>
					</p>
					<p>
						<span class="var--span--eng--s">DATE</span>
						<span class="value--span--s">${ticket.formatDepartureDate2()}</span>
					</p>
					<p>
						<span class="var--span--eng--s">PASSENGER</span>
						<span class="value--span--s">
							성인${ticket.adultCount}
							<c:if test="${ticket.childCount != 0}">
								&nbsp;소아${ticket.childCount}
							</c:if>
							<c:if test="${ticket.infantCount != 0}">
								&nbsp;유아${ticket.infantCount}
							</c:if>
						</span>
					</p>
				</div>
			
				
			</div>
		
		<div style="width: 900px;" class="d-flex flex-column align-items-center">
			<c:if test="${passengerList.isEmpty() == false}">
				<br><br>
				<hr style="width: 1000px; margin-left: -50px;">
				<br>	
	
				<h5 class="small--title">
					<span class="material-symbols-outlined">group</span>
					<span>탑승객 정보</span>
				</h5>
				<table border="1" class="list--table" id="passengerTable">
					<thead>
					<tr>
						<th>번호</th>
						<th>성별</th>
						<th>성명</th>
						<th>생년월일</th>
					</tr>
					</thead>
					<tbody>
					
					<c:set var="i" value="1"/>
					<c:forEach var="passenger" items="${passengerList}">
						<tr>
							<td>
								${i}
							</td>
							<td>
								<c:choose>
									<c:when test="${passenger.gender.equals(\"M\")}">
										남성
									</c:when>
									<c:otherwise>
										여성
									</c:otherwise>
								</c:choose> 
							</td>
							<td>
								${passenger.name}
							</td>
							<td>
								${passenger.birthDate}
							</td>
						</tr>
						<c:set var="i" value="${i + 1}"/>
					</c:forEach>
					</tbody>
				</table>
			</c:if>
			
			<br><br>
			<hr style="width: 1000px; margin-left: -50px;">
			<br>	
			
			<h5 class="small--title">
				<span class="material-symbols-outlined" style="margin-top: 1px;">credit_card</span>
				<span>결제 정보</span>
			</h5>
			<table border="1" class="list--table" id="paymentTable">
				<thead>
				<tr>
					<th>구분</th>
					<th>결제번호</th>
					<th>결제금액</th>
					<th>상태</th>
				</tr>
				</thead>
				<tbody>
					<tr>
						<td>
							<c:choose>
								<c:when test="${ticket.paymentType == 0}">
									카카오페이
								</c:when>
								<c:otherwise>
									마일리지 결제
								</c:otherwise>
							</c:choose>
						</td>
						<td>
							${ticket.tid}
						</td>
						<td>
							${ticket.formatAmount()}
							<c:choose>
								<c:when test="${ticket.paymentType == 1}">
									마일
								</c:when>
								<c:otherwise>
									원
								</c:otherwise>
							</c:choose>
						</td>
						<td>
							<c:choose>
								<c:when test="${ticket.status == 2}">
									<span style="font-weight: 500; color: #c6c6c6;">환불처리</span>
								</c:when>
								<c:when test="${ticket.status == 1}">
									<span style="font-weight: 500; color: #436195;">결제완료</span>
								</c:when>
							</c:choose>
						</td>
					</tr>
				</tbody>
			</table>
			<div class="d-flex justify-content-center" style="width: 100%; margin: 70px 0 40px;">
				<c:choose>
					<%-- 관리자라면 --%>
					<c:when test="${principal.userRole.equals(\"관리자\")}">
						<button type="button" class="blue--btn--middle" style="padding-left: 9px; background-color: gray" onclick="location.href='/manager/ticketList/1'">
							<ul class="d-flex justify-content-center" style="margin: 0;">
								<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 26px; margin-top: 1px; margin-right: 5px;">keyboard_backspace</span>
								<li>목록
							</ul>
						</button>
					</c:when>
					<%-- 회원이라면 (소셜회원, 회원, 비회원 모두 포함) --%>
					<c:otherwise>
						<button type="button" class="blue--btn--middle" style="padding-left: 9px; background-color: gray" onclick="location.href='/ticket/list/1'">
							<ul class="d-flex justify-content-center" style="margin: 0;">
								<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 26px; margin-top: 1px; margin-right: 5px;">keyboard_backspace</span>
								<li>목록
							</ul>
						</button>
					</c:otherwise>
				</c:choose>
				<%-- 티켓이 환불 가능한 상태인지 확인 --%>
				<c:if test="${ticket.checkRefundable()}">
					<%-- 현재 로그인한 사용자와 티켓 예약자가 동일한지 확인 --%>
					<c:if test="${ticket.memberId.equals(principal.id)}">
						<span style="margin: 0 30px"></span>
						<button class="blue--btn--middle" style="padding: 8px 12px 4px 5px;" id="refundBtn">
							<ul class="d-flex justify-content-center">
								<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 26px; margin-top: 1px;">attach_money</span>
								<li style="margin-left: 4px;">환불 신청
							</ul>
						</button>
					</c:if>
				</c:if>
			</div>
		</div>
	</div>
	
	<div class="modal fade header--modal refund--modal">
		<div class="modal-dialog" style="max-width: 500px;">
			<div class="modal-content">
				<div class="modal--title--div">
					<h4 class="modal--title">환불 신청</h4>
					<button class="close--button" onclick="$('.refund--modal').modal('hide');">
						<span class="material-symbols-outlined">close</span>
					</button>
				</div>
				<div class="modal-body">
					<div class="d-flex justify-content-center flex-column align-items-center" style="margin: 10px;">
						
						<h5>
							<c:choose>
								<c:when test="${ticket.scheduleType == 1}">
									국내선 ㅣ 성인 1인 기준 환불 수수료
								</c:when>
								<c:otherwise>국제선 ㅣ 성인 1인 기준 환불 수수료</c:otherwise>
							</c:choose>
						</h5>
						<br>
						<table border="1" id="feeTable" class="list--table">
							<thead>
								<tr>
									<th>출발일 기준 환불 신청일</th>
									<th>금액</th>
								</tr>
							</thead>
							<tbody>
								<c:forEach var="refundFee" items="${refundFeeList}">
									<tr>
										<td>
											<c:choose>
												<c:when test="${refundFeeList.size() == 1}">
													전체
												</c:when>
												<c:otherwise>
													${refundFee.criterion}일 이전
												</c:otherwise>
											</c:choose>
										</td>
										<c:choose>
											<c:when test="${ticket.paymentType == 0}">
												<td>${refundFee.formatFee()}원</td>											
											</c:when>
											<c:otherwise>
												<td>${refundFee.formatMilesFee()}마일</td>											
											</c:otherwise>
										</c:choose>
									</tr>
								</c:forEach>
							</tbody>
						</table>
						<p style="text-align: left; font-size: 14px; color: gray; margin-top: 5px; margin-right: 30px;">
							소아는 성인 수수료의 ${Define.childPriceRate()}% 만큼 책정됩니다.
							<br>
							유아는 수수료를 지불하지 않습니다.
						</p>
					
						<br>
						<form action="/payment/refund" method="post">
							<input type="hidden" name="tid" value="${ticket.tid}">
							<input type="hidden" name="paymentAmount" value="${ticket.amount}">
							<input type="hidden" name="ticketType" value="${type}">
							<input type="hidden" name="dayCount" value="">
							<input type="hidden" name="scheduleType" value="${ticket.scheduleType}">
 							<input type="hidden" name="adultCount" value="${ticket.adultCount}">
 							<input type="hidden" name="childCount" value="${ticket.childCount}">
 							<input type="hidden" name="ticketId" value="${ticket.id}">
							<button class="search--btn" id="refundReqBtn" type="submit">
								<ul class="d-flex justify-content-center" style="margin: 0;">
									<li style="height: 24px; margin-right: 2px;">신청
									<li style="height: 24px;"><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 18px; padding-top: 4px;">touch_app</span>
								</ul>
							</button>
						</form>
					</div>
				</div>
			</div>
		</div>
	</div>

</main>

<script>
	
	$(document).ready(function() {
		
		let curDate = new Date();
		let depDate = stringToDate(`${ticket.formatDepartureDate()}`);
		// 출발날짜 - 현재날짜
		let dayCount = calculateDayDiff(depDate, curDate);
		$("input[name=\"dayCount\"]").val(dayCount);
		
		let schType = ${ticket.scheduleType};
		
		$("#refundBtn").on("click", function() {
			
			if (schType == 2) {
				if (dayCount >= 90) {
					$("#feeTable tbody tr").eq(0).addClass("target--fee");
				} else if (dayCount >= 60) {
					$("#feeTable tbody tr").eq(1).addClass("target--fee");
				} else if (dayCount >= 15) {
					$("#feeTable tbody tr").eq(2).addClass("target--fee");
				} else if (dayCount >= 4) {
					$("#feeTable tbody tr").eq(3).addClass("target--fee");
				} else {
					$("#feeTable tbody tr").eq(4).addClass("target--fee");
				}
			}
			$(".refund--modal").modal();
		});
		
		$("#refundReqBtn").on("click", function() {
			
			let isRefund = confirm("환불 수수료가 부과됩니다.\n환불을 진행하시겠습니까?");
			return isRefund;
			
		});
		
	});
	
</script>


<script src="/js/ticket.js"></script>

<input type="hidden" name="menuName" id="menuName" value="항공권 구매 내역">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<details>
<summary> 👉🏻 payment.jsp  </summary>
  
```java

<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>

<link rel="stylesheet" href="/css/payment.css">

<!-- 탑승객 정보 입력 및 결제 페이지 -->

<main class="d-flex flex-column">
	<h2 class="page--title">항공권 예약</h2>
	<hr>
	<br>
	
	<div class="d-flex justify-content-center" style="width: 100%;">
		<div style="width: 900px;">
			<h5 class="small--title">
				<span class="material-symbols-outlined">airplane_ticket</span>
				<span>여정 정보</span>
			</h5>
			<div>
				<div class="ticket--div" id="ticketDiv1">
					<h6>
						<c:choose>
							<c:when test="${ticket.scheduleId2 != null}">
								가는 편
							</c:when>
							<c:otherwise>
								편도
							</c:otherwise>
						</c:choose>
					</h6>
					<p class="destination--departure">
						<span>${sch1Info.departureAirport}</span>
						<span>▶</span>
						<span>${sch1Info.destinationAirport}</span>
					</p>
					<p class="flight--date">${sch1Info.strDepartureDate}&nbsp;~&nbsp;${sch1Info.strArrivalDate}&nbsp;(${sch1Info.flightTime})</p>
					<p class="seat--list">
						<span>${sch1Info.airplaneName}</span>
						&nbsp;<span style="color: rgba(0, 0, 0, 0.6)">ㅣ</span>&nbsp;
						<span>${ticket.seatGrade}석</span>
						&nbsp;<span style="color: rgba(0, 0, 0, 0.6)">ㅣ</span>&nbsp;&nbsp;
						<span>좌석번호</span>&nbsp;
						<c:forEach var="seat" items="${ticket.seatNames}">
							<span style="color: #505050; font-weight: 400">${seat}</span>&nbsp;
						</c:forEach>
					</p>
				</div>
				<c:if test="${ticket.scheduleId2 != null}">
				<br>
				<div class="ticket--div" id="ticketDiv1">
					<h6>오는 편</h6>
					<p class="destination--departure">
						<span>${sch2Info.departureAirport}</span>
						<span>▶</span>
						<span>${sch2Info.destinationAirport}</span>
					</p>
					<p class="flight--date">${sch2Info.strDepartureDate}&nbsp;~&nbsp;${sch2Info.strArrivalDate}&nbsp;(${sch1Info.flightTime})</p>
					<p class="seat--list">
						<span>${sch2Info.airplaneName}</span>
						&nbsp;<span style="color: rgba(0, 0, 0, 0.6)">ㅣ</span>&nbsp;
						<span>${ticket.seatGrade2}석</span>
						&nbsp;<span style="color: rgba(0, 0, 0, 0.6)">ㅣ</span>&nbsp;&nbsp;
						<span>좌석번호</span>&nbsp;
						<c:forEach var="seat" items="${ticket.seatNames2}">
							<span style="color: #505050; font-weight: 400">${seat}</span>&nbsp;
						</c:forEach>
					</p>
				</div>
				</c:if>
			</div>
			<br>
			<hr style="width: 1000px; margin-left: -50px;">
			<br>
			<!-- 여기서부터 탑승객 정보 입력 -->
			<h5 class="small--title">
				<span class="material-symbols-outlined">group</span>
				<span>탑승객 정보</span>
			</h5>
			<label id="checkCurrentUserLabel"><input type="checkbox" id="checkCurrentUser">&nbsp;&nbsp;예약자 본인을 탑승객에 포함</label>
			<div class="passenger--info--list">
				<!-- 성인 -->
				<table border="1">
					<tr>
						<th>구분</th>
						<th>성별</th>
						<th>성명</th>
						<th>생년월일</th>
					</tr>
					<c:forEach var="i" begin="0" end="${ticket.adultCount - 1}">
						<tr class="passenger--tr" id="passenger${i + 1}">
							<td class="age--td">
								성인 ${i + 1}
							</td>
							<td class="gender--td">
								<input type="radio" value="M" name="gender${i + 1}" id="genderM${i + 1}" checked>
								<label for="genderM${i + 1}">남성</label>
								&nbsp;&nbsp;
								<input type="radio" value="F" name="gender${i + 1}" id="genderF${i + 1}">
								<label for="genderF${i + 1}">여성</label>
							</td>
							<td class="name--td">
								<input type="text" name="name${i + 1}" value="d">
							</td>
							<td class="birth--td">
								<input type="text" name="birth${i + 1}" placeholder="yyyy-mm-dd" value="2000-01-05">
							</td>
						</tr>
					</c:forEach>
				</table>
				<!-- 소아 -->
				<c:if test="${ticket.childCount != 0}">
					<br>
					<table border="1">
						<tr>
							<th>구분</th>
							<th>성별</th>
							<th>성명</th>
							<th>생년월일</th>
						</tr>
						<c:forEach var="i" begin="0" end="${ticket.childCount - 1}">
							<tr class="passenger--tr" id="passenger${ticket.adultCount + i + 1}">
								<td class="age--td">
									소아 ${i + 1}
								</td>
								<td class="gender--td">
									<input type="radio" value="M" name="gender${ticket.adultCount + i + 1}" id="genderM${ticket.adultCount + i + 1}" checked>
									<label for="genderM${ticket.adultCount + i + 1}">남성</label>
									&nbsp;&nbsp;
									<input type="radio" value="F" name="gender${ticket.adultCount + i + 1}" id="genderF${ticket.adultCount + i + 1}">
									<label for="genderF${ticket.adultCount + i + 1}">여성</label>
								</td>
								<td class="name--td">
									<input type="text" name="name${ticket.adultCount + i + 1}" value="d">
								</td>
								<td class="birth--td">
									<input type="text" name="birth${ticket.adultCount + i + 1}" placeholder="yyyy-mm-dd" value="2020-01-05">
								</td>
							</tr>
						</c:forEach>
					</table>
				</c:if>
				<!-- 유아 -->
				<c:if test="${ticket.infantCount != 0}">
					<br>
					<table border="1">
						<tr>
							<th>구분</th>
							<th>성별</th>
							<th>성명</th>
							<th>생년월일</th>
						</tr>
						<c:forEach var="i" begin="0" end="${ticket.infantCount - 1}">
							<tr class="passenger--tr" id="passenger${ticket.adultCount + ticket.childCount + i + 1}">
								<td class="age--td">
									유아 ${i + 1}
								</td>
								<td class="gender--td">
									<input type="radio" value="M" name="gender${ticket.adultCount + ticket.childCount + i + 1}" id="genderM${ticket.adultCount + ticket.childCount + i + 1}" checked>
									<label for="genderM${ticket.adultCount + ticket.childCount + i + 1}">남성</label>
									&nbsp;&nbsp;
									<input type="radio" value="F" name="gender${ticket.adultCount + ticket.childCount + i + 1}" id="genderF${ticket.adultCount + ticket.childCount + i + 1}">
									<label for="genderF${ticket.adultCount + ticket.childCount + i + 1}">여성</label>
								</td>
								<td class="name--td">
									<input type="text" name="name${ticket.adultCount + ticket.childCount + i + 1}" value="d">
								</td>
								<td class="birth--td">
									<input type="text" name="birth${ticket.adultCount + ticket.childCount + i + 1}" placeholder="yyyy-mm-dd">
								</td>
							</tr>
						</c:forEach>
					</table>
				</c:if>
			</div>
			<br>
			<div class="d-flex justify-content-center" style="width: 100%; margin: 30px 0 40px;">
				<button class="blue--btn--middle" id="passengerInfoBtn">
					<ul class="d-flex justify-content-center">
						<li style="margin-right: 4px;">입력 완료
						<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 25px; margin-top: 3px;">done</span>
					</ul>
				</button>
			</div>
			<!-- 여기서부터 결제 정보 -->
			<div id="paymentDiv">
			<hr style="width: 1000px; margin-left: -50px;">
			<br>
				<h5 class="small--title">
					<span class="material-symbols-outlined">credit_card</span>
					<span>결제 정보</span>
				</h5>
				<div style="width: 100%; text-align: center;">
					<label><input type="radio" name="paymentType" value="0" checked>&nbsp;카카오페이</label>
					<span style="margin: 20px;"></span>
					<label><input type="radio" name="paymentType" value="1">&nbsp;마일리지</label>
				</div>
				<br>
				<div id="kakaoPayDiv">
					<table border="1" class="payment--table">
						<tr class="payment--tb--depth--1">
							<th colspan="2">
								<c:choose>
									<c:when test="${ticket.scheduleId2 != null}">
										여정 1 요금	
									</c:when>
									<c:otherwise>
										편도 요금
									</c:otherwise>
								</c:choose>
							</th>
						</tr>
						<tr class="payment--tb--depth--2">
							<td>${ticket.seatGrade}</td>
							<td><td>
						<tr class="payment--tb--depth--3">
							<td>성인 ${ticket.adultCount}인</td>
							<!-- 콤마 찍어서 나타내기 -->
							<td><fmt:formatNumber value="${sch1AdultPrice}" pattern="#,###"/>&nbsp;원</td>
						</tr>
						<c:if test="${ticket.childCount != 0}">
							<tr class="payment--tb--depth--3">
								<td>소아 ${ticket.childCount}인</td>
								<td><fmt:formatNumber value="${sch1ChildPrice}" pattern="#,###"/>&nbsp;원</td>
							</tr>
						</c:if>
						<c:if test="${ticket.infantCount != 0}">
							<tr class="payment--tb--depth--3">
								<td>유아 ${ticket.infantCount}인</td>
								<td><fmt:formatNumber value="${sch1InfantPrice}" pattern="#,###"/>&nbsp;원</td>
							</tr>
						</c:if>
						
						<!-- 왕복이라면 -->
						<c:if test="${ticket.scheduleId2 != null}">
							<tr class="payment--tb--depth--1">
								<th colspan="2">여정 2 요금</th>
							</tr>
							<tr class="payment--tb--depth--2">
								<td>${ticket.seatGrade2}</td>
								<td><td>
							</tr>
							<tr class="payment--tb--depth--3">
								<td>성인 ${ticket.adultCount}인</td>
								<!-- 콤마 찍어서 나타내기 -->
								<td><fmt:formatNumber value="${sch2AdultPrice}" pattern="#,###"/>&nbsp;원</td>
							</tr>
							<c:if test="${ticket.childCount != 0}">
								<tr class="payment--tb--depth--3">
									<td>소아 ${ticket.childCount}인</td>
									<td><fmt:formatNumber value="${sch2ChildPrice}" pattern="#,###"/>&nbsp;원</td>
								</tr>
							</c:if>
							<c:if test="${ticket.infantCount != 0}">
								<tr class="payment--tb--depth--3">
									<td>유아 ${ticket.infantCount}인</td>
									<td><fmt:formatNumber value="${sch2InfantPrice}" pattern="#,###"/>&nbsp;원</td>
								</tr>
							</c:if>
						</c:if>
						<tr>
							<th>총액</th>
							<th>
								<c:choose>
									<c:when test="${ticket.scheduleId2 != null}">
										<fmt:formatNumber value="${ticket.price + ticket.price2}" pattern="#,###"/>&nbsp;원
									</c:when>
									<c:otherwise>
										<fmt:formatNumber value="${ticket.price}" pattern="#,###"/>&nbsp;원
									</c:otherwise>
								</c:choose>
							</th>
						</tr>
					</table>
					<br>
					
					<div id="kakaoPayImgDiv">
						<img src="/images/kakao_pay.png" id="kakaoPayImg">
					</div>
				</div>
				
				<div id="milesPayDiv">
					<table border="1" class="payment--table">
						<tr class="payment--tb--depth--1">
							<th colspan="2">
								<c:choose>
									<c:when test="${ticket.scheduleId2 != null}">
										여정 1 요금	
									</c:when>
									<c:otherwise>
										편도 요금
									</c:otherwise>
								</c:choose>
							</th>
						</tr>
						<tr class="payment--tb--depth--2">
							<td>${ticket.seatGrade}</td>
							<td><td>
						<tr class="payment--tb--depth--3">
							<td>성인 ${ticket.adultCount}인</td>
							<!-- 콤마 찍어서 나타내기 -->
							<td><fmt:formatNumber value="${ticket.milesPrice(sch1AdultPrice)}" pattern="#,###"/>&nbsp;마일</td>
						</tr>
						<c:if test="${ticket.childCount != 0}">
							<tr class="payment--tb--depth--3">
								<td>소아 ${ticket.childCount}인</td>
								<td><fmt:formatNumber value="${ticket.milesPrice(sch1ChildPrice)}" pattern="#,###"/>&nbsp;마일</td>
							</tr>
						</c:if>
						<c:if test="${ticket.infantCount != 0}">
							<tr class="payment--tb--depth--3">
								<td>유아 ${ticket.infantCount}인</td>
								<td><fmt:formatNumber value="${ticket.milesPrice(sch1InfantPrice)}" pattern="#,###"/>&nbsp;마일</td>
							</tr>
						</c:if>
						
						<!-- 왕복이라면 -->
						<c:if test="${ticket.scheduleId2 != null}">
							<tr class="payment--tb--depth--1">
								<th colspan="2">여정 2 요금</th>
							</tr>
							<tr class="payment--tb--depth--2">
								<td>${ticket.seatGrade2}</td>
								<td><td>
							</tr>
							<tr class="payment--tb--depth--3">
								<td>성인 ${ticket.adultCount}인</td>
								<!-- 콤마 찍어서 나타내기 -->
								<td><fmt:formatNumber value="${ticket.milesPrice(sch2AdultPrice)}" pattern="#,###"/>&nbsp;마일</td>
							</tr>
							<c:if test="${ticket.childCount != 0}">
								<tr class="payment--tb--depth--3">
									<td>소아 ${ticket.childCount}인</td>
									<td><fmt:formatNumber value="${ticket.milesPrice(sch2ChildPrice)}" pattern="#,###"/>&nbsp;마일</td>
								</tr>
							</c:if>
							<c:if test="${ticket.infantCount != 0}">
								<tr class="payment--tb--depth--3">
									<td>유아 ${ticket.infantCount}인</td>
									<td><fmt:formatNumber value="${ticket.milesPrice(sch2InfantPrice)}" pattern="#,###"/>&nbsp;마일</td>
								</tr>
							</c:if>
						</c:if>
						<tr>
							<th>총액</th>
							<th>
								<c:choose>
									<c:when test="${ticket.scheduleId2 != null}">
										<fmt:formatNumber value="${ticket.milesPrice(ticket.price) + ticket.milesPrice(ticket.price2)}" pattern="#,###"/>&nbsp;마일
									</c:when>
									<c:otherwise>
										<fmt:formatNumber value="${ticket.milesPrice(ticket.price)}" pattern="#,###"/>&nbsp;마일
									</c:otherwise>
								</c:choose>
							</th>
						</tr>
					</table>
					<br>
					<div id="milesBtnDiv">
						<button type="submit" id="milesPayBtn" class="blue--btn--small" onclick="return confirm('마일리지 결제를 진행하시겠습니까?');">
							<ul class="d-flex justify-content-center" style="margin: 0;">
								<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px;">flight</span>
								<li style="margin-left: 4px;">Miles Pay
							</ul>
						</button>
					</div>
				</div>
			</div>
		</div>
	</div>
	
</main>

<script>

	let adultCount = ${ticket.adultCount};
	let childCount = ${ticket.childCount};
	let infantCount = ${ticket.infantCount};
	let scheduleId1 = ${ticket.scheduleId};
	let seatGrade1 = `${ticket.seatGrade}`;
	let seatNames1 = new Array();
	let price = ${ticket.price};
	let milesPrice = ${milesPrice};
	
	// 여정 개수 (1 == 편도, 2 == 왕복)
	let scheduleCount = 1;
	
	// 예외 방지
	let scheduleId2;
	let seatGrade2;
	let seatNames2;
	
	// 탑승객 연령 타입을 확인하기 위해 스케줄 1의 출발 날짜/시간에서 날짜만
	let testSch1DepartureDate = `${sch1Info.departureDate}`.substr(0, 10);
	
	// 모든 탑승객 정보 (티켓 정보와 함께 보낼 것)
	let passengerInfos = new Array();
	
</script>

<c:forEach var="seat" items="${ticket.seatNames}">
	<script>
		seatNames1.push(`${seat}`);
	</script>
</c:forEach>
	
<!-- 왕복이라면 -->
<c:if test="${ticket.scheduleId2 != null}">
	<script>
		scheduleCount = 2;
		let price2 = ${ticket.price2};
		let milesPrice2 = ${milesPrice2};
		scheduleId2 = ${ticket.scheduleId2};
		seatGrade2 = `${ticket.seatGrade2}`;
		seatNames2 = new Array();
		// 탑승객 타입을 확인하기 위해 스케줄 2의 출발 날짜/시간에서 날짜만
		let testSch2DepartureDate = `${sch2Info.departureDate}`.substr(0, 10);
	</script>
	<c:forEach var="seat" items="${ticket.seatNames2}">
		<script>
			seatNames2.push(`${seat}`);
		</script>
	</c:forEach>
</c:if>

<script src="/js/payment.js"></script>
<script src="/js/ticket.js"></script>

<input type="hidden" name="menuName" id="menuName" value="항공권 예약">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>


```
</details>

<details>
<summary> 👉🏻 payment.js  </summary>
  
```java

$(document).ready(function() {
	// 탑승객 입력 완료 버튼
	$("#passengerInfoBtn").on("click", function() {
		
		passengerInfos = [];
		
		// 탑승객 수	
		let passengerCount = $(".passenger--tr").length;
		
		for (let i = 1; i <= passengerCount; i++) {
			let targetTr = $(`#passenger${i}`);
			// 성인, 소아, 유아
			let ageType = targetTr.children().eq(0).text().trim().substr(0, 2);
			let target = targetTr.children().eq(0).text().trim().substr(0, 4);
			// M, F
			let gender = targetTr.children().eq(1).children(`input[name="gender${i}"]:checked`).val();
			
			// 성별이 선택되지 않은 경우
			if (typeof gender == "undefined") {
				alert(`${target}의 성별이 선택되지 않았습니다.`);
				$("#paymentDiv").hide();
				return false;
			}
			
			// 이름
			let nameInput = targetTr.children().eq(2).children(`input[name="name${i}"]`);
			let name = nameInput.val().replaceAll(" ", "");
			
			// 이름이 입력되지 않은 경우
			if (name == "") {
				alert(`${target}의 이름이 입력되지 않았습니다.`);
				nameInput.focus();
				$("#paymentDiv").hide();
				return false;
			}
			
			// 생년월일
			let birthInput = targetTr.children().eq(3).children(`input[name="birth${i}"]`);
			let birth = birthInput.val().replaceAll(" ", "");
			
			// 생년월일이 입력되지 않은 경우
			if (birth == "") {
				alert(`${target}의 생년월일이 입력되지 않았습니다.`);
				birthInput.focus();
				$("#paymentDiv").hide();
				return false;
			}
			
			birthDate = stringToDate(birth);
			// 날짜 형식이 잘못되었거나(yyyy-mm-dd), 존재하지 않는 날짜인 경우 
			if (birthDate == "error") {
				alert(`${target}의 생년월일이 유효하지 않습니다.\n형식을 확인해주시길 바랍니다.`);
				birthInput.focus();
				$("#paymentDiv").hide();
				return false;
			} 
			
			// 생년월일이 현재 날짜 이후인 경우
			if (birth > getCurrentDate()) {
				alert(`${target}의 생년월일이 유효하지 않습니다.\n입력된 생년월일이 현재 날짜 이후입니다.`);
				birthInput.focus();
				$("#paymentDiv").hide();
				return false;
			}
			
			// 선택된 탑승객의 타입과 생년월일 범위가 일치하는지 확인
			
			// 스케줄1 출발 날짜에 따른 연령 타입 확인
			let calculatedAgeType1 = calculateAgeType(birthDate, stringToDate(testSch1DepartureDate));
			
			// 입력한 생년월일이 연령 타입에 부합하는지 확인
			if (ageType != calculatedAgeType1) {
				alert(`${target}의 생년월일이 유효하지 않습니다.\n입력된 생년월일은 ${calculatedAgeType1}에 해당합니다.`);
				birthInput.focus();
				$("#paymentDiv").hide();
				return false;
			}
		
			// 왕복인 경우
			// 스케줄2 출발 날짜에 따른 연령 타입 확인
			let calculatedAgeType2;
			if (scheduleCount == 2) {
				calculatedAgeType2 = calculateAgeType(birthDate, stringToDate(testSch2DepartureDate));
				// 스케줄1과 스케줄2의 출발 날짜에 따른 연령 타입이 서로 다른 경우
				if (calculatedAgeType1 != calculatedAgeType2) {
					alert(`여정 2의 출발 날짜에는 ${target}의 유형이 ${calculatedAgeType2}(이)가 됩니다.\n항공권을 따로 예매해주시길 바랍니다.`);
					birthInput.focus();
					$("#paymentDiv").hide();
					return false;
				}
			}
			
			// 해당 탑승객 정보		
			passengerInfos.push(`${ageType}_${gender}_${name}_${birth}`);
		}
		
		$("#paymentDiv").show();
		window.scrollTo(0, document.body.scrollHeight);
	});
	
	// 현재 예약자를 탑승객에 포함할 건지 선택하는 체크박스
	// 선택 시 현재 로그인된 user의 회원 정보에서 받아옴
	$("#checkCurrentUser").on("change", function() {
	
		let targetTr = $("#passenger1");
		let genderM = targetTr.children().eq(1).children("input").eq(0);
		let genderF = targetTr.children().eq(1).children("input").eq(1);
		let name = targetTr.children().eq(2).children("input");
		let birth = targetTr.children().eq(3).children("input");
		
		// 체크
		if ($(this).is(":checked")) {
			
			$.ajax({
				type: 'GET',
				url: '/loginMemberInfo'
			})
			.done((res) => {
				// 회원 정보 불러와서 데이터 넣기
				if (res.gender == 'M') {
					genderM.prop("checked", true);
				} else {
					genderF.prop("checked", true);
				}
				name.val(res.korName);
				birth.val(res.birthDate);
			})
			.fail((error) => {
				console.log(error);
			});
			
		// 체크 해제
		} else {
			targetTr.children().eq(1).children("input").prop("checked", false);
			name.val("");
			birth.val("");
		}
		
	});
	
	$("#kakaoPayImg").on("click", function() {
		let ticket;
		// 편도면
		if (scheduleCount == 1) {
			ticket = {
				adultCount: adultCount,
				childCount: childCount,
				infantCount: infantCount,
				scheduleId: scheduleId1,
				seatGrade: seatGrade1,
				seatNames: seatNames1,
				price: price,
				passengerInfos: passengerInfos,
				totalAmount: price,
				quantity: scheduleCount
			}
		// 왕복이면
		} else {
			ticket = {
				adultCount: adultCount,
				childCount: childCount,
				infantCount: infantCount,
				scheduleId: scheduleId1,
				seatGrade: seatGrade1,
				seatNames: seatNames1,
				price: price,
				scheduleId2: scheduleId2,
				seatGrade2: seatGrade2,
				seatNames2: seatNames2,
				passengerInfos: passengerInfos,
				price2: price2,
				totalAmount: price + price2,
				quantity: scheduleCount
			}
		}
		console.log(ticket);
		
		$.ajax({
			type: "POST",
			url: "/payment/request",
			contentType: "application/json; charset=UTF-8",
			data: JSON.stringify(ticket),
			dataType: "text" // 이거 하니까 "parsererror" 해결
		})
		.done((res) => {
			location.href=`${res}`;
		})
		.fail((error) => {
			console.log(error);
		});
	});
	
	$("#milesPayBtn").on("click", function() {
		let ticket;
		// 편도면
		if (scheduleCount == 1) {
			ticket = {
				adultCount: adultCount,
				childCount: childCount,
				infantCount: infantCount,
				scheduleId: scheduleId1,
				seatGrade: seatGrade1,
				seatNames: seatNames1,
				milesPrice: milesPrice,
				passengerInfos: passengerInfos
			}
		// 왕복이면
		} else {
			ticket = {
				adultCount: adultCount,
				childCount: childCount,
				infantCount: infantCount,
				scheduleId: scheduleId1,
				seatGrade: seatGrade1,
				seatNames: seatNames1,
				milesPrice: milesPrice,
				scheduleId2: scheduleId2,
				seatGrade2: seatGrade2,
				seatNames2: seatNames2,
				passengerInfos: passengerInfos,
				milesPrice2: milesPrice2
			}
		}
		
		$.ajax({
			type: "POST",
			url: "/payment/miles",
			contentType: "application/json; charset=UTF-8",
			data: JSON.stringify(ticket)
		})
		.done((res) => {
			// 결제 실패
			if (res.code == -1) {
				alert(res.message);
			// 결제 성공
			} else {
				alert(res.message);
				location.href="/ticket/detail/" + res.data;
			}
		})
		.fail((error) => {
			console.log(error);
		});
	});
	
	$("input[name=\"paymentType\"]").on("change", function() {
		if ($(this).is(":checked")) {
			if ($(this).val() == 0) {
				$("#kakaoPayDiv").show();
				$("#milesPayDiv").hide();
				
			} else {
				$("#kakaoPayDiv").hide();
				$("#milesPayDiv").show();
				
			}
		}
	});
});

```
</details>


<details>
<summary> 👉🏻 paymentSuccess.jsp </summary>
  
```java

<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>

<link rel="stylesheet" href="/css/payment.css">

<!-- 결제 완료 페이지 -->

<main class="d-flex flex-column">
	<h2 class="page--title">항공권 예약</h2>
	<hr>
	<br>
	
	<div class="d-flex align-items-center flex-column" style="width: 100%;">
		<h3 class="reserve--complete">예약이 완료되었습니다.</h3>
		<div class="split--div"></div>
		<div class="info--div">
			<div class="d-flex flex-column align-items-center" style="width: 430px">
				<ul class="info--ul">
					<li>예약번호
					<c:choose>
						<%-- 왕복인 경우 --%>
						<c:when test="${ticketList.size() == 2}">
							<li>${ticketList.get(0).id} ㅣ ${ticketList.get(1).id}
						</c:when>
						<%-- 편도인 경우 --%>
						<c:otherwise>
							<li>${ticketList.get(0).id}
						</c:otherwise>
					</c:choose>
				</ul>
				
				<ul class="info--ul">
					<li>예약일자
					<li>${ticketList.get(0).formatReservedDate()}
				</ul>
				
				<ul class="info--ul">
					<li>노선
					<li>
						${ticketList.get(0).departure}&nbsp;
						<c:choose>
							<c:when test="${ticketList.size() == 2}">
								↔
							</c:when>
							<c:otherwise>
								→
							</c:otherwise>
						</c:choose>
						&nbsp;${ticketList.get(0).destination}
					</li>
				</ul>
				
				<ul class="info--ul">
					<li>일정
					<c:choose>
						<%-- 왕복인 경우 --%>
						<c:when test="${ticketList.size() == 2}">
							<li>${ticketList.get(0).formatDepartureDate()} ~ ${ticketList.get(1).formatDepartureDate()}
						</c:when>
						<%-- 편도인 경우 --%>
						<c:otherwise>
							<li>${ticketList.get(0).formatDepartureDate()}
						</c:otherwise>
					</c:choose>
				</ul>
			
				<ul class="info--ul">
					<li>승객
					<li>
						성인${ticketList.get(0).adultCount}
						<c:if test="${ticketList.get(0).childCount != 0}">
							&nbsp;소아${ticketList.get(0).childCount}
						</c:if>					
						<c:if test="${ticketList.get(0).infantCount != 0}">
							&nbsp;유아${ticketList.get(0).infantCount}
						</c:if>
					</li>
				</ul>
				
				<ul class="info--ul">
					<li>결제번호
					<li>${ticketList.get(0).tid}
				</ul>
				
				<ul class="info--ul">
					 <li>결제금액
					 <c:choose>
					 	<c:when test="${ticketList.size() == 2}">
							 <li><fmt:formatNumber value="${ticketList.get(0).amount + ticketList.get(1).amount}" pattern="#,###"/>원
					 	</c:when>
					 	<c:otherwise>
							 <li><fmt:formatNumber value="${ticketList.get(0).amount}" pattern="#,###"/>원
					 	</c:otherwise>
					 </c:choose>
				</ul>
	
			</div>
		</div>
		
		<button class="list--btn" onclick="location.href='/ticket/list/1';">
			<ul class="d-flex justify-content-center" style="margin: 0;">
				<li><span class="material-symbols-outlined" style="font-size: 23px; margin-right: 4px; margin-top: 2px;">inventory</span>
				<li style="font-size: 16px;">예약 내역 조회
			</ul>
		</button>

	</div>

</main>

<script>
	$(document).ready(function() {
		if ($(".destination--departure").width() > $(".info--ul").eq(0).width()) {
			$(".split--div").css("width", $(".destination--departure").width() + 30)
		} else {
			$(".split--div").css("width", $(".info--ul").eq(0).width() + 30)
		}
		
	});
</script>

<input type="hidden" name="menuName" id="menuName" value="항공권 예약">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<br>

### 💬 *coolSMS API, 구매 내역*

<details>
<summary> 👉🏻 Contents  </summary>

<ul>
    <li>항공권 구매 내역 결제 완료, 환불 처리 </li>
    <li>출발 일자가 현재 일자 이후 이면 '환불 신청' 버튼 출력 </li>
</ul>
</details>

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/c07e1aa4-383e-4707-9f96-c3260d0ce69f"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/ffeb6575-0054-48c0-a6a2-c3f7df6df38f"> </img></td>
   </tr>
</table>


<br>

### 💬 *항공권 예약 - 환불*

<details>
<summary> 👉🏻 Contents  </summary>

<ul>
    <li>출발 일자 기준으로 해당 티켓의 일 수와 국제선, 국내선 여부를 확인하고 성인 1인 기준
환불 수수료가 정해짐 </li>
</ul>
</details>

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/754bb0d8-705b-4c3f-8916-c97c8c35d837"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/17945c65-84fa-4da4-856d-14cf994ac92c"> </img></td>
   </tr>
</table>

<details>
<summary> 👉🏻 refundInfo.jsp  </summary>
  
```java
<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>

<!-- 항공권 환불 안내 페이지 -->

<main class="d-flex flex-column">
	<h2 class="page--title">항공권 환불 안내</h2>
	<hr>
	<br>
	
	<div class="d-flex flex-column align-items-center" style="width: 100%;">
		<div style="width: 900px;">
			<h4 class="middle--title">
				<span class="material-symbols-outlined" style="font-size: 32px;">attach_money</span>
				<span>국내선 환불 수수료</span>
			</h4>
			<table border="1" id="feeTable1" class="list--table">
				<thead>
					<tr>
						<th>출발일 기준 환불 신청일</th>
						<th>금액</th>
					</tr>
				</thead>
				<tbody>
					<c:forEach var="refundFee" items="${refundFeeList1}">
						<tr>
							<td>전체</td>
							<td>${refundFee.formatFee()}원</td>
						</tr>
					</c:forEach>
				</tbody>
			</table>
			<p class="age--type--p">
				소아는 성인 수수료의 ${Define.childPriceRate()}% 만큼 책정됩니다.
				<br>
				유아는 수수료를 지불하지 않습니다.
			</p>
			<h5 class="no--fee">면제 대상</h5>
			<ul class="no--fee--ul">
				<li>고객 사정에 의한 환불이 아닌 경우
			</ul>
			<br><br>
			<hr style="width: 1000px; margin-left: -50px;">
			<br><br>
			<h4 class="middle--title">
				<span class="material-symbols-outlined" style="font-size: 32px;">attach_money</span>
				<span>국제선 환불 수수료</span>
			</h4>
			<table border="1" id="feeTable1" class="list--table">
				<thead>
					<tr>
						<th>출발일 기준 환불 신청일</th>
						<th>금액</th>
					</tr>
				</thead>
				<tbody>
					<c:forEach var="refundFee" items="${refundFeeList2}">
						<tr>
							<td>${refundFee.criterion}일 이전</td>
							<td>${refundFee.formatFee()}원</td>
						</tr>
					</c:forEach>
				</tbody>
			</table>
			<p class="age--type--p">
				소아는 성인 수수료의 ${Define.childPriceRate()}% 만큼 책정됩니다.
				<br>
				유아는 수수료를 지불하지 않습니다.
			</p>
			<h5 class="no--fee">면제 대상</h5>
			<ul class="no--fee--ul">
				<li>출발일 기준 90일 이전 환불하는 한국 출발 국제선 항공권인 경우
				<li>고객 사정에 의한 환불이 아닌 경우
			</ul>
		</div>
	</div>

</main>

<input type="hidden" name="menuName" id="menuName" value="항공권 환불 안내">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>


```
</details>

<br>

### 5️⃣ 기내 서비스
💬 *운항 시간 및 노선에 따른 기내 서비스 조회*

<details>
<summary> 👉🏻 Contents  </summary>

<ul>
    <li>모달창으로 출발지 / 도착지 선택 기능(ajax 통신) </li>
    <li>select 박스 클릭시 ajax 통신 </li>
    <li>기내식 선택 후 최대 수량으로 제한 기능 </li>
</ul>
</details>

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/57195af3-da62-4c59-8174-b5b48a1e5efa"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/12ab3500-e734-4160-829f-68bc5d791d63"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/a2367f8c-ee7c-4b68-8b09-26cdd03d7a03"> </img></td>
   </tr>
</table>

<details>
<summary> 👉🏻 inFlightSvSearch.jsp  </summary>
  
```java
<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>

<div>
	<main>
		<div class="inFlightSvSearch--header--wrap">
			<h2 class="page--title">기내 서비스 조회</h2>
			<p class="page--title--description">출/도착지를 입력하여 기내 서비스 상세 정보를 확인해 보세요.</p>
			<hr>
			<br>
		</div>

		<div class="service--head--img">
			<img alt="" src="/images/in_flight/inFlightServiceSearch.png" style="width: 1170px; height: 450px;">
		</div>

		<div class="modal--all--btn--div">
			<button type="button" id="modal--departure--btn--id" class="all--btn--class" data-toggle="modal" data-target="#start">출발지</button>
			<span class="material-symbols-outlined" style="color: #4c4c4c; font-size: 28px; cursor: pointer;" onclick="changeValue()">swap_horiz</span>
			<button type="button" id="modal--destination--btn--id" class="all--btn--class" data-toggle="modal" data-target="#arrival">도착지</button>
			<button type="button" id="modal--select--btn--id" class="search--btn--class">기내 서비스 조회<span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 25px; margin-top: 3px;">search</span></button>
		</div>
		<!-- The Modal -->
		<div class="modal fade" id="start" style="z-index: 1050;" aria-hidden="true">
			<div class="modal-dialog">
				<div class="modal-content">

					<div class="modal-header">
						<h4 class="modal-title">출발지 검색</h4>
						<button type="button" class="close" data-dismiss="modal">×</button>
					</div>

					<div class="modal-body">
						<input type="text" autocomplete="off" id="departure" name="departure" placeholder="도시, 공항 검색">
						<div class="rel--search">
							<ul class="pop--rel--keyword">
							</ul>
						</div>
					</div>

					<!-- Modal footer -->
					<div class="modal-footer">
						<div class="modal--all--region">
							<a data-toggle="modal" href="#all--departure--airport--search" class="departure--button all--airport btn btn--primary" style="width: 150px;">모든 지역 보기</a>
						</div>
						<div class="modal--cancel--btn">
							<button type="button" id="start--modal--btn" class="btn btn--primary" data-dismiss="modal">확인</button>
							<button type="button" class="btn btn--danger" data-dismiss="modal" style="background-color: gray" >닫기</button>
						</div>
					</div>
				</div>
			</div>
		</div>

		<!-- 출발지 전체 공항 조회 모달 -->
		<div class="modal fade header--modal all--departure--airport--modal" id="all--departure--airport--search" style="z-index: 1060;">
			<div class="modal-dialog">
				<div class="modal-content" style="width: 498.4px; height: 640px;">
					<div class="modal--title--div" style="display: flex; justify-content: space-between; padding: 25px; border-bottom: 1px solid #ebebeb">
						<h4 class="modal--title">출발지 선택</h4>
						<button class="close--button close" data-dismiss="modal" aria-hidden="true">
							<span class="material-symbols-outlined">close</span>
						</button>
					</div>
					<div class="modal-body d-flex" style="flex-direction: row;">

						<!-- 지역 목록 -->
						<ul style="min-width: 210px; margin: 0 20px 0 0">
							<c:forEach var="r" items="${regionList}">
								<li class="departure--region--li">${r.region}</li>
							</c:forEach>
						</ul>

						<!-- 지역을 선택하면 취항지 불러오기 -->
						<div style="width: 100%;">
							<h5 style="margin: 0">취항지</h5>
							<hr style="margin: 10px 0 20px;">
							<ul class="departure--airport--ul">
							</ul>
						</div>

					</div>
					<div class="modal-footer">
						<div class="modal--cancel--btn">
							<button type="button" id="start--modal--btn modal--start--btn" class="btn btn--primary" data-dismiss="modal" style="text-align: right;">확인</button>
							<button type="button" class="btn btn--danger" data-dismiss="modal" style="background-color: gray">닫기</button>
						</div>
					</div>
				</div>
			</div>
		</div>

		<div class="modal fade" id="arrival" style="z-index: 1050;" aria-hidden="true">
			<div class="modal-dialog">
				<div class="modal-content">

					<div class="modal-header">
						<h4 class="modal-title">도착지 검색</h4>
						<button type="button" class="close" data-dismiss="modal">×</button>
					</div>

					<div class="modal-body">
						<input type="text" autocomplete="off" name="destination" id="destination" placeholder="도시, 공항 검색">
						<div class="rel--search">
							<ul class="pop--rel--keyword">
							</ul>
						</div>
					</div>

					<div class="modal-footer">
						<div class="modal--all--region">
							<a data-toggle="modal" href="#all--destination--airport--search" class="destination--button all--airport btn btn--primary" style="width: 150px;">모든 지역 보기</a>
						</div>
						<div class="modal--cancel--btn">
							<button type="button" id="arrival--modal--btn" class="btn btn--primary" data-dismiss="modal">확인</button>
							<button type="button" class="btn btn--danger" style="background-color: gray" data-dismiss="modal">닫기</button>
						</div>
					</div>
				</div>
			</div>
		</div>

		<!-- 도착지 전체 공항 조회 모달 -->
		<div class="modal fade header--modal all--destination--airport--modal" id="all--destination--airport--search" style="z-index: 1060;">
			<div class="modal-dialog">
				<div class="modal-content" style="width: 498.4px; height: 640px;">
					<div class="modal--title--div" style="display: flex; justify-content: space-between; padding: 25px; border-bottom: 1px solid #ebebeb">
						<h4 class="modal--title">도착지 선택</h4>
						<button class="close--button close" data-dismiss="modal" aria-hidden="true">
							<span class="material-symbols-outlined">close</span>
						</button>
					</div>
					<div class="modal-body d-flex" style="flex-direction: row;">

						<!-- 지역 목록 -->
						<ul style="min-width: 210px; margin: 0 20px 0 0">
							<c:forEach var="r" items="${regionList}">
								<li class="destination--region--li">${r.region}</li>
							</c:forEach>
						</ul>

						<!-- 지역을 선택하면 취항지 불러오기 -->
						<div style="width: 100%;">
							<h5 style="margin: 0">취항지</h5>
							<hr style="margin: 10px 0 20px;">
							<ul class="destination--airport--ul">
							</ul>
						</div>

					</div>
					<div class="modal-footer">
						<div class="modal--cancel--btn">
							<button type="button" id="arrival--modal--btn" class="btn btn--primary" data-dismiss="modal" style="text-align: right;">확인</button>
							<button type="button" class="btn btn--danger" style="background-color: gray;" data-dismiss="modal">닫기</button>
						</div>
					</div>
				</div>
			</div>
		</div>
		<div id="destination--res--wrap"></div>

		<script src="/js/inFlightSvSearch.js"></script>
	</main>

</div>

<input type="hidden" name="menuName" id="menuName" value="기내 서비스 조회">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>


```
</details>

<details>
<summary> 👉🏻 inFlightServiceSpecial.jsp  </summary>
  
```java


<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>



<div>
	<main>
		<h2 class="page--title">특별 기내식</h2>
		<hr>
		<br>
		<input type="hidden" name="memberId" value="memberId">

		<div class="inFlightMeals--option--wrap">
			<select id="inFlightMeals--option">
				<c:forEach var="flightMeals" items="${flightMeals}" varStatus="status">
					<c:if test="${status.index>0}">
						<option value="${flightMeals.name}">${flightMeals.name}</option>
					</c:if>
				</c:forEach>
			</select>
		</div>

		<div id="inFlightMeals--image">
			<img id="meals--image" style="width: 1100px; height: 700px;" src="/images/in_flight/${inFlightMeals.get(0).image}">
		</div>
		<div id="inFlightMeals--description">
			<div>${inFlightMeals.get(0).ifmName} : ${inFlightMeals.get(0).ifmDescription}</div>
		</div>

		<div id="inFlightMeals--details">
			<c:forEach var="inFlightMeals" items="${inFlightMeals}">
				<div class="detail--wrap">
					<span class="inFlightMeals--ifmdName--content">${inFlightMeals.ifmdName}</span>
					<p class="inFlightMeals--imfdDescription--content">${inFlightMeals.ifmdDescription}</p>
				</div>
			</c:forEach>

		</div>


	</main>

	<script src="/js/inFlightServiceSpecial.js">
		
	</script>

</div>
<input type="hidden" name="menuName" id="menuName" value="특별 기내식">
<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<details>
<summary> 👉🏻 inFlightSvSpecialRequest.jsp  </summary>
  
```java


<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>



<main>

	<div>
		<h2 class="page--title">특별 기내식 신청</h2>
		<p class="page--title--description">특별 기내식을 신청하지 않으시면 기본 기내식이 제공됩니다.</p>
		<hr>
		<br>

		<div id="inFlight--arrival">
			<div>
				<h3 style="margin-bottom: 10px;">출발 일정</h3>
			</div>
			<div class="inFlightSv--selectBox--wrap">
				<!-- db 안에 들어있는 departureDate는 format 전의 값이니까 2023/05/18 -> 2023년05월18일 -->
				<select name="modal--name--arrivaldate" id="modal--id--arrivaldate">
					<c:forEach var="inFlightServiceResponseDtos" items="${inFlightServiceResponseDtos}">
						<option value="${inFlightServiceResponseDtos.ticketId}_${inFlightServiceResponseDtos.seatCount}" id="arrival--option">${inFlightServiceResponseDtos.ticketId} ㅣ ${inFlightServiceResponseDtos.departure}→${inFlightServiceResponseDtos.destination}
							${inFlightServiceResponseDtos.departureDateFormat()}</option>
					</c:forEach>
				</select> <br>
			</div>
		</div>

		<form action="#">
			<table border="1">
				<tr>
					<th>특별 기내식 종류</th>
					<th>특별 기내식 상세</th>
					<th>수량</th>
				</tr>

				<tr>
					<td style="text-align: center;">유아식 및 아동식</td>
					<td><c:forEach var="babyMeal" items="${babyMeal}" varStatus="status">
							<input type="radio" class="radio--ifmd" name="babyMeal" id="babyMeal--label${status.index}" value="${babyMeal.id}">
							<label for="babyMeal--label${status.index}">${babyMeal.name}</label>
							<br>
						</c:forEach></td>
					<td>
						<div id="amount--count">
							<div class="inflightSv--amount--wrap">
								<span class="material-symbols-outlined symbol" onclick="seatCountMinus(1)">remove</span>
							</div>
							<input type="text" class="seat--count--input" id="seat--count--input1" name="amount1" value="0" readonly="readonly" style="width: 50px;">
							<div class="inflightSv--amount--wrap">
								<span class="material-symbols-outlined symbol" onclick="seatCountPlus(1)">add</span>
							</div>
						</div>
					</td>
				</tr>
				<tr>
					<td style="text-align: center;">야채식</td>
					<td><c:forEach var="veganMeal" items="${veganMeal}" varStatus="status">
							<input type="radio" class="radio--ifmd" name="veganMeal" id="veganMeal--label${status.index}" value="${veganMeal.id}">
							<label for="veganMeal--label${status.index}">${veganMeal.name}</label>
							<br>
						</c:forEach></td>
					<td>
						<div id="amount--count">
							<div class="inflightSv--amount--wrap">
								<span class="material-symbols-outlined symbol" onclick="seatCountMinus(2)">remove</span>
							</div>
							<input type="text" class="seat--count--input" id="seat--count--input2" name="amount2" value="0" readonly="readonly" style="width: 50px;">
							<div class="inflightSv--amount--wrap">
								<span class="material-symbols-outlined symbol" onclick="seatCountPlus(2)">add</span>
							</div>
						</div>
					</td>
				</tr>
				<tr>
					<td style="text-align: center;">식사 조절식</td>
					<td><c:forEach var="lowfatMeal" items="${lowfatMeal}" varStatus="status">
							<input type="radio" class="radio--ifmd" name="lowfatMeal" id="lowfatMeal--label${status.index}" value="${lowfatMeal.id}">
							<label for="lowfatMeal--label${status.index}">${lowfatMeal.name}</label>
							<br>
						</c:forEach></td>
					<td>
						<div id="amount--count">
							<div class="inflightSv--amount--wrap">
								<span class="material-symbols-outlined symbol" onclick="seatCountMinus(3)">remove</span>
							</div>
							<input type="text" class="seat--count--input" id="seat--count--input3" name="amount3" value="0" readonly="readonly" style="width: 50px;">
							<div class="inflightSv--amount--wrap">
								<span class="material-symbols-outlined symbol" onclick="seatCountPlus(3)">add</span>
							</div>
						</div>
					</td>
				</tr>
				<tr>
					<td style="text-align: center;">종교식</td>
					<td><c:forEach var="religionMeal" items="${religionMeal}" varStatus="status">
							<input type="radio" class="radio--ifmd" name="religionMeal" id="religionMeal--label${status.index}" value="${religionMeal.id}">
							<label for="religionMeal--label${status.index}">${religionMeal.name}</label>
							<br>
						</c:forEach></td>
					<td>
						<div id="amount--count">
							<div class="inflightSv--amount--wrap">
								<span class="material-symbols-outlined symbol" onclick="seatCountMinus(4)">remove</span>
							</div>
							<input type="text" class="seat--count--input" id="seat--count--input4" name="amount4" value="0" readonly="readonly" style="width: 50px;">
							<div class="inflightSv--amount--wrap">
								<span class="material-symbols-outlined symbol" onclick="seatCountPlus(4)">add</span>
							</div>
						</div>
					</td>
				</tr>
				<tr>
					<td style="text-align: center;">기타 특별식</td>
					<td><c:forEach var="etcMeal" items="${etcMeal}" varStatus="status">
							<input type="radio" class="radio--ifmd" name="etcMeal" id="etcMeal--label${status.index}" value="${etcMeal.id}">
							<label for="etcMeal--label${status.index}">${etcMeal.name}</label>
							<br>
						</c:forEach></td>
					<td>
						<div id="amount--count">
							<div class="inflightSv--amount--wrap">
								<span class="material-symbols-outlined symbol" onclick="seatCountMinus(5)">remove</span>
							</div>
							<input type="text" class="seat--count--input" id="seat--count--input5" name="amount5" value="0" readonly="readonly" style="width: 50px;">
							<div class="inflightSv--amount--wrap">
								<span class="material-symbols-outlined symbol" onclick="seatCountPlus(5)">add</span>
							</div>
						</div>
					</td>
				</tr>
			</table>
			
			<div>
				<button type="button" id="inflightmeal--request" class="btn--primary">신청 완료</button>
				<button type="button" onclick="location.href='/inFlightService/inFlightServiceSpecial'" class="page--move">특별 기내식 페이지</button>
			</div>
		</form>
	</div>
</main>

<script src="/js/inFlightServiceSpecial.js">
	
</script>

<input type="hidden" name="menuName" id="menuName" value="특별 기내식 신청">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<details>
<summary> 👉🏻 myServiceReq.jsp  </summary>
  
```java


<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>


<main>
	<div>
		<h2 class="page--title">특별 기내식 신청 내역</h2>
		<hr>
		<br>

		<div>
			<table>

				<tr>
					<th>티켓 번호</th>
					<th>출발지 → 도착지</th>
					<th>출발 날짜</th>
					<th>신청 특별 기내식 종류</th>
					<th>수량</th>
				</tr>

				<c:choose>
					<c:when test="${specialMealResponseDtos.size() != 0}">
						<c:forEach var="specialMealResponseDtos" items="${specialMealResponseDtos}">
							<form action="/inFlightService/myReqServiceDelete?id=${specialMealResponseDtos.rmId}" method="post">
								<input type="hidden" name="id" value="${specialMealResponseDtos.rmId}">
								<tr>
									<td>${specialMealResponseDtos.ticketId}</td>
									<td>${specialMealResponseDtos.departure}->${specialMealResponseDtos.destination}</td>
									<td>${specialMealResponseDtos.departureDateFormat()}</td>
									<td>${specialMealResponseDtos.name}</td>
									<td>${specialMealResponseDtos.rmAmount}개</td>
									<td><button type="submit" class="btn btn--danger" onclick="confirm('정말 취소하시겠습니까?')">신청 취소</button></td>
								</tr>
							</form>
						</c:forEach>
					</c:when>

					<c:otherwise>
						<tr>
							<td><p>신청한 내역이 없습니다.</p></td>
						</tr>
					</c:otherwise>
				</c:choose>
			</table>


			<div class="myServiceReq--btn--wrap">
				<a class="btn btn--primary" href="/inFlightService/inFlightSpecialReq">특별 기내식 신청 페이지로 이동</a>
			</div>

		</div>
	</div>
	<input type="hidden" name="menuName" id="menuName" value="특별 기내식 신청 내역">
</main>

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<details>
<summary> 👉🏻 inFlightSvSearch.js  </summary>
  
```java


$("#start").on("click", function() {
	$("#departure")
		.on(
			"keyup focus change",
			function() {
				let searchName = $("#departure").val().replaceAll(" ", "");
				$("#departure").val(searchName);

				if (searchName == "") {
					$(".pop--rel--keyword").empty();
					return;
				} else if (searchName.indexOf("\\") != -1) {
					$(".pop--rel--keyword").empty();
					let el = $("<li>검색 결과가 존재하지 않습니다.</li>");

					$(".pop--rel--keyword").append(el);
					return;
				}

				$.ajax({
					type: "GET",
					url: `/search?name=${searchName}`,
					contentType: 'application/json; charset=utf-8'
				}).done(function(res) {
					$(".pop--rel--keyword").empty();

					if (res.length == 0) {
						let el = $("<li class='search--airport--li'>검색 결과가 존재하지 않습니다.</li>");
						$(".pop--rel--keyword").append(el);
					} else {
						for (let i = 0; i < res.length; i++) {
							let el = $("<li onclick=\"insertAutoComplete(" + i + ", 'departure');\">");
							el.addClass("departure--airport--li");
							el.append(res[i].name);
							$(".pop--rel--keyword").append(el);
						}
					}
				}).fail(function(error) {
					console.log(error);
				});
			});

});



$("#destination").on("click", function() {
	$("#destination")
		.on(
			"keyup focus change",
			function() {
				let searchName = $("#destination").val().replaceAll(" ", "");
				$("#destination").val(searchName);

				if (searchName == "") {
					$(".pop--rel--keyword").empty();
					return;
				} else if (searchName.indexOf("\\") != -1) {
					$(".pop--rel--keyword").empty();
					let el = $("<li>검색 결과가 존재하지 않습니다.</li>");
					$(".pop--rel--keyword").append(el);
					return;
				}

				$.ajax({
					type: "GET",
					url: `/search?name=${searchName}`,
					contentType: 'application/json; charset=utf-8'
				}).done(function(res) {
					$(".pop--rel--keyword").empty();

					if (res.length == 0) {
						let el = $("<li>검색 결과가 존재하지 않습니다.</li>");
						$(".pop--rel--keyword").append(el);
					} else {
						for (let i = 0; i < res.length; i++) {
							let el = $("<li onclick=\"insertAutoComplete(" + i + ", 'destination');\">");
							el.addClass("destination--airport--li");
							el.append(res[i].name);
							$(".pop--rel--keyword").append(el);
						}
					}
				}).fail(function(error) {
					console.log(error);
				});
			});

});


function insertAutoComplete(i, target) {
	let liValue = $(`.${target}--airport--li`).eq(i).text();
	$(`#${target}`).val(liValue);
	$(`.${target}--airport--li`).hide();
}

$("#start--modal--btn").on("click", function() {
	let departureVal = $("#departure").val();
	$("#modal--departure--btn--id").text(departureVal);
});


$("#arrival--modal--btn").on("click", function() {
	let destinationVal = $("#destination").val();
	$("#modal--destination--btn--id").text(destinationVal);
});

/* 기내 서비스 조회 버튼 클릭 시 ajax */
/* 노선 정보를 갖고 와서 해야 함. */
$("#modal--select--btn--id").on("click", function() {
	let destination = $("input[name=destination]").val();
	let departure = $("input[name=departure]").val();
	$("#destination--res--id").empty();

	$.ajax({
		type: "GET",
		url: `/searchRoute?destination=${destination}&departure=${departure}`,
		contentType: 'application/json; charset=utf-8'
	}).done(function(data) {
		// json 형식 받고 --> js object 
		console.log(data);

		if (data.statusCode == 400) {
			alert("노선 정보가 없습니다.");
			window.location.reload();
		} else {
			/*let destinationTitle = $("#destination--res--title");
			let destinationImg = $("#destination--res--img");
			let destinationContent = $("#destination--res--content");*/
			let destinationWrap = $("#destination--res--wrap");
			for (let i = 0; i < data.length; i++) {
				let destinationDivTag = $("<div>");
				destinationDivTag.attr("class", "destination--div--wrap")
				let destinationImg = $("<div>");
				let destinationContent = $("<div>");
				let titleDataTag = $("<div>");
				titleDataTag.attr("class", "title--data--tag");
				
				let titleImageTag = $("<img>");
				titleImageTag.attr("src", "/images/in_flight/"+data[i].iconImage);
				titleImageTag.attr("style", "width: 30px; height: 30px;");
				/*titleImageTag.attr("class", "titleImageTag--class");*/
				titleDataTag.append(titleImageTag);
				
				let contnetDataTag = $("<div>");
				contnetDataTag.attr("class", "content--data--tag");
				
				
				destinationImg.attr("class", "destination--res--img");
				destinationContent.attr("class", "destination--res--content");

				let imgNode = $("<img>");
				imgNode.attr("src", "/images/in_flight/" + data[i].detailImage);
				imgNode.attr("style", "width: 500px; height: 300px;");

				destinationImg.append(imgNode);
				titleDataTag.append(data[i].name);
				contnetDataTag.append(data[i].description);
				destinationContent.append(titleDataTag);
				destinationContent.append(contnetDataTag);
				
				destinationDivTag.append(destinationImg);
				destinationDivTag.append(destinationContent);
				destinationWrap.append(destinationDivTag);
			}
		}

	}).fail(function(error) {
		console.log(error);
	});
})

// 전체 공항 조회 버튼
$(".all--departure--airport--modal").on("click", function() {
	$(".all--departure--airport--modal").addClass("depa");
});

$(".all--destination--airport--modal").on("click", function() {
	$(".all--destination--airport--modal").addClass("dest");
});



// 지역 선택하면 해당하는 취항지 출력
$(".departure--region--li").on("click", function() {
	$(this).addClass("region--li--selected");
	$(this).siblings().removeClass("region--li--selected");

	let region = $(this).text();
	$.ajax({
		type: "GET",
		url: `/airport/list?region=${region}`,
		contentType: "application/json; charset=UTF-8"

	}).done((res) => {
		$(".departure--airport--ul").empty();

		if ($(".all--departure--airport--modal").is(".depa")) {
			for (let i = 0; i < res.length; i++) {
				let el = $("<li onclick=\"insertDepartureAirportClass(" + i + ");\">");
				el.addClass("departure--airport--li--class");
				el.append(res[i].name);
				$(".departure--airport--ul").append(el);
				console.log(res[i].name);
			}
		}
	}).fail((error) => {
		console.log(error);
	});

});


$(".destination--region--li").on("click", function() {
	$(this).addClass("region--li--selected");
	$(this).siblings().removeClass("region--li--selected");

	let region = $(this).text();
	$.ajax({
		type: "GET",
		url: `/airport/list?region=${region}`,
		contentType: "application/json; charset=UTF-8"

	}).done((res) => {
		$(".destination--airport--ul").empty();

		if ($(".all--destination--airport--modal").is(".dest")) {
			for (let i = 0; i < res.length; i++) {
				let el = $("<li onclick=\"insertDestinationAirportClass(" + i + ");\">");
				el.addClass("destination--airport--li--class");
				el.append(res[i].name);
				$(".destination--airport--ul").append(el);
			}
		}

	}).fail((error) => {
		console.log(error);
	});

});


function insertDepartureAirportClass(i) {
	let liValue = $(`.departure--airport--li--class`).eq(i).text();
	$(`.departure--airport--li--class`).eq(i).addClass("departure--region--li--selected");
	$(`.departure--airport--li--class`).eq(i).siblings().removeClass("departure--region--li--selected");
	$(`#departure`).val(liValue);
}

function insertDepartureAirport(i) {
	let liValue = $(`.departure--airport--li`).eq(i).text();
	$(`.departure--airport--li`).eq(i).addClass("departure--region--li--selected");
	$(`.departure--airport--li`).eq(i).siblings().removeClass("departure--region--li--selected");
	$(`#departure`).val(liValue);
}

function insertDestinationAirport(i) {
	let liValue = $(`.destination--airport--li`).eq(i).text();
	$(`.destination--airport--li`).eq(i).addClass("destination--region--li--selected");
	$(`.destination--airport--li`).eq(i).siblings().removeClass("destination--region--li--selected");
	$(`#destination`).val(liValue);
}
function insertDestinationAirportClass(i) {
	let liValue = $(`.destination--airport--li--class`).eq(i).text();
	$(`.destination--airport--li--class`).eq(i).addClass("destination--region--li--selected");
	$(`.destination--airport--li--class`).eq(i).siblings().removeClass("destination--region--li--selected");
	$(`#destination`).val(liValue);
}

function changeValue() {
	let departure = $("#modal--departure--btn--id");
	let destination = $("#modal--destination--btn--id");
	let departureValue = $("#modal--departure--btn--id").text();
	let destinationValue = $("#modal--destination--btn--id").text();
	let destinationInputTag = $("#destination");
	let departureInputTag = $("#departure");
	let tempValue;
	tempValue = departureValue;
	departureInputTag.val(destinationValue);
	destinationInputTag.val(tempValue);
	departure.text(destinationValue);
	destination.text(tempValue);
};

```
</details>

<details>
<summary> 👉🏻 inFlightServiceSpecial.js  </summary>
  
```java


$("#start").on("click", function() {
	$("#departure")
		.on(
			"keyup focus change",
			function() {
				let searchName = $("#departure").val().replaceAll(" ", "");
				$("#departure").val(searchName);

				if (searchName == "") {
					$(".pop--rel--keyword").empty();
					return;
				} else if (searchName.indexOf("\\") != -1) {
					$(".pop--rel--keyword").empty();
					let el = $("<li>검색 결과가 존재하지 않습니다.</li>");

					$(".pop--rel--keyword").append(el);
					return;
				}

				$.ajax({
					type: "GET",
					url: `/search?name=${searchName}`,
					contentType: 'application/json; charset=utf-8'
				}).done(function(res) {
					$(".pop--rel--keyword").empty();

					if (res.length == 0) {
						let el = $("<li class='search--airport--li'>검색 결과가 존재하지 않습니다.</li>");
						$(".pop--rel--keyword").append(el);
					} else {
						for (let i = 0; i < res.length; i++) {
							let el = $("<li onclick=\"insertAutoComplete(" + i + ", 'departure');\">");
							el.addClass("departure--airport--li");
							el.append(res[i].name);
							$(".pop--rel--keyword").append(el);
						}
					}
				}).fail(function(error) {
					console.log(error);
				});
			});

});



$("#destination").on("click", function() {
	$("#destination")
		.on(
			"keyup focus change",
			function() {
				let searchName = $("#destination").val().replaceAll(" ", "");
				$("#destination").val(searchName);

				if (searchName == "") {
					$(".pop--rel--keyword").empty();
					return;
				} else if (searchName.indexOf("\\") != -1) {
					$(".pop--rel--keyword").empty();
					let el = $("<li>검색 결과가 존재하지 않습니다.</li>");
					$(".pop--rel--keyword").append(el);
					return;
				}

				$.ajax({
					type: "GET",
					url: `/search?name=${searchName}`,
					contentType: 'application/json; charset=utf-8'
				}).done(function(res) {
					$(".pop--rel--keyword").empty();

					if (res.length == 0) {
						let el = $("<li>검색 결과가 존재하지 않습니다.</li>");
						$(".pop--rel--keyword").append(el);
					} else {
						for (let i = 0; i < res.length; i++) {
							let el = $("<li onclick=\"insertAutoComplete(" + i + ", 'destination');\">");
							el.addClass("destination--airport--li");
							el.append(res[i].name);
							$(".pop--rel--keyword").append(el);
						}
					}
				}).fail(function(error) {
					console.log(error);
				});
			});

});


function insertAutoComplete(i, target) {
	let liValue = $(`.${target}--airport--li`).eq(i).text();
	$(`#${target}`).val(liValue);
	$(`.${target}--airport--li`).hide();
}

$("#start--modal--btn").on("click", function() {
	let departureVal = $("#departure").val();
	$("#modal--departure--btn--id").text(departureVal);
});


$("#arrival--modal--btn").on("click", function() {
	let destinationVal = $("#destination").val();
	$("#modal--destination--btn--id").text(destinationVal);
});

/* 기내 서비스 조회 버튼 클릭 시 ajax */
/* 노선 정보를 갖고 와서 해야 함. */
$("#modal--select--btn--id").on("click", function() {
	let destination = $("input[name=destination]").val();
	let departure = $("input[name=departure]").val();
	$("#destination--res--id").empty();

	$.ajax({
		type: "GET",
		url: `/searchRoute?destination=${destination}&departure=${departure}`,
		contentType: 'application/json; charset=utf-8'
	}).done(function(data) {
		// json 형식 받고 --> js object 
		console.log(data);

		if (data.statusCode == 400) {
			alert("노선 정보가 없습니다.");
			window.location.reload();
		} else {
			/*let destinationTitle = $("#destination--res--title");
			let destinationImg = $("#destination--res--img");
			let destinationContent = $("#destination--res--content");*/
			let destinationWrap = $("#destination--res--wrap");
			for (let i = 0; i < data.length; i++) {
				let destinationDivTag = $("<div>");
				destinationDivTag.attr("class", "destination--div--wrap")
				let destinationImg = $("<div>");
				let destinationContent = $("<div>");
				let titleDataTag = $("<div>");
				titleDataTag.attr("class", "title--data--tag");
				
				let titleImageTag = $("<img>");
				titleImageTag.attr("src", "/images/in_flight/"+data[i].iconImage);
				titleImageTag.attr("style", "width: 30px; height: 30px;");
				/*titleImageTag.attr("class", "titleImageTag--class");*/
				titleDataTag.append(titleImageTag);
				
				let contnetDataTag = $("<div>");
				contnetDataTag.attr("class", "content--data--tag");
				
				
				destinationImg.attr("class", "destination--res--img");
				destinationContent.attr("class", "destination--res--content");

				let imgNode = $("<img>");
				imgNode.attr("src", "/images/in_flight/" + data[i].detailImage);
				imgNode.attr("style", "width: 500px; height: 300px;");

				destinationImg.append(imgNode);
				titleDataTag.append(data[i].name);
				contnetDataTag.append(data[i].description);
				destinationContent.append(titleDataTag);
				destinationContent.append(contnetDataTag);
				
				destinationDivTag.append(destinationImg);
				destinationDivTag.append(destinationContent);
				destinationWrap.append(destinationDivTag);
			}
		}

	}).fail(function(error) {
		console.log(error);
	});
})

// 전체 공항 조회 버튼
$(".all--departure--airport--modal").on("click", function() {
	$(".all--departure--airport--modal").addClass("depa");
});

$(".all--destination--airport--modal").on("click", function() {
	$(".all--destination--airport--modal").addClass("dest");
});



// 지역 선택하면 해당하는 취항지 출력
$(".departure--region--li").on("click", function() {
	$(this).addClass("region--li--selected");
	$(this).siblings().removeClass("region--li--selected");

	let region = $(this).text();
	$.ajax({
		type: "GET",
		url: `/airport/list?region=${region}`,
		contentType: "application/json; charset=UTF-8"

	}).done((res) => {
		$(".departure--airport--ul").empty();

		if ($(".all--departure--airport--modal").is(".depa")) {
			for (let i = 0; i < res.length; i++) {
				let el = $("<li onclick=\"insertDepartureAirportClass(" + i + ");\">");
				el.addClass("departure--airport--li--class");
				el.append(res[i].name);
				$(".departure--airport--ul").append(el);
				console.log(res[i].name);
			}
		}
	}).fail((error) => {
		console.log(error);
	});

});


$(".destination--region--li").on("click", function() {
	$(this).addClass("region--li--selected");
	$(this).siblings().removeClass("region--li--selected");

	let region = $(this).text();
	$.ajax({
		type: "GET",
		url: `/airport/list?region=${region}`,
		contentType: "application/json; charset=UTF-8"

	}).done((res) => {
		$(".destination--airport--ul").empty();

		if ($(".all--destination--airport--modal").is(".dest")) {
			for (let i = 0; i < res.length; i++) {
				let el = $("<li onclick=\"insertDestinationAirportClass(" + i + ");\">");
				el.addClass("destination--airport--li--class");
				el.append(res[i].name);
				$(".destination--airport--ul").append(el);
			}
		}

	}).fail((error) => {
		console.log(error);
	});

});


function insertDepartureAirportClass(i) {
	let liValue = $(`.departure--airport--li--class`).eq(i).text();
	$(`.departure--airport--li--class`).eq(i).addClass("departure--region--li--selected");
	$(`.departure--airport--li--class`).eq(i).siblings().removeClass("departure--region--li--selected");
	$(`#departure`).val(liValue);
}

function insertDepartureAirport(i) {
	let liValue = $(`.departure--airport--li`).eq(i).text();
	$(`.departure--airport--li`).eq(i).addClass("departure--region--li--selected");
	$(`.departure--airport--li`).eq(i).siblings().removeClass("departure--region--li--selected");
	$(`#departure`).val(liValue);
}

function insertDestinationAirport(i) {
	let liValue = $(`.destination--airport--li`).eq(i).text();
	$(`.destination--airport--li`).eq(i).addClass("destination--region--li--selected");
	$(`.destination--airport--li`).eq(i).siblings().removeClass("destination--region--li--selected");
	$(`#destination`).val(liValue);
}
function insertDestinationAirportClass(i) {
	let liValue = $(`.destination--airport--li--class`).eq(i).text();
	$(`.destination--airport--li--class`).eq(i).addClass("destination--region--li--selected");
	$(`.destination--airport--li--class`).eq(i).siblings().removeClass("destination--region--li--selected");
	$(`#destination`).val(liValue);
}

function changeValue() {
	let departure = $("#modal--departure--btn--id");
	let destination = $("#modal--destination--btn--id");
	let departureValue = $("#modal--departure--btn--id").text();
	let destinationValue = $("#modal--destination--btn--id").text();
	let destinationInputTag = $("#destination");
	let departureInputTag = $("#departure");
	let tempValue;
	tempValue = departureValue;
	departureInputTag.val(destinationValue);
	destinationInputTag.val(tempValue);
	departure.text(destinationValue);
	destination.text(tempValue);
};

```
</details>


<br>

### 6️⃣ 여행일지
💬 *인기 게시글 상단 4개 표시(조회수, 좋아요 순 알고리즘)*

<details>
<summary> 👉🏻 Contents  </summary>

<ul>
    <li>페이징 처리 </li>
    <li>모달창을 이용한 게시물 상세보기 </li>
    <li>구글 맵 API 기능 </li>
    <li>조회수 중복 방지, 로그인 시에만 좋아요 기능 </li>
    <li>글을 작성한 유저만 수정, 삭제 가능 </li>
</ul>
</details>

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/16f424b7-319b-4429-8a7c-64d1fac5c370"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/ba3393e3-00df-4e70-b1ff-eea25ee42b41"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/74355ace-eed8-4d9e-806a-335ef8279c6d"> </img></td>
   </tr>
</table>

<details>
<summary> 👉🏻 recommendBoard.jsp  </summary>
  
```java
<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>

<link rel="stylesheet" href="/css/recommendBoard.css">

<main>
	<h2 class="page--title">여행일지</h2>
	<hr>
	<br>

	<div class="container">
		<div class="popular--board">
			<h4 class="h4--title middle--title">인기 게시물</h4>
			<div class="board--table d-flex">
				<c:forEach var="board" items="${popularBoard}">
					<div class="popular--board--content">
						<div class="tr--boardList" data-toggle="modal" data-target="#modalDetail" id="boardDetail${board.id}" style="cursor: pointer;">
							<div class="td--img">
								<img src="<c:url value="${board.thumbnailImage()}"/>" alt="" class="popular--img">
							</div>
							<div class="td--board">
								<div class="popular--board--title">${board.title}</div>
								<div>
									<img src="/images/like/eye.png" style="margin-bottom: 2px;">&nbsp;${board.numberFormat()}
								</div>
							</div>
						</div>
					</div>
				</c:forEach>
			</div>
			<div style="width: 100%; height: 2px; background-color: #eee; margin: 20px 0"></div>

		</div>
		<div class="basic--board">
			<h4 class="h4--title middle--title" style="margin-top: 50px;">여행일지</h4>
			<c:choose>
				<c:when test="${boardList != null && not empty boardList}">
					<div class="board--table d-flex">
						<c:forEach var="board" items="${boardList}">
							<div class="tr--boardList" data-toggle="modal" data-target="#modalDetail" id="boardDetail${board.id}" style="cursor: pointer;">
								<div class="td--img">
									<img src="<c:url value="${board.thumbnailImage()}"/>" alt="" class="img">
								</div>
								<div class="td--board">
									<div class="board--title">${board.title}</div>
									<div class="d-flex align-items-center">
										<img src="/images/like/eye.png" style="margin-top: 2px;">&nbsp;${board.numberFormat()}
									</div>
								</div>
							</div>
						</c:forEach>
					</div>
				</c:when>
				<c:otherwise>
					<p>게시물이 없습니다.</p>
				</c:otherwise>
			</c:choose>
		</div>
		<c:choose>
			<c:when test="${principal != null and !\"관리자\".equals(principal.userRole)}">
				<div class="d-flex justify-content-end">
					<button type="button" class="blue--btn--small" onclick="location.href='/board/insert'" style="margin: 10px 13px 0;">
						<ul class="d-flex justify-content-center" style="margin: 0;">
							<li style="margin-right: 4px;">게시글 작성
							<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px;">edit</span>
						</ul>
					</button>
				</div>
			</c:when>
			<c:otherwise>
			</c:otherwise>
		</c:choose>
	</div>

	<div style="display: block; text-align: center;">

		<c:if test="${pageCount != null}">
			<ul class="page--list">
				<c:forEach var="i" begin="1" end="${pageCount}" step="1">
					<c:choose>
						<c:when test="${i == page}">
							<li><a href="/board/list/${i}" style="font-weight: 700; color: #007bff">${i}</a>
						</c:when>
						<c:otherwise>
							<li><a href="/board/list/${i}">${i}</a>
						</c:otherwise>
					</c:choose>
				</c:forEach>
			</ul>
		</c:if>
	</div>

</main>
<%-- Modal --%>
<div class="modal fade" id="modalDetail" data-backdrop="static" data-keyboard="false" tabindex="-1" aria-labelledby="myFullsizeModalLabel" aria-hidden="true">
	<div class="modal-dialog modal-dialog-centered modal-dialog-scrollable modal-xl">
		<div class="modal-content">
			<div class="modal-header">
				<h2 class="modal-title">그린에어 여행일지</h2>
				<button type="button" class="close" aria-label="Close" data-dismiss="modal">
					<span aria-hidden="true">&times;</span>
				</button>
			</div>

			<div class="modal-body">
				<%-- 모달 내용 입력 --%>
				<input type="hidden" name="boardId">
				<div class="board--user--date">

					<p style="color: #808080;">작성자&ensp;</p>
					<div class="board--userId" style="justify-content: right; color: #808080;"></div>
					<span style="color: #808080; margin: 0 10px;">ㅣ</span>
					<p style="color: #808080;">작성일자&ensp;</p>
					<div class="board--date" style="justify-content: right; color: #808080;"></div>
				</div>
				<div class="board--heart-eye d-flex align-items-center justify-content-between">

					<h2 class="board--title--modal p-2"></h2>
					<div class="d-flex align-items-center" style="width: 105px">
						<div>
							<img src="/images/like/eye.png">
						</div>
						<div class="board--viewCount p-2"></div>
	
						<img src="/images/like/like.png" class="board--heartCount d-flex jflex-row-reverse" style="cursor: pointer; width: 20px; height: 18px; margin-top: 1px">
						<div class="board--heartCount p-2"></div>
					</div>
				</div>

				<div class="board--content" style="text-align: center;"></div>


				<%-- 비동기통신으로 값 넘겨주기 --%>
				<input type="hidden" id="userRole" value="${principal.userRole}"> <input type="hidden" id="managerRole" value="관리자"> <input type="hidden" id="loginUserId" value="${principal.id}">
				<br> <br> <br> <br> <br> <br>
				<div class="modal--upDelete">
					<button type="button" id="updateButton" class="blue--btn--small" style="display: none; margin: 0 10px" onclick="location.href='/voc/update/${id}'">
						<ul class="d-flex justify-content-center" style="margin: 0;">
							<li style="margin-right: 4px;">수정
							<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px;">edit</span>
						</ul>
					</button>
					<button type="button" id="deleteButton" class="blue--btn--small" id="vocDeleteBtn" style="margin: 0 10px; display: none; background-color: gray">
						<ul class="d-flex justify-content-center" style="margin: 0;">
							<li style="margin-right: 4px;">삭제
							<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px;">delete_forever</span>
						</ul>
					</button>
				</div>
			</div>
		</div>
	</div>
</div>

<script src="/js/board.js"></script>

<input type="hidden" name="menuName" id="menuName" value="여행일지">
<%-- 회원만 찜 누를 수 있음 --%>
<c:if test="${principal == null}">
	<script>
		$(".board--heartCount").on("click", function() {
			let loginConfirm = confirm('로그인이 필요한 서비스입니다.\n로그인 하시겠습니까?');

			if (loginConfirm) {
				location.href = '/login';
			} else {
				return false;
			}
		});
	</script>
</c:if>

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>


```
</details>

<details>
<summary> 👉🏻 boardWrite.jsp  </summary>
  
```java
<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>

<main>
	<h2 class="page--title">여행일지</h2>
	<hr>
	<br>
	<div class="board--write">
		<form action="/board/insert" method="post" enctype="multipart/form-data">

			<table class="table">
				<tr>
					<td><input class="form-control" id="title" type="text" name="title" placeholder="제목"></td>
				</tr>
			</table>
			<div class="container">
				<textarea class="summernote" id="content" rows="10" name="content"></textarea>
			</div>
			<div class="custom-file">
				<input type="file" class="custom-file-input" id="customFile" accept=".jpg, .jpeg, .png" name="file"> 
				<label class="custom-file-label" for="customFile">썸네일용 이미지</label>
			</div>
			<div style="margin-top: 40px;" class="d-flex justify-content-center">
				<button type="button" id="backPage" class="blue--btn--small" style="margin-right: 60px; padding-left: 9px; background-color: gray" onclick="location.href='/board/list/1'">
					<ul class="d-flex justify-content-center" style="margin: 0;">
						<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px; margin-right: 5px;">keyboard_backspace</span>
						<li>취소
					</ul>
				</button>
				<button type="submit" class="blue--btn--small" id="writeBtn">
					<ul class="d-flex justify-content-center" style="margin: 0;">
						<li style="margin-right: 4px;">입력 완료
						<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px;">done</span>
					</ul>
				</button>
			</div>
		</form>
	</div>
</main>
<script>
	$(document).ready(function() {
		$('.summernote').summernote({
			placeholder : "내용을 입력 해주세요",
			height : 500,
			tabsize : 2,
			minHeight : null,
			maxHeight : null,
			// 에디터 로딩후 포커스를 맞출지 여부
			focus : true,
			lang : 'ko-KR',
			callbacks : {
				onInit : function(c) {
					c.editable.html('');
				}
			}
		});
	});

	function sendImg(file, context) {
		// 폼 데이터 형태로 바꾸기
		var data = new FormData();
		data.append('file', file);

		$.ajax({
			data : data,
			type : "POST",
			url : "/uploadFileName",
			cache : false,
			contentType : false,
			processData : false,
			success : function(imgUrl) {
				$(context).summernote('editor.insertImage', imgUrl);
			}
		});
	}

	$(".custom-file-input").on(
			"change",
			function() {
				var fileName = $(this).val().split("\\").pop();
				$(this).siblings(".custom-file-label").addClass("selected")
						.html(fileName);
			});

	// 뒤로가기 버튼
	$(document).ready(function() {
		$("#backPage").on("click", function() {
			// form 제출 동작 중지
			event.preventDefault();

			var boardId = $("input[name='boardId']").val();
			var backConfirm = confirm("작성중인 게시글이 저장되지 않습니다.\n정말 나가시겠습니까?");
			if (backConfirm) {
				window.history.back();
			} else {
				return false;
			}
		});
	});
</script>

<input type="hidden" name="menuName" id="menuName" value="여행일지">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>


```
</details>


<details>
<summary> 👉🏻 updateBoard.jsp  </summary>
  
```java


<main>
	<h2 class="page--title">여행일지</h2>
	<hr>
	<br>

	<form action="/board/update/${id}" method="post" enctype="multipart/form-data">
		<input type="hidden" name="id" value="${id}">
		<table class="table">
			<tr>
				<td><input class="form-control" id="title" type="text" name="title" value="${boardDto.title}"></td>
			</tr>
		</table>
		<div class="container">
			<textarea class="summernote" id="summernote" name="content">${boardDto.content}</textarea>
		</div>
		<div class="custom-file">
			<input type="file" class="custom-file-input" id="customFile" accept=".jpg, .jpeg, .png" name="file">
			<label class="custom-file-label" for="customFile">${boardDto.fileName}</label>
		</div>
		<div style="margin-top: 40px;" class="d-flex justify-content-center">
			<button type="button" id="backPage" class="blue--btn--small" style="margin-right: 60px; padding-left: 9px; background-color: gray" onclick="location.href='/board/list/1'">
				<ul class="d-flex justify-content-center" style="margin: 0;">
					<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px; margin-right: 5px;">keyboard_backspace</span>
					<li>취소
				</ul>
			</button>
			<button type="submit" class="blue--btn--small" id="writeBtn">
				<ul class="d-flex justify-content-center" style="margin: 0;">
					<li style="margin-right: 4px;">입력 완료
					<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px;">done</span>
				</ul>
			</button>
		</div>
	</form>
</main>
<script>
	$(document).ready(function() {
		$('#summernote').summernote({
			height : 500,
			tabsize : 2,
			minHeight : null,
			maxHeight : null,
			focus : true,
			lang : 'ko-KR'
		});
	});

	$(".custom-file-input").on(
			"change",
			function() {
				var fileName = $(this).val().split("\\").pop();
				$(this).siblings(".custom-file-label").addClass("selected")
						.html(fileName);
			});

	// 뒤로가기 버튼
	$(document).ready(function() {
		$("#backPage").on("click", function() {
			// form 제출 동작 중지
			event.preventDefault();

			var boardId = $("input[name='boardId']").val();
			var backConfirm = confirm("작성중인 게시글이 저장되지 않습니다.\n정말 나가시겠습니까?");
			if (backConfirm) {
				window.history.back();
			} else {
				return false;
			}
		});
	});
</script>

<input type="hidden" name="menuName" id="menuName" value="여행일지">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<details>
<summary> 👉🏻 board.js  </summary>
  
```java

let boardList = []; // boardList 변수 정의 및 초기화

// 게시물 목록 상세보기
$(document).ready(function() {
	$(".tr--boardList").on("click", function() {
		let boardId = parseInt($(this).attr("id").split("boardDetail")[1]);

		// boardId 값 경로에 넣어서 controller 타게하기
		$.ajax({
			type: "GET",
			url: `/board/detail/${boardId}`,
			contentType: "application/json; charset=utf-8"
		})
			.done(function(board) {
				if ($("#userRole").val() == $("#managerRole").val()) {
					$("#deleteButton").show();
				} else if (board.userId == $("#loginUserId").val()) {
					$("#updateButton").show();
					$("#deleteButton").show();
				}

				// 모달창
				$(".board--title--modal").text(board.title); // 문자열로 값 렌더링 처리
				$(".board--date").text(board.createdAt.substr(0, 10) + " " + board.createdAt.substr(11, 0));

				$(".board--content").html(board.content); // 태그들 태그로 인식 처리
				$(".board--userId").text(board.userId);
				$(".board--viewCount").text(board.viewCount);

				if (board.statement) {
					$(".board--heartCount").attr("src", "/images/like/like.png");
				} else {
					$(".board--heartCount").attr("src", "/images/like/unLike.png");
				}
				$(".board--heartCount").text(board.heartCount);

				// boardId 값 보내기
				$(".board--heartCount").attr("boardId", boardId);

				// update시 수정할 게시물 번호 설정
				$("input[name='boardId']").val(board.id);
			})
			.fail(function(error) {
				console.log(error);
			});
	});
});

// 좋아요 클릭
$(document).on("click", ".board--heartCount", function() {
	let boardId = parseInt($(this).attr("boardId"));

	$.ajax({
		type: "POST",
		url: `/board/detail/${boardId}`,
		contentType: "application/json; charset=utf-8"
	})
		.done(function(heartCount) {
			$(".board--heartCount").text(heartCount);

			if ($(".board--heartCount").attr("src") == "/images/like/unLike.png") {
				$(".board--heartCount").attr("src", "/images/like/like.png");
			} else {
				$(".board--heartCount").attr("src", "/images/like/unLike.png");
			}
		})
		.fail(function(error) {
			console.log(error);
		});
});

// 게시글 수정
$(document).ready(function() {
	$("#updateButton").on("click", function() {
		let boardId = $("input[name='boardId']").val();
		location.href = `/board/update/${boardId}`;
	});
});

// 게시글 삭제
$(document).ready(function() {
	$("#deleteButton").on("click", function() {
		let boardId = $("input[name='boardId']").val();
		let deleteConfirm = confirm("정말 삭제하시겠습니까?");
		if (deleteConfirm) {
			location.href = `/board/delete/${boardId}`;
		} else {
			return false;
		}
	});
});
```
</details>
<br>

### 💬 *공항 위치 조회*

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/91d457e6-86d0-4acd-91aa-770f995bdafb"> </img></td>
   </tr>
</table>

<details>
<summary> 👉🏻 mapApi.jsp  </summary>
  
```java
<main>
	<h2 class="page--title">공항 위치 정보</h2>
	<hr>
	<br>

	<div class="choice--airport">
		<div class="visual--banner">
			취항지 공항의 위치 및 시설 정보, 주변 시설 정보를<br> 확인하실 수 있습니다.
		</div>
	</div>

	<div class="list--searchOpt">
		<form action="/map" method="post">
			<div class="d-flex justify-content-center align-items-end" style="margin-bottom: 40px;">
				<div class="form-group" style="width: 300px; margin: 0 30px">
					<label for="selectContinent">지역</label> <select class="form-control"
						name="selectContinent" id="id--selectContinent">
						<option value="">공항을 선택해주세요</option>
						<option value="대한민국">대한민국</option>
						<option value="동북아시아">동북아시아</option>
						<option value="동남아시아/서남아시아">동남아시아/서남아시아</option>
						<option value="미국">미국</option>
						<option value="유럽">유럽</option>
						<option value="대양주/괌">대양주/괌</option>
						<option value="러시아/몽골/중앙아시아">러시아/몽골/중앙아시아</option>
						<option value="중동/아프리카">중동/아프리카</option>
					</select>
				</div>
	
				<div class="form-group" style="width: 300px; margin: 0 30px">
					<label for="airport">공항</label> 
					<select name="selectAirport" class="form-control" id="id--selectAirport">
						<option value="">전체</option>
					</select>
				</div>
				<button type="button" class="btn--search blue--btn--small" id="searchAirport">
					<ul class="d-flex justify-content-center" style="margin: 0;">
						<li style="margin-right: 4px;">조회
						<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 20px; margin-top: 3px;">search</span>
					</ul>
				</button>
				<br>
			</div>
			<div id="result"></div>
		</form>
	</div>

	<div id="map" style="height: 600px;"></div>

</main>

<input type="hidden" name="menuName" id="menuName" value="공항 위치 정보">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<br>

### 7️⃣ 마일리지 샵
💬 *마일리지 높은 순 / 낮은 순 정렬*

<details>
<summary> 👉🏻 Contents  </summary>

<ul>
    <li>브랜드와 이름으로 검색 가능 </li>
    <li>페이징 처리 </li>
    <li>옵션 선택 시 수량과 총 금액 출력(ajax 통신) </li>
    <li>기프티콘 유효기간은 1년으로 설정 </li>
</ul>
</details>

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/5dd37b6e-c4c4-4611-819b-71e126852dad"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/0951f02d-9ea9-4070-a278-a2f571ca4c31"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/802d8e7b-0491-44ef-87f8-4447f8a8290b"> </img></td>
   </tr>
</table>

<details>
<summary> 👉🏻 productMainPage.jsp  </summary>
  
```java


<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
		<input type="hidden" name="menuName" id="menuName" value="상품 목록">
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
		<input type="hidden" name="menuName" id="menuName" value="마일리지샵">
	</c:otherwise>
</c:choose>



<main>
	<h2 class="page--title">마일리지샵</h2>
	<hr>
	<br>
	<div class="filter--div">
		<div>
			<div class="form--div">
				<form action="/product/productSearch" method="get">
					<select title="상품 선택 검색" class="white" id="searchOption" name="searchOption">
						<option value="brand">브랜드</option>
						<option value="name">이름</option>
					</select> <input type="text" name="searchProduct" id="searchProduct">
					<!-- 검색 버튼 -->
					<button type="submit" id="searchButton">
						<ul class="d-flex justify-content-center" style="margin: 0;">
							<li style="height: 24px; margin-right: 2px;">조회
							<li style="height: 24px;"><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 18px; padding-top: 4px;">search</span></li>
						</ul>
					</button>
				</form>
			</div>
		</div>
		<div>
			<div class="sort_area">
				<select title="상품 정렬 순서" class="white gifticon-order" id="selectBoxId">
					<option value="basic">옵션 선택</option>
					<option value="ASC">마일리지순 낮은 순</option>
					<option value="DESC">마일리지순 높은 순</option>
				</select>
			</div>
		</div>
	</div>
	
	<div>
		<!-- 상품 메인 페이지 -->
		<div class="product--empty">
			<c:forEach var="productList" items="${productList}">
				<div class="product_card" id="product">
					<div class="prd_img">
						<a href="/product/productdetail/${productList.id}" class="aTagImage"><img class="imgClass" alt="prd_img" src="${productList.productImage}"></a>
					</div>
					<dl class="prd_info">
						<dt style="margin-bottom: 5px;">
							[${productList.brand}]&nbsp;${productList.name}
						</dt>
						<dd>
							<div class="price">
								<span class="num">${productList.priceNumber()}</span> <span class="unit">마일</span>
							</div>
							<div class="date_info hidden"></div>
							<input type="hidden" value="${productList.count}" name="countName" class="count">
						</dd>
					</dl>
				</div>
			</c:forEach>
		</div>

		<ul class="page--list">
			<c:forEach begin="${paging.firstPage}" end="${paging.lastPage}" var="i">
				<li>
					<a href="/product/productMain/${searchOrder}?curPage=${i}">
					<c:if test="${i eq paging.curPage}">
						<span style="font-weight: 700; color: #007bff">${i}</span>
					</c:if>
					<c:if test="${i ne paging.curPage}">${i}</c:if>
					</a>
				</li>
			</c:forEach>
		</ul>
		
		<c:if test="${\"관리자\".equals(principal.userRole)}">
			<div style="width: 100%; text-align: right">
				<button type="button" class="blue--btn--small" onclick="location.href='/product/registration'">
					<ul class="d-flex justify-content-center" style="margin: 0;">
						<li style="margin-right: 4px;">상품 등록
						<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px;">add</span>
					</ul>
				</button>
			</div>
		</c:if>

		<div class="announcement">
			<h3>이용안내</h3>
			<h5>■ 상품 연장 및 환불</h5>
			<ul>
				<li>유효기간 만료 전 : 마일리지 사용몰 &gt; 구매내역</li>
				<li>유효기간 만료 후 : 연장 불가, 환불 가능</li>
				<li>단 환불 시 유효기간이 지난 마일리지는 자동 소멸되오니 유의 해주시기 바랍니다.</li>
			</ul>

			<h5>■ 판매 상품은 준비된 수량의 소진 속도에 따라 판매 기한 내에 조기 매진될 수 있습니다.</h5>
			
			<h5>■ 마일리지는 '본인' 사용 원칙입니다.</h5>

		</div>
	</div>
</main>
<script>

$("#searchButton").on("click", function() {
    let search = $("#searchProduct").val().replaceAll(" ","");
    console.log(search);
    if (search == "") {
        console.log("입력된 검색어가 없습니다.");
        return false;			
    }
});

$("#searchProduct").on("keyup", function(e) {
    let search = $("#searchProduct").val().replaceAll(" ","");
	console.log(search);
    if (e.keyCode == "13") {
        if (search == "") {
            e.preventDefault();
        }
    }
});

$(document).ready(function(){
        console.log(`${searchOrder}`);
        
		if ("ASC" == `${searchOrder}`) {
			$("#selectBoxId option").eq(1).prop("selected", "true");
		} else if ("DESC" == `${searchOrder}`) {
			$("#selectBoxId option").eq(2).val("DESC").prop("selected", "true");
		}
		
    $(".gifticon-order").on("change", () => {
        let selectBox = document.getElementById("selectBoxId");
        let value = selectBox.options[selectBox.selectedIndex].value;
         if (value === "ASC" || value === "DESC") {
            location.href = "/product/productMain/"+value;
        } 
         

    });
    
    let count = document.getElementsByClassName('count');
    for (i = 0; i < count.length; i++) {
        if (count[i].value == 0) {
            document.getElementsByClassName('product_card')[i].className += ' soldout';
        }
    }
});

</script>

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<details>
<summary> 👉🏻 detailPage.jsp  </summary>
  
```java


<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>


<main>

	<div class="container">
		<div class="prd_detail mar_to50">
			<!-- 상품 정보영역 -->
			<div class="prd_info">
				<img alt="" class="productImg" src="${shopProduct.productImage}">
				<div class="left--container" style="min-width: 552px">
					<h1 class="title">[${shopProduct.brand}] ${shopProduct.name}</h1>
					<hr>
					<%-- <img alt="" class="productImg" src="/uploadImage/${shopProduct.productImage}"> --%>

				<div class="mileage">
                  <c:choose>
                     <c:when test="${principal.userRole == '관리자'}">
                     </c:when>
                     <c:otherwise>
                        <c:choose>
                           <c:when test="${principal == null}">
                              <p class="desc">
                                 <a href="/login" class="btn_arrow flow-action-login">로그인</a> 을 하시면 마일리지를 확인하실 수 있습니다.
                              </p>
                           </c:when>
                           <c:otherwise>
                              <c:choose>
                                 <c:when test="${mileage.balance != null}">
                                    <p>
                                       현재 마일리지 : <span class="">${mileage.balanceNumber()}</span>
                                    </p>
                                    <span class="myMileage" style="display: none">${mileage.balance}</span>
                                 </c:when>
                                 <c:otherwise>
                                    <p>
                                       현재 마일리지 : <span class="">0</span>
                                    </p>
                                    <span class="myMileage" style="display: none">0</span>
                                 </c:otherwise>
                              </c:choose>
                           </c:otherwise>
                        </c:choose>
                     </c:otherwise>
                  </c:choose>
               </div>

					<!-- 상품 선택영역 -->
					<form name="frmDefault" id="frmDefault" method="post" action="/product/buyProduct">
						<div class="select_area">
							<select id="optionList" title="상품 선택">
								<option value="">옵션을 선택해주세요.</option>
								<option value="001">[${shopProduct.brand}] ${shopProduct.name} | ${shopProduct.count}개 남음</option>
							</select>
							
							<div class="selected_prd 001" style="display: none;">
								<div class="tit d-flex justify-content-between">
									<p>
										<span class="type">[${shopProduct.brand}] ${shopProduct.name} ㅣ <fmt:formatNumber value="${shopProduct.price}" pattern="#,###" /> 마일
										</span>
									</p>
									<a href="#none" class="btn_delete"><span class="material-symbols-outlined hidden"> close </span></a>
								</div>
								<div class="quantity">
									<div class="btn_number_box small">
										<div class="number--box--div">
											<button type="button" class="btn btn-light minus">-</button>
											<input type="text" name="amount" title="상품 개수" value="1" readonly="readonly" id="amount">
											<button type="button" class="btn btn-light plus">+</button>
										</div>
									</div>
								</div>
								<hr style="margin: 20px 0">
							</div>
						</div>
						<div class="price">
							<span class="num each_mile" style="display: none">${shopProduct.price}</span>

							<dl class="total_mile">
								<dd>
									<strong class="total--mileage">총 필요 마일리지</strong>
								</dd>
								<dd>
									<span class="num" id="spanPrice"><fmt:formatNumber value="${shopProduct.price}" pattern="#,###" /></span><span>&nbsp;마일</span> 
									<input type="hidden" value="${shopProduct.price}" name="productPrice" id="productPrice" readonly="readonly">
								</dd>
							</dl>

							<div class="btn_area">

								<c:choose>
									<c:when test="${principal != null}">
										<c:if test="${principal.userRole != '관리자'}">
											<div id="inputEmail" class="d-flex justify-content-between align-items-end">
												<strong>이메일</strong>
												<input type="text" name="email" placeholder="이메일을 입력 해주세요" id="inputEmail" class="email" value="${email}"> <input type="hidden" name="gifticonImageName" value="${shopProduct.gifticonImage}">
											</div>
										</c:if>

										<br>
										<c:choose>
											<c:when test="${principal.userRole == '관리자'}">
												<button type="button" class="blue--btn--small" data-toggle="modal" data-target="#myModal" style="width: 100%;">
													<ul class="d-flex justify-content-center" style="margin: 0;">
														<li style="margin-right: 4px;">수정
														<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px;">edit</span>
													</ul>
												</button>
											</c:when>
											<c:otherwise>
												<button type="submit" class="blue--btn--small buyButton" id="buyButton">
													<ul class="d-flex justify-content-center" style="margin: 0;">
														<li style="margin-right: 4px;">구매
														<li><span class="material-symbols-outlined" style="font-size: 22px; margin-top: 3px;">done</span>
													</ul>
												</button>
											</c:otherwise>
										</c:choose>
									</c:when>
								</c:choose>

							</div>
						</div>
						<input type="hidden" name="productId" value="${shopProduct.id}"> <input type="hidden" name="description" value="[${shopProduct.brand}] ${shopProduct.name}"> <input type="hidden"
							name="hiddenCount" value="${shopProduct.count}">
					</form>
				</div>

				<!-- 상품 선택영역 -->

			</div>
			<!--// 상품 정보영역 -->
			<!-- Button to Open the Modal -->

			<!-- The Modal -->
			<div class="modal" id="myModal">
				<div class="modal-dialog">
					<div class="modal-content">

						<!-- Modal Header -->
						<div class="modal-header">
							<h4 class="modal-title">상품 수정</h4>
							<button type="button" class="close" data-dismiss="modal">&times;</button>
						</div>

						<!-- Modal body -->
						<form action="/product/update" method="post" enctype="multipart/form-data">
							<div class="modal-body">
									<input type="text" value="${shopProduct.brand}" name="brand">
									<input type="text" value="${shopProduct.name}" name="name">
									<input type="text" value="${shopProduct.count}" name="count">
									<input type="text" value="${shopProduct.price}" name="price">
									<input type="hidden" value="${shopProduct.id}" name="id">
							</div>
	
							<!-- Modal footer -->
							<div class="modal-footer">
								<button type="submit" class="blue--btn--small" style="margin: 0 10px">
									<ul class="d-flex justify-content-center" style="margin: 0;">
										<li style="margin-right: 4px;">수정
										<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px;">edit</span>
									</ul>
								</button>
								<button type="button" class="blue--btn--small" style="margin: 0 10px; background-color: gray" onclick="location.href='/product/delete/${shopProduct.id}'">
									<ul class="d-flex justify-content-center" style="margin: 0;">
										<li style="margin-right: 4px;">삭제
										<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px;">delete_forever</span>
									</ul>
								</button>
							</div>
						</form>

					</div>
				</div>
			</div>

		</div>
		<!-- 상품정보 탭 -->
		<div class="tab_wrap3">
			<ul class="tab_head t4">
				<li class="on"><a href="#none" class="tab_head--li" onclick="toggleTab(0);">상품정보</a></li>
				<li><a href="#none" class="tab_head--li" onclick="toggleTab(1);">사용안내</a></li>
				<li><a href="#none" class="tab_head--li" onclick="toggleTab(2);">상품 정보 제공 고시</a></li>
				<li><a href="#none" class="tab_head--li" onclick="toggleTab(3);">환불 안내</a></li>
			</ul>
			<div class="tab_content">
				<div id="tab1" class="tab_cont on">
					<div class="inner">
						<!-- 상품 정보 내용 -->
						<table class="tbl_prdinfo list--table" border="1">
							<colgroup>
								<col style="width: 200px;">
								<col>
							</colgroup>
							<thead>
								<tr class="tbl_prdinfo_tit">
									<th colspan="2" class="NamoSE_border_show">상품 상세 정보</th>
								</tr>
							</thead>
							<tbody>
								<tr>
									<td class="td_sub_tit">사용 방법</td>
									<td>- <span style="color: red;">교환 유효기간은 발행일로부터 365일입니다.</span><br></td>
								</tr>
								<tr>
									<td class="td_sub_tit">주의사항</td>
									<td>- 메뉴 변경 불가<br>
									    - 할인, 이벤트 적용 및 포인트 적립 불가<br>
									    - 일부 백화점 및 특수매장 사용불가
									</td>
								</tr>
								<tr>
									<td class="td_sub_tit">사용 불가 매장</td>
									<td>- 서울/경기/인천 : 스타필드고양PK마켓점, 인천공항점, 파주첼시아울렛점, 이대ECC점, 영종대교휴게소점, 덕평자연휴게소점, 일산벨라시타점, 마포일진빌딩점, 도이치오토월드점, CGV고양행신점, CGV부천점, CGV평촌점, CGV평택점<br> 
										- 그 외 지역 : 부산센텀점, 천안신세계점, 신세계대구점, 대구이월드점, 신세계마산점, 대명델피노점, CGV청주율량점, 서천국립생태원점, 상록리조트점, CGV목포평화광장점, CGV포항점, CGV대구스타디움점, CGV광주금남로점, CGV제주점
									</td>
								</tr>
							</tbody>
						</table>
					</div>
				</div>
				<div id="tab2" class="tab_cont" style="display: none">
					<div class="inner">
						<!-- 사용안내 내용 -->
						<table class="tbl_prdinfo list--table" border="1">
							<colgroup>
								<col style="width: 200px;">
								<col>
							</colgroup>
							<thead>
								<tr class="tbl_prdinfo_tit">
									<th colspan="2" class="NamoSE_border_show">weekly deals 사용 설명</th>
								</tr>
							</thead>
							<tbody>
								<tr>
									<td class="td_sub_tit">사용안내</td>
									<td>- 그린항공 홈페이지 &gt; 그린클럽 &gt; 마일리지 사용몰 &gt; Weekly Deals에서 마일리지 공제<br> - 주문내역을 SMS로 발송 후, 수신 문자 내역을 해당 매장에서 확인 후 사용<br> <br> 문자가 미수신된 경우 아래와 같이 휴대폰 확인 부탁드립니다.<br>
										- 데이터 차단 (wi-fi 사용) 혹은 데이터 제한 요금제 사용 여부 확인 부탁드립니다.<br> - 휴대폰 스팸 설정 여부 확인 부탁드립니다. (통신사에 요청했거나, 단말기내 스팸 문구 설정)<br> - 수신 번호가 15XX, 060, 070으로 시작하는 경우 스팸 차단 가능성이 있습니다.<br> - 그 외
										특정 문구 사용시 단말기내 스팸 보관함으로 필터링 될 수 있습니다.<br> - 전원이 꺼져 있거나, 망 이외의 지역에 있는지 확인 부탁드립니다.<br> - 구형 스마트폰 단말기 및 기타 단말기 오류 등으로 인해 수신을 못할 수 있습니다.<br> - 문자 발송까지 시간이 다소 소요됩니다.<br> 위 사항
										확인하시고 상품 구매 24시간 경과 후에도 문자가 미수신된 경우 고객센터로 연락 주시기 바랍니다.
									</td>
								</tr>
							</tbody>
						</table>
					</div>
				</div>
				<div id="tab3" class="tab_cont" style="display: none">
					<div class="inner">
						<!-- 상품 정보제공 고시 내용 -->
						<table class="tbl_prdinfo list--table" border="1">
							<colgroup>
								<col style="width: 200px;">
								<col>
							</colgroup>
							<thead>
								<tr class="tbl_prdinfo_tit">
									<th colspan="2" class="NamoSE_border_show">상품 정보제공 고시</th>
								</tr>
							</thead>
							<tbody>
								<tr>
									<td class="td_sub_tit">발행자</td>
									<td>㈜케이티알파</td>
								</tr>
								<tr>
									<td class="td_sub_tit">유효기간</td>
									<td>- 공정거래위원회 모바일상품권 신유형 표준약관에 근거합니다.<br> - 365일 (각 상품의 유효기간 다르니 상품설명에서 확인하시길 바랍니다.)<br> - 일부 상품의 경우, 유효기간 제한될 수 있습니다.
									</td>
								</tr>
								<tr>
									<td class="td_sub_tit">이용조건</td>
									<td>- 상품설명에서 기간연장 불가 안내가 명시돼 있는 경우 기간 연장은 불가합니다.<br> - 유효기간 이내에만 연장 가능하며 기존 유효기간에서 3개월씩 최대 5년이내 연장 가능합니다.<br> - 쿠폰 유효기간 만료시 기간연장은 불가하며 환불만 가능합니다.
									</td>
								</tr>
								<tr>
									<td class="td_sub_tit">지급보증</td>
									<td>본 기프티쇼는 지급보증 및 보증보험계약 없이 ㈜케이티알파의 신용으로 발행합니다.</td>
								</tr>
							</tbody>
						</table>
					</div>
				</div>
				<div id="tab4" class="tab_cont" style="display: none">
					<div class="inner">
						<!-- 연장/환불 안내 내용 -->
						<table class="tbl_prdinfo list--table">
							<colgroup>
								<col style="width: 200px;">
								<col>
							</colgroup>
							<thead>
								<tr class="tbl_prdinfo_tit">
									<th colspan="2" class="NamoSE_border_show">환불 정보</th>
								</tr>
							</thead>
							<tbody>
								<tr>
									<td>[환불]<br>* <span style="text-decoration: underline;">환불 시 유효기간이 만료된 마일리지는 자동 소멸</span>되오니 주의 부탁
										드립니다.<br> * 환불 방법<br> - 쿠폰 유효기간 이내: 그린항공 홈페이지 &gt; 그린클럽 &gt; 마일리지사용몰 &gt; 마일리지사용몰 구매내역에서 직접 취소<br> - 쿠폰 유효기간 만료 및 연장된 쿠폰: 그린 고객센터 문의(1588-8180)
									</td>
								</tr>
								<tr>
									<td>환불 관련 문의는 그린 고객센터로 연락하여 주시기 바랍니다.</td>
								</tr>
							</tbody>
						</table>
					</div>
				</div>
			</div>
		</div>

	</div>
	<div class="d-flex justify-content-center" style="margin-top: 20px;">
		<button type="button" class="blue--btn--small" style="padding-left: 9px; background-color: gray" onclick="location.href='/product/productMain/clasic'">
			<ul class="d-flex justify-content-center" style="margin: 0;">
				<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px; margin-right: 5px;">keyboard_backspace</span>
				<li>목록
			</ul>
		</button>
	</div>
</main>
<script type="text/javascript">
		/* 옵션 선택하면 구매하기 버튼 숨기기 */
		let buyBtn = $("#buyButton").hide();
		let inputEmail = $("#inputEmail").hide();

/* 제품 옵션, 구매 버튼 보이게 */
	$("#optionList").on("change", function() {
		let selectedOption = $(this).val();
		buyBtn.show();
		inputEmail.show();
		
		if ($.trim(selectedOption) != "") {
			$(".selected_prd").hide();
			$(".selected_prd." + selectedOption).first().show();	
		}
	
		$(this).val("");
	});
		
	// 삭제 버튼 클릭 시
	$(".btn_delete").on("click", function() {
		let countInput = $("input[name='amount']");
		let priceElement = $(".price .num.each_mile");
		let totalPriceElement = $(".total_mile .num");
		let initialPrice = parseInt(priceElement.text());
		
		$("#optionList option").eq(0).attr("selected", true);
		buyBtn.hide();
		inputEmail.hide();
		countInput.val(1);
		totalPriceElement.text(initialPrice);

		/* $(this).parent().hide(); */
		$('.selected_prd').hide();
		
	});
	
	// 수량 증가 버튼 클릭 시
	document.querySelector('.plus')
			.addEventListener('click', function() {
						let minusTarget = document.querySelector('.minus');
						let target = document.querySelector('.plus');
						let countInput = document.querySelector('input[name="amount"]');
						let countValue = parseInt(countInput.value); 
						
						let priceElement = document.querySelector('.price .num.each_mile');
						let totalPriceElement = document.querySelector('.total_mile .num');
						let price = parseInt(priceElement.textContent);
						let hiddenPrice = document.querySelector('input[name="productPrice"]'); 
						let hiddenCount = document.querySelector('input[name="hiddenCount"]');
						
						// 구매 수량 5개 제한 제거
						countInput.value = countValue + 1;
						totalPriceElement.textContent = priceToString(price * (countValue + 1));
						hiddenPrice.value = price * (countValue + 1);
						hiddenCount.value = ${shopProduct.count} - countInput.value
						
						minusTarget.disabled = false;

						if (${shopProduct.count} == countValue){
							countInput.value = countValue;
							target.disabled = true;
							alert('최대 수량입니다.');
							
						}
						
						if (${shopProduct.count} == countValue){
							countInput.value = countValue;
							target.disabled = true;
							alert('최대 수량입니다.');
						}
					});

	// 수량 감소 버튼 클릭 시
	document.querySelector('.minus')
			.addEventListener('click', function() {
						let target = document.querySelector('.plus');
						let minusTarget = document.querySelector('.minus');
						let countInput = document.querySelector('input[name="amount"]');
						let countValue = parseInt(countInput.value);
						let priceElement = document.querySelector('.price .num.each_mile');
						let totalPriceElement = document.querySelector('.total_mile .num');
						let price = parseInt(priceElement.textContent);
						let hiddenPrice = document.querySelector('input[name="productPrice"]');
						let hiddenCount = document.querySelector('input[name="hiddenCount"]');
						
						if (countValue > 1) {
							countInput.value = countValue - 1;
							totalPriceElement.textContent = priceToString(price * (countValue - 1));
							hiddenPrice.value = priceToString(price * (countValue - 1));
							hiddenCount.value = ${shopProduct.count} - countInput.value
							target.disabled = false;
						} else if (countValue > 0) {
							minusTarget.disabled = true;
							alert('최소 1개 이상 선택해주시기 바랍니다.');
						}
					});
	
	function priceToString(price1) {
	    return price1.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ',');
	}
	
	/* 마일리지 비교 */
	document.querySelector('.buyButton')
			.addEventListener('click', function() {
				let email = $('.email').val();
				let exptext = /^[A-Za-z0-9_\.\-]+@[A-Za-z0-9\-]+\.[A-Za-z0-9\-]+/;
				let myMileage = document.querySelector('.myMileage').innerHTML;
				let total = $('#productPrice').val();
				let amount = $('#amount').val(); 
				let hiddenCount = document.querySelector('input[name="hiddenCount"]');
				

				if(parseInt(myMileage) < parseInt(total)){
					console.log(myMileage)
					console.log(total*amount)
					
					alert('마일리지가 부족합니다.');
					 event.preventDefault();
					 location.reload();
				}else if(email == null || exptext.test(email) == false){
					alert("이메일 형식이 올바르지 않습니다.");
					event.preventDefault();
					 location.reload();
				}

			});
	
	var tabContents = document.getElementsByClassName("tab_cont");
    for (var i = 1; i < tabContents.length; i++) {
        tabContents[i].style.display = "none";
    }
    
	function toggleTab(tabIndex) {
		 	

	        // 모든 탭 내용 숨기기
	        var tabContents = document.getElementsByClassName("tab_cont");
	        for (var i = 0; i < tabContents.length; i++) {
	            tabContents[i].style.display = "none";
	        }
	        // 선택한 탭 내용 보이기
	        var selectedTab = document.getElementById("tab" + (tabIndex + 1));
	        console.log(selectedTab)
	        selectedTab.style.display = "block";
	        
	    }

</script>


	<input type="hidden" name="menuName" id="menuName" value="마일리지샵">

	<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<details>
<summary> 👉🏻 registrationPage.jsp  </summary>
  
```java


<c:choose>
	<c:when test="${\"관리자\".equals(principal.userRole)}">
		<%@ include file="/WEB-INF/view/layout/headerManager.jsp"%>
	</c:when>
	<c:otherwise>
		<%@ include file="/WEB-INF/view/layout/header.jsp"%>
	</c:otherwise>
</c:choose>


	<main>
		<h2 class="page--title">상품 등록</h2>
		<hr>
		<br>
	
		<form action="/product/insert" method="post" enctype="multipart/form-data">
			<div class="d-flex flex-column align-items-center">
				<table class="list--table--reverse" border="1" style="width: 800px;">
					<tr>
						<th>브랜드명</th>
						<td><input type="text" name="brand" id="brand"> </td>
					</tr>
					<tr>
						<th>상품명</th>
						<td><input type="text" name="name" id="name"></td>
					</tr>
					<tr>
						<th>가격</th>
						<td><input type="number" name="price" min="1" maxlength="10" oninput="maxLengthCheck(this)"></td>
					</tr>
					<tr>
						<th>수량</th>
						<td><input type="number" name="count" min="1" maxlength="4" oninput="maxLengthCheck(this)"></td>
					</tr>
					<tr>
						<th>상품 이미지</th>
						<td><input type="file" class="form-control-file" name="file"></td>
					</tr>
					<tr>
						<th>기프티콘 이미지</th>
						<td><input type="file" class="form-control-file" name="file2"></td>
					</tr>
				</table>
				<div style="margin-top: 40px" class="d-flex align-items-end">
					<button type="button" class="blue--btn--small" style="padding-left: 9px; background-color: gray; margin: 0 20px" onclick="location.href='/product/productMain/clasic'">
						<ul class="d-flex justify-content-center" style="margin: 0;">
							<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px; margin-right: 5px;">keyboard_backspace</span>
							<li>취소
						</ul>
					</button>
					<button type="submit" class="blue--btn--small" id="regBtn">
						<ul class="d-flex justify-content-center" style="margin: 0;">
							<li style="margin-right: 4px;">입력 완료
							<li><span class="material-symbols-outlined material-symbols-outlined-white" style="font-size: 22px; margin-top: 3px;">done</span>
						</ul>
					</button>
				</div>
			</div>
		</form>
	</main>

<script type="text/javascript">
function maxLengthCheck(object){
    if (object.value.length > object.maxLength){
      object.value = object.value.slice(0, object.maxLength);
    }    
  }
</script>
<input type="hidden" name="menuName" id="menuName" value="상품 등록">

<%@ include file="/WEB-INF/view/layout/footer.jsp"%>

```
</details>

<details>
<summary> 👉🏻 mileage.js  </summary>
  
```java

$(document).ready(function() {
	$('#liPeriod1').trigger('click');
	$(function() {
		$("#sCalendar01").datepicker({
			dateFormat: "yy.mm.dd",
			changeMonth: true,
			changeYear: true
			// 추가적인 옵션 설정
		});

		$("#sCalendar02").datepicker({
			dateFormat: "yy.mm.dd",
			changeMonth: true,
			changeYear: true
			// 추가적인 옵션 설정
		});
	});

	/* 체크박스 전체 선택시 전체 선택 */
	$("#checkboxList #mileageType0").on("click", function() {
		let chk = $("input[type=checkbox]")
		if ($(this).is(":checked")) {
			chk.prop("checked", true);
		} else {
			chk.prop("checked", false);
		}
	});

	$(".searchKind").change(function() {
		if ($(".searchKind:checked").length == $(".searchKind").length) {
			$("#mileageType0").prop("checked", true);
		} else {
			$("#mileageType0").prop("checked", false);
		}
	});

	/* 기간/가입일 조회 기능 */
	$("#searchType2").on("click", function() {

		if ($('#dd_period_detail').is(':visible') == true) {
			$('#dd_period_detail').hide();
		}
	});
	/* 기간/가입일 조회 기능 */
	$("#searchType1").on("click", function() {

		if ($('#dd_period_detail').is(':visible') == false) {
			$('#dd_period_detail').show()
		}
	});
	/* 기간별 조회 기능 1개뤟 */
	$('#liPeriod1').on("click", function() {

		let today = new Date();
		let todayStart = new Date();
		todayStart.setMonth(todayStart.getMonth() - 1)
		let year = today.getFullYear();
		let year2 = todayStart.getFullYear();
		let month = ('0' + (today.getMonth() + 1)).slice(-2);
		let month2 = ('0' + (todayStart.getMonth() + 1)).slice(-2);
		let day = ('0' + today.getDate()).slice(-2);
		let dateString = year + '-' + month + '-' + day;
		let dateString2 = year2 + '-' + month2 + '-' + day;
		$("#sCalendar02").val(dateString);
		$("#sCalendar01").val(dateString2);

	});
	/* 기간별 조회 기능 3개뤟 */
	$('#liPeriod3').on("click", function() {

		let today = new Date();
		let todayStart = new Date();
		todayStart.setMonth(todayStart.getMonth() - 3)
		let year = today.getFullYear();
		let year2 = todayStart.getFullYear();
		let month = ('0' + (today.getMonth() + 1)).slice(-2);
		let month2 = ('0' + (todayStart.getMonth() + 1)).slice(-2);
		let day = ('0' + today.getDate()).slice(-2);
		let dateString = year + '-' + month + '-' + day;
		let dateString2 = year2 + '-' + month2 + '-' + day;
		$("#sCalendar02").val(dateString);
		$("#sCalendar01").val(dateString2);
	});
	/* 기간별 조회 기능 6개뤟 */
	$('#liPeriod6').on("click", function() {

		let today = new Date();
		let todayStart = new Date();
		todayStart.setMonth(todayStart.getMonth() - 6)
		let year = today.getFullYear();
		let year2 = todayStart.getFullYear();
		let month = ('0' + (today.getMonth() + 1)).slice(-2);
		let month2 = ('0' + (todayStart.getMonth() + 1)).slice(-2);
		let day = ('0' + today.getDate()).slice(-2);
		let dateString = year + '-' + month + '-' + day;
		let dateString2 = year2 + '-' + month2 + '-' + day;
		$("#sCalendar02").val(dateString);
		$("#sCalendar01").val(dateString2);
	});
	/* 기간별 조회 기능 1년 */
	$('#liPeriod12').on("click", function() {

		let today = new Date();
		let todayStart = new Date();
		todayStart.setMonth(todayStart.getMonth() - 12)
		let year = today.getFullYear();
		let year2 = todayStart.getFullYear();
		let month = ('0' + (today.getMonth() + 1)).slice(-2);
		let month2 = ('0' + (todayStart.getMonth() + 1)).slice(-2);
		let day = ('0' + today.getDate()).slice(-2);
		let dateString = year + '-' + month + '-' + day;
		let dateString2 = year2 + '-' + month2 + '-' + day;
		$("#sCalendar02").val(dateString);
		$("#sCalendar01").val(dateString2);
	});
	$("#liPeriods").on("click", function() {

		$("#sCalendar01").val("");
		$("#sCalendar02").val("");
	});

	/* 마일리지 조회 form으로 ajax 보내기 */
	$('#mileage--search').on("click", function() {

		let chkArr = [];
		$("input[type=checkbox]:checked").each(function() {
			let chk = $(this).val()
			chkArr.push(chk);
		});


		let form = $("form").serialize();
		console.log("form : " + form);
		// ? (@requ Stirn , sTr s, f )
		// json -- body --> @requestBody
		let startTime = $("#sCalendar01").val()
		let endTime = $("#sCalendar02").val()
		$.ajax({
			url: "/api/selectMileageList",
			type: "get",
			contentType: "application/json; charset=utf-8",
			dataType: "json",

			traditional: true,

		}).done(function(response) {
			$("#savemileageList--tr--thead").empty();
			$("#savemileageList--tr--tbody").empty();
			$("#usemileageList--tr--thead").empty();
			$("#usemileageList--tr--tbody").empty();
			$("#expirationDatemileageList--tr--thead").empty();
			$("#expirationDatemileageList--tr--tbody").empty();
			var savehead = '';
			savehead += '<tr>';
			savehead += '<th>' + '적립 금액' + '</td>';
			savehead += '<th>' + '적립 일자' + '</td>';
			savehead += '<th>' + '유효기간' + '</td>';
			savehead += '</tr>';
			$("#savemileageList--tr--thead").append(savehead);
			let savebody = '';
			savebody += '<tr>';
			savebody += '<td colspan="3">' + '조회할 데이터가 없습니다.' + '</td>';
			savebody += '</tr>';
			$("#savemileageList--tr--tbody").append(savebody);

			var usehead = '';
			usehead += '<tr>';
			usehead += '<th>' + '사용 금액' + '</td>';
			usehead += '<th>' + '사용 일자' + '</td>';
			usehead += '<th>' + '사용처' + '</td>';
			usehead += '</tr>';
			$("#usemileageList--tr--thead").append(usehead);
			let usebody = '';
			usebody += '<tr>';
			usebody += '<td colspan="3">' + '조회할 데이터가 없습니다.' + '</td>';
			usebody += '</tr>';
			$("#usemileageList--tr--tbody").append(usebody);

			var expirationDatehead = '';
			expirationDatehead += '<tr>';
			expirationDatehead += '<th>' + '소멸 마일리지' + '</td>';
			expirationDatehead += '<th>' + '소멸 일자' + '</td>';
			expirationDatehead += '</tr>';
			$("#expirationDatemileageList--tr--thead").append(expirationDatehead);
			let expirationDatebody = '';
			expirationDatebody += '<tr>';
			expirationDatebody += '<td colspan="3">' + '조회할 데이터가 없습니다.' + '</td>';
			expirationDatebody += '</tr>';
			$("#expirationDatemileageList--tr--tbody").append(expirationDatebody);

			let chk_arr = [];
			$("input[type=checkbox]:checked").each(function() {
				let chk = $(this).val()
				chk_arr.push(chk);
			});


			if ($.inArray('isUpSearch', chk_arr) === -1) {
				$("#savemileageList--tr--thead").empty();
				console.log('savemileageList');
			}
			if ($.inArray('isUseSearch', chk_arr) === -1) {
				$("#usemileageList--tr--thead").empty();
			}
			if ($.inArray('isExpireSearch', chk_arr) === -1) {
				$("#expirationDatemileageList--tr--thead").empty();
			}
			for (i = 0; i < response.length; i++) {
				function addComma(value) {
					if (value === null) {
						return ""; // null인 경우 빈 문자열("") 반환
					}
					return value.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ",");
				}
				let startDate1 = new Date($("#sCalendar01").val());
				let endDate1 = new Date($("#sCalendar02").val());
				let saveDate = new Date(response[i].mileageDate);
				/* 적립 마일리지 조회 */
				if (response[i].saveMileage !== null && response[i].saveMileage !== 0) {
					if (chk_arr[0] == 'isUpSearch' || chk_arr[0] == 'isAllSearch') {
						if (startDate1 < saveDate && saveDate < endDate1) {
							$("#savemileageList--tr--tbody").empty();


							let body = '';
							body += '<tr>';
							body += '<td>' + addComma(response[i].saveMileage) + '</td>';
							body += '<td>' + (response[i].mileageDate).split('T')[0] + '</td>';
							body += '<td>' + (response[i].expirationDate).split('T')[0] + '</td>';
							body += '</tr>';
							$("#savemileageList--tr--tbody").append(body);
						}
					}
				}
				/* 사용 마일리지 조회 */

				let useDate1 = new Date(response[i].mileageDate);
				if (response[i].useMileage !== null && response[i].useMileage !== 'null') {
					console.log(response[i])
					if (chk_arr[0] == 'isUseSearch' || chk_arr[0] == 'isAllSearch' || chk_arr[1] == 'isUseSearch') {
						let body = '';
						if (startDate1 < useDate1 && useDate1 < endDate1) {
							$("#usemileageList--tr--tbody").empty();
							body += '<tr>';
							body += '<td>' + addComma(response[i].useMileage) + '</td>';
							body += '<td>' + (response[i].mileageDate).split('T')[0] + '</td>';
							body += '<td>' + response[i].description + '</td>';
							body += '</tr>';
							$("#usemileageList--tr--tbody").append(body);
						}
					}
				}
				/* 소멸 마일리지 조회 */
				let endDate = new Date($("#sCalendar02").val());
				let expirationDate = new Date(response[i].expirationDate);
				if (response[i].expirationDate != null) {
					if (chk_arr[0] == 'isExpireSearch' || chk_arr[0] == 'isAllSearch' || chk_arr[1] == 'isExpireSearch' || chk_arr[2] == 'isExpireSearch') {
						if (endDate >= expirationDate) {
							$("#expirationDatemileageList--tr--tbody").empty();
							let body = '';
							body += '<tr>';
							body += '<td>' + addComma(response[i].saveMileage) + '</td>';
							body += '<td>' + (response[i].expirationDate).split('T')[0] + '</td>';
							body += '</tr>';
							$("#expirationDatemileageList--tr--tbody").append(body);
						}

					}

				}
			}
		}).fail(function(error) {
			alert("서버오류");
		});
	});
});

```
</details>

<br>

### 💬 *마일리지 샵 - email SMTP*

<details>
<summary> 👉🏻 Contents  </summary>

<ul>
    <li>구매 성공하면 email SMTP로 기프티콘 이미지 전송 </li>
</ul>
</details>

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/10490911-e60a-4509-be68-eb94228ebd48"> </img></td>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/d44691a8-e0b5-4fa8-9c2b-b92ccb6c86db"> </img></td>
   </tr>
</table>

<br>


### 💬 *마일리지 샵 - 마일리지 조회 페이지*

<details>
<summary> 👉🏻 Contents  </summary>

<ul>
    <li>기간 별로 선택하여 적립 / 사용 / 소멸 마일리지 조회 </li>
    <li>구매 내역 / 취소 내역 기간 별로 마일리지 샵 구매 내역 조회 </li>
</ul>
</details>

<table border="0" >
    <tr>
        <td>    <img width="400" src="https://github.com/seoyounglee0105/green_airline_project/assets/124985978/7d815e17-29ae-49aa-b046-475a5dc30007"> </img></td>
   </tr>
</table>

<br>


## 🚀 합성 이미지


