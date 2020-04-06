## 데이터베이스 테이블
![bookjounal ERD](https://user-images.githubusercontent.com/35947974/78516331-18cc7700-77f4-11ea-89b2-49592daba75e.png)
## 책장에 책 추가  
**Request**  
```
POST /bookjounal/:userId
```
키 | 설명 | 필수 | 타입
---- | ---- | ----- | ----
user_id | 유저 아이디 | O | String
isbn | ISBN | O | string
title | 책 제목 | O | string
author | 작가 | O | string
cover | 책 표지 | O | string
state | 독서 상태 | O | int
grade | 별점 | X | int
startDate | 책 읽기 시작한 날짜 | X | date
endDate | 완독 날짜 | X | date

독서상태 : 1(읽음) or 2(읽는 중) or 3(읽을 책) 

## 책에 리뷰 작성
**Request** 
```
POST /bookjounal/:userId/review
```
키 | 설명 | 필수 | 타입
---- | ---- | ----- | ----
user_id | 유저 아이디 | O | string
isbn | ISBN | O | string
review | 책에 대한 리뷰 | O | string
release | 공개여부 | O | string

## 책 수정
**Request**
```
PUT /bookjounal/:userId/:isbn
```
키 | 설명 | 필수 | 타입
---- | ---- | ----- | ----
user_id | 유저 아이디 | O | string
isbn | ISBN | O | string
state | 독서 상태 | X | int
grade | 별점 | X | int
startDate | 읽기 시작한 날짜 | X | date
endDate | 완독 날짜 | X | date
review | 책에 대한 리뷰 | X | string
release | 공개여부 | X | string

## 책장의 책 삭제
**Request**
```
DELETE /bookjounal/:userId/:isbn
```
키 | 설명 | 필수 | 타입
---- | ---- | ----- | ----
user_id | 유저 아이디 | O | string
isbn | ISBN | O | string

## 책의 리뷰 삭제
**Request**
```
DELETE /bookjounal/:userId/review
```
키 | 설명 | 필수 | 타입
---- | ---- | ----- | ----
user_id | 유저 아이디 | O | string
isbn | ISBN | O | string

## 책장 보기 / 책장에서 책 검색 / 책 상세 보기
**Request**
```
GET /:userId
```
키 | 설명 | 필수 | 타입
---- | ---- | ----- | ----
user_id | 유저 아이디 | O | string
isbn | ISBN | O | string

**Response**
키 | 설명 | 타입
---- | ---- | ----
title | 책 제목 | string
author | 작가 | string
cover | 책 표지 | string
grade | 별점 | int
startDate | 읽기 시작한 날짜 | date
endDate | 완독 날짜 | date
review | 책에 대한 리뷰 | string
release | 공개여부 | string
reg_date | 리뷰 작성일 | date
