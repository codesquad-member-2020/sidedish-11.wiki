## 의존성 도구

### CocoaPods

- Alamofire
- Toaster

## 메인 화면

: 메인반찬 (main), 국/찌개 (soup), 밑반찬(side)가 섹션별로 보여짐
![img](https://s3.ap-northeast-2.amazonaws.com/lucas-image.codesquad.kr/1581327648037storeapp-tableview.png)

* [ ] ViewController에 TableView 추가 및 frame 설정
* [ ] ViewController 관련 클래스 (ViewController, DataSource, TableViewCell) 생성
* [ ] 서버에서 Data를 받아와 Cell에 표시 (Cell에 표시할 데이터는 Table View Data Source가 관리)
* [ ] 모든 아이폰 사이즈에 대응해서 잘리는 내용이 없이 나와야 함

* 각 섹션별로 HTTP 프로토콜 GET 요청으로 서버의 API에서 메인반찬 JSON 데이터 받음
* 반찬의 종류에 따라 섹션을 구분한다(main, soup, side)
  main => `메인반찬 / 한그릇 뚝딱 메인 요리`
  soup => `국.찌개 / 김이 모락모락 국.찌개`
  side => `밑반찬 / 언제 먹어도 든든한 밑반찬`
* 모델 객체는 응답이 도착하면 섹션별로 데이터를 갱신하고 각각 Notification을 보내서 **테이블뷰의 해당 섹션만** 업데이트

### 섹션 헤더
* [ ] 섹션 헤더를 터치하면 섹션에 포함된 상품 개수를 표시한다.
* [ ] 스토리보드 ViewController에 Cell에 Section Header로 사용할 Custom Cell을 추가
  - 헤더 내부의 요소는 오토레이아웃을 적용하여 모든 기기와 상황에 대응
  - 반찬의 종류에 따라 섹션을 구분한다(main, soup, side)
    main => `메인반찬 / 한그릇 뚝딱 메인 요리`
    soup => `국.찌개 / 김이 모락모락 국.찌개`
    side => `밑반찬 / 언제 먹어도 든든한 밑반찬`

### 반찬 카드

* [ ] TableView Cell 디자인 및 TableView에 등록
  ![img](https://s3.ap-northeast-2.amazonaws.com/lucas-image.codesquad.kr/1581327369931storeapp-step1-celldesign.png)

* [ ] 메인 화면의 Table View Cell을 Content View를 기준으로 하위 뷰들에 오토레이아웃을 적용
* [ ] 다양한 기기 종류에 대응, 기기를 가로로 눕혔을 때도 문제 없도록 제약 설정
* [ ] 설명 레이블은 텍스트가 길어지면 끝에 ...을 붙여 표현
* [ ] 이벤트가 없을 경우, 이벤트는 표시 x
* [ ] 가격정보는 할인전 가격이 있으면 함께 표시. 할인이 아닐 경우, 정상 가격만 표시

### 로그인

* [ ] ViewController 관련 클래스 (ViewController, DataSource, TableViewCell) 생성
* [ ] github 로그인 - 로그인 버튼 클릭시 서버에 토큰 요청

(~서버에서 발급받은 토큰 저장~ 
~헤더에 토큰을 담아서 HTTP 요청에 보냄~)

~* 로그인 이후 사용자 정보를 저장하고 담당하는 모델 객체 구현~

### 서버 통신

* [ ] 로그인 이후 사용자 정보를 저장하고 담당하는 모델 객체 구현
* [ ] 서버의 JSON 데이터를 받아오는 모델 객체 생성

- HTTP 프로토콜 GET 요청으로 서버의 API에서 메인반찬 JSON 데이터 받음
- HTTP 프로토콜 GET 요청으로 서버의 API에서 국.찌게 JSON 데이터 받음
- HTTP 프로토콜 GET 요청으로 서버의 API에서 밑반찬 JSON 데이터 받음
- 모든 데이터를 한 꺼번에 받는 게 아니라, 각각 요청하고 구분해서 응답을 받도록 구현

* [ ] 응답으로 받은 JSON 데이터를 사용하여 테이블뷰에 표시
* [ ] 모델 객체는 응답이 도착하면 섹션별로 데이터를 갱신하고 각각 Notification을 보내서 **테이블뷰의 해당 섹션만** 업데이트
* [ ] 상세 화면에 대한 요청은 상품을 골라서 화면이 표시하기 직전에 요청해야 함

### 이미지 캐싱

* [ ] 3개의 JSON 데이터를 모두 받고 나면 JSON 데이터에 포함된 이미지 URL을 분리해서 Image 파일들을 다운로드
* [ ] 이미지 파일들을 병렬처리해서 한꺼번에 여러개를 다운로드하도록 구성한다.
* (선택1) GCD Queue 활용
* (선택2)`Download Task` 활용
* (선택3) Operation Queue 활용
* [ ] 다운로드가 완료되면 Application Support 디렉토리 중에 `Cache` 디렉토리에 URL에 있는 파일명으로 저장
* [ ] 상세 화면에 대한 요청은 상품을 골라서 화면이 표시하기 직전에 요청해야 함
* [ ] 셀을 표기할 때 이미 다운로드된 이미지가 있으면 표시. 새로운 파일이 다운로드 완료되면 해당 이미지를 테이블뷰 셀에 뒤늦게(lazy) 표시
  - 화면에 표시할 때 다운로드를 담당하는 스레드와 화면을 처리하는 스레드를 위한 GCD Queue(혹은 Operation Queue)를 구분해서 처리
  - 이미지를 다 받을때까지 화면이 하얗게 멈춰있지 않도록 구현

![](https://i.imgur.com/wCtBylh.jpg)

## 상세화면
* 상품 상세 정보를 볼 수 있고 반찬을 주문 할 수 있는 페이지

* [ ] 상세 화면에 대한 요청은 상품을 골라서 화면이 표시하기 직전에 요청해야 함
* [ ] 메뉴 리스트 Table View의 Cell을 선택하면 다음 화면으로 전환하도록 구현
* [ ] 화면 전환은 내비게이션 방식
* [ ] 필요하다면 메인 뷰 컨트롤러와 상세 화면의 컨트롤러(DetailViewController) 사이에 Delegate 프로토콜을 구현한다.
  - 상세 화면에서 결과를 전달하기 위한 Delegate 프로토콜을 정의한다
  - 프로토콜에는 주문을 완료했을 때 호출할 메소드를 정의한다
  - ViewController에는 프로토콜을 채택하고 필요 메서드를 구현한다

* [ ] 메인 뷰 컨트롤러에서 상세 화면의 컨트롤러(DetailViewController)에 필요한 모델 데이터를 전달
* [ ] 상세 화면을 표시하기 전에 네트워크 담당 모델 객체에서 데이터를 받아서 화면 정보를 채워서 표시
  - self.view 커스텀 클래스를 UIScrollView로 지정하고 하위 뷰들은 self.view.contentView 에 추가
  - ScrollView ContentSize에 대해 찾아보고, 전체 콘텐츠 높이를 계산해서 스크롤되도록 값을 지정

* [ ] 상세화면 상단 ScrollView에 이미지들은 Page 형태좌우로 페이지 형태
* 미리보기 이미지들을 좌우로 스크롤하면 상단 이미지 변경

* [ ] 상단 ScrollView 아래에는 상품의 상세 설명 표기
  * 오토레이아웃을 활용하여 모든 기기에서 정상적으로 표기될 수 있도록 구현
* [ ] 상품설명 아래부분에는 제품 상세 설명을 위한 이미지들을 세로로 이어서 붙임
* [ ] [주문하기] 버튼을 누르면 주문을 서버에 요청하며
* [ ] 주문이 완료되었다는 응답을 받으면 이전 화면으로 되돌아가도록 구현
* [ ] 만약 재고가 부족하거나 주문이 불가능한 상품인 경우는 에러 코드에 맞는 안내 화면 표시


![img](https://s3.ap-northeast-2.amazonaws.com/lucas-image.codesquad.kr/158155876987058293206-84d20680-7dff-11e9-8b41-1bf2dd55201b.gif)