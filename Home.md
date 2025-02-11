📌 Base URI : http://localhost:8080
-----------------------------

[](#-base-uri--com)

[API명세서 예시](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/API-%EB%AA%85%EC%84%B8%EC%84%9C-%EC%98%88%EC%8B%9C)

### 인증
[](#all)
* 구매자
  * [회원가입](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B5%AC%EB%A7%A4%EC%9E%90-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
  * [로그인](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B5%AC%EB%A7%A4%EC%9E%90-%EB%A1%9C%EA%B7%B8%EC%9D%B8)
* 판매자
  * [회원가입](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%ED%8C%90%EB%A7%A4%EC%9E%90-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
  * [로그인](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%ED%8C%90%EB%A7%A4%EC%9E%90-%EB%A1%9C%EA%B7%B8%EC%9D%B8)
* [사용자 타입 확인](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%83%80%EC%9E%85-%ED%99%95%EC%9D%B8)
* [로그아웃](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EB%A1%9C%EA%B7%B8%EC%95%84%EC%9B%83)

* * *

### Customers

[](#customers)

* **GET**
    
    * [구매자 정보](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B5%AC%EB%A7%A4%EC%9E%90-%EC%A0%95%EB%B3%B4)
    
* **PUT**
    
    * [구매자 정보 수정](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B5%AC%EB%A7%A4%EC%9E%90-%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95)

* * *

### Sellers

[](#sellers)

* **GET**
    
    * [판매자 정보](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%ED%8C%90%EB%A7%A4%EC%9E%90-%EC%A0%95%EB%B3%B4)

* **PUT**
    
    * [판매자 정보 수정](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%ED%8C%90%EB%A7%A4%EC%9E%90-%EC%A0%95%EB%B3%B4%EC%88%98%EC%A0%95)

* * *

### Estimation

[](#estimation)

* **GET**
    
    * [견적 다건 조회](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EB%8B%A4%EA%B1%B4-%EC%A1%B0%ED%9A%8C)
    * [견적 1건 조회](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EB%8B%A8%EA%B1%B4%EC%A1%B0%ED%9A%8C)
    * [견적 댓글 조회](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EB%8C%93%EA%B8%80-%EC%A1%B0%ED%9A%8C)
* **POST**
    
    * [견적 생성](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EC%83%9D%EC%84%B1)
    * [견적 댓글 작성](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EB%8C%93%EA%B8%80-%EC%9E%91%EC%84%B1)
* **PUT**
    
    * [견적 수정](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EC%88%98%EC%A0%95)
    * [견적 댓글 수정](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EB%8C%93%EA%B8%80-%EC%88%98%EC%A0%95)
* **DELETE**
    
    * [견적 삭제](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EC%82%AD%EC%A0%9C)
    * [견적 댓글 삭제](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EB%8C%93%EA%B8%80-%EC%82%AD%EC%A0%9C)

* * *

### Admin

[](#admin)

* **GET**
    
    * [카테고리 다건 조회](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%8B%A4%EA%B1%B4-%EC%A1%B0%ED%9A%8C)
    * [부품 다건 조회](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EB%B6%80%ED%92%88-%EB%8B%A4%EA%B1%B4-%EC%A1%B0%ED%9A%8C)
    * [카테고리별 부품 조회](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%EB%B3%84-%EB%B6%80%ED%92%88-%EC%A1%B0%ED%9A%8C)
* **POST**
    
    * [카테고리 생성](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EC%83%9D%EC%84%B1)
    * [부품 생성](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EB%B6%80%ED%92%88-%EC%83%9D%EC%84%B1)
* **PUT**
    
    * [카테고리 수정](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EC%88%98%EC%A0%95)
    * [부품 수정](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EB%B6%80%ED%92%88-%EC%88%98%EC%A0%95)
* **DELETE**
    
    * [카테고리 삭제](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EC%82%AD%EC%A0%9C)
    * [부품 삭제](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EB%B6%80%ED%92%88-%EC%82%AD%EC%A0%9C)

* * *

### EstimateRequests

[](#estimateRequests)

* **GET**
    
    * [견적요청조회](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EC%9A%94%EC%B2%AD-%EC%A1%B0%ED%9A%8C)

* **POST**
    * [견적요청생성](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EC%9A%94%EC%B2%AD-%EC%83%9D%EC%84%B1)
    
* **PUT**
    
    * [견적요청수정](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EC%9A%94%EC%B2%AD-%EC%88%98%EC%A0%95)
    
* **DELETE**
    
    * [견적요청삭제](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EA%B2%AC%EC%A0%81-%EC%9A%94%EC%B2%AD-%EC%82%AD%EC%A0%9C)

* * *

### 사업자상태조회

* **POST**
    * [사업자 상태 조회](https://github.com/prgrms-be-devcourse/NBE3-4-2-Team03/wiki/%EC%82%AC%EC%97%85%EC%9E%90%EB%93%B1%EB%A1%9D-%EC%83%81%ED%83%9C%EC%A1%B0%ED%9A%8C)