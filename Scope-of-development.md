### 스터디 그룹원별 개발 영역입니다.

#### 손다연 (dadole@naver.com)
User Management
* backoffice
 - 사용자 등록/수정/삭제
 - 고객 및 직원 리스트 출력 및 승인 관리

* front
 - 로그인 시 프로필 출력
 - 사장 로그인 시 관리 페이지로 이동 / 고객 및 직원은 메인 페이지

#### 한좌민 (jwaminhan@gmail.com)
Product Management
* (backoffice) 메뉴 등록/수정/삭제/활성화여부 기능 구현
* (front) 신메뉴, 음료메뉴, 디저트메뉴 로 분류해서 게시물 보여주기
* (front) 신메뉴의 게시물은 레이아웃을 다르게 보여주기(크게)

#### 신혜정 (rrrshin261@naver.com)
Booking Management
* 커피숍 자리 예약 등록/수정/삭제
* front 예약 등록/조회
  - Jquery DatePicker로 예약원하는 날짜를 먼저 넘겨서 예약날짜까지 Insert먼저 처리(예약 요청중 상태, 칼럼 예약상태값 만듬) 처리후 
 Index로 돌아와서 작성로직 대신에 리스트를 보여줌, 리스트에 글쓰기 버튼을 통해 숨겨져있던 Insert 페이지가 show로직으로 보임(예약의 상태(예약중,예약완료)를 볼 수 있다.)

* backoffice 처리 
  - Admin이 관리 페이지에서 예약자의 전체 리스트를 볼 수 있고, 체크박스를 통해 선택한 후 승인을 누를 시에 칼럼의 상태값을 바꾸게 만든다.(예약완료처리됨)

* front calendar 적용
  - 위의 로직 처리후에 왼쪽에 적절한 Jquery 플러그인을 사용하여 캘랜더를 통해 전체 예약자의 리스트를 달력으로 볼 수 있으며, 날짜를 선택시에 해당 선택 날짜가 선택이 되며(선택시 컬러체인지) 작성후, 다시 Index로 돌아오되(#contact) 달력에 입력한 결과가 신청중의 상태로 반영된다.

#### 선영석 (david99.sun@gmail.com)
Event Management
* 행사/공지 등록/수정/삭제
* 행사/공지 결과 화면 front에 나타내기
* 현재 display 될 공지 선택하기
* 팝업 공지 관리 기능
* - 공지 스케줄링 기능