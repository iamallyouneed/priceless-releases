# 프라이스리스

같은 상품을 여러 쇼핑몰에서 살 때 배송비까지 합쳐 얼마를 내는지 비교하는 Android 앱입니다.

**[Android 데모 설치 파일 받기](https://github.com/iamallyouneed/priceless-releases/releases/download/v0.2.0-demo/PRICELESS-0.2.0-demo.apk)** · [릴리스 정보](https://github.com/iamallyouneed/priceless-releases/releases/tag/v0.2.0-demo) · [SHA-256](https://github.com/iamallyouneed/priceless-releases/releases/download/v0.2.0-demo/PRICELESS-0.2.0-demo.apk.sha256)

Android 8.0 이상 · 0.2.0 데모 · 약 44 MiB · 로그인 없이 이용

<img src="screens/products.png" width="250" alt="규격별로 배송비를 포함한 최저가를 보여주는 목록"> <img src="screens/compare.png" width="250" alt="같은 상품을 판매하는 다섯 쇼핑몰의 가격 순위"> <img src="screens/price.png" width="250" alt="상품가와 배송비를 펼쳐 본 가격 내역">

## 처음 사용하기

1. Android 기기에서 APK를 다운로드하고 파일을 열어 설치하세요. 이 데모는 GitHub Releases에서 직접 배포합니다.
2. **둘러보기 → 가격 모아보기**를 누르면 하리오 V60 종이 필터 100매 4규격의 판매처별 가격을 조회합니다.
3. 원하는 상품을 고른 뒤 가격을 누르면 상품가와 배송비가 펼쳐집니다. 각 쇼핑몰 상품 페이지에서 최신 조건을 확인하세요.
4. 개인 할인까지 비교하려면 **내 비교**에 같은 상품과 수량의 주문서 금액을 담으세요. 주문서의 결제 요약 부분만 잘라서 올리면 기기에서 금액을 읽습니다. 저장 전에 금액을 확인해 주세요.

## 가격과 개인정보

- 실제 상품은 일반 지역에 한 팩만 주문하는 비회원 기준입니다. 카드·개인 쿠폰·제주 및 도서 추가비는 제외됩니다. 화면의 가격은 촬영 시점의 예이며 주문서와 다를 수 있습니다. 품절이나 조건이 불확실한 경우 순위에서 제외합니다.
- 가격 조회에는 인터넷이 필요합니다. 등록된 쇼핑몰 6곳의 공개 상품 페이지에 연결하며 해당 판매처에 IP 주소 등 일반적인 접속 정보가 전달됩니다. 최근 가격은 최대 10분간 재사용합니다.
- 주문서 원본은 앱에서 따로 저장하지 않습니다. 한국어 인식은 기기 내 ML Kit로 수행하며 [SDK 데이터 처리 안내](https://developers.google.com/ml-kit/terms)를 참고하세요. 쇼핑몰 요청에 주문서 내용이나 내 비교 기록을 넣지 않습니다. 저장한 기록은 **내 비교**에서 삭제할 수 있습니다.
- 예시 상품은 수량과 배송지에 따른 금액 변화를 체험하는 가상 데이터입니다. 앱에서 주문이나 결제를 진행하지 않습니다.
