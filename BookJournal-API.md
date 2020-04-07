## 목록
설명 | 경로
---- | ---- 
책 추가 | POST /bookjournals/:id
책 수정 | PUT /bookjournals/:id/books/:isbn
책 삭제 | DELETE /bookjournals/:id/books/:isbn
책 보기 | GET /bookjournals/:id/books/:isbn
메모 추가 | POST /bookjournals/:id/memos/:isbn
메모 수정 | PUT /bookjournals/:id/memos/:isbn
메모 삭제 | DELETE /bookjournals/:id/memos/:isbn
메모 보기 | GET /bookjournals/:id/memos/:isbn

## 책 추가  
**Request**  
```
POST /bookjournals/:id
```
키 | 설명 | 타입 | 필수
---- | ---- | ----- | ----
isbn | ISBN | string | O
title | 책 제목 | string | O
author | 책 저자 | string | O
cover | 책 표지 |string | O
state | 독서 상태 | int | O
grade | 별점 | int | X
start_date | 읽기 시작한 날짜 | date | X
end_date | 완독 날짜 |date | X

독서상태 : 1(읽음) or 2(읽는 중) or 3(읽을 책) 

## 책 수정
**Request**
```
PUT /bookjournals/:id/books/:isbn
```
키 | 설명 | 타입 | 필수
---- | ---- | ----- | ----
state | 독서 상태 | int | X
grade | 별점 | int | X
start_date | 읽기 시작한 날짜 | date | X
end_date | 완독 날짜 |date | X

## 책 삭제
**Request**
```
DELETE /bookjournals/:id/books/:isbn
```

## 책 검색 / 리스트 보기
**Request**
```
GET /bookjournals/:id/books/:isbn
```
**Response**
키 | 설명 | 타입
---- | ---- | ----
title | 책 제목 | string
author | 책 저자 | string
cover | 책 표지 |string
state | 독서 상태 | int
grade | 별점 | int
start_date | 읽기 시작한 날짜 | date
end_date | 완독 날짜 |date

## 메모 추가
**Request** 
```
POST /bookjournals/:id/memos/:isbn
```
키 | 설명 | 타입 | 필수
---- | ---- | ----- | ----
memo | 책 메모|string | O
release | 공개여부 | int | O
reg_date | 메모 등록일 | date | O

## 메모 수정
**Request**
```
PUT /bookjournals/:id/memos/:isbn
```
키 | 설명 | 타입 | 필수
---- | ---- | ----- | ----
memo | 책 메모|string | O
release | 공개여부 | int | O
reg_date | 메모 등록일 | date | O

## 메모 삭제
**Request**
```
DELETE /bookjournals/:id/memos/:isbn
```

## 메모 보기 / 메모 검색
**Request**
```
GET /bookjournals/:id/memos/:isbn
```
**Response**
키 | 설명 | 타입
---- | ---- | ----
title | 책 제목 | string
author | 책 저자 | string
cover | 책 표지 |string
memo | 책 메모|string
release | 공개여부 | int
reg_date | 메모 등록일 | date