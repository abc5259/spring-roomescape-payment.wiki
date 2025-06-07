# 공통사항 

## Response body 형식 

### 성공 응답 (http 상태코드 200번대)
- 정해진 형식없이 데이터를 바로 노출 
- 키값은 camelcase로 통일
 ```json
{
  "id": 1,
  "startAt": "11:00"
}
```

### 실패 응답 (http 상태코드 400번대, 500번대)
- message 필드에 실패에 대한 이유를 명시 
 ```json
{
  "message": "잘못된 형식의 요청입니다."
}
```

### 인증이 필요한 API에서 인증 실패시 
`요청 cookie가 없거나, 요청 cookie에 token 키캆이 존재하지 않는 경우`
- 실패(400)
```json
{
  "message": "쿠키가 존재하지 않습니다."
}
```

`token은 있지만 유효기간이 지났거나, 잘못된 형식의 token인 경우` 
- 실패(401)
```json
{
  "message": "token이 유효하지 않습니다."
}
```

`권한이 없는 경우` 
- 실패(401)
- 응답 형식이 따로 없습니다.

### 공통 예외 처리 
- API 명세와 관련없는 공통된 사항들을 정의합니다. 

`요청 parameter가 올바르지 않은 경우(400)`
- Request 명세에서 `required가 true`인 필드(request body나 request param)를 넣지 않은 경우입니다.
- 아래와 같은 형태로 400 응답으로 내려줍니다
```json
{
    "message": "name, email의 값이 잘못된 형식입니다."
}
```

`요청 parameter의 타입이 올바르지 않는 경우(400)`
- Reuqest 명세의 type 필드와 다른 타입인 경우입니다. 
- 예를들어 String값에 Number타입의 값을 보낸 경우입니다.
- 아래와 같은 형태로 400 응답으로 내려줍니다.
```json
{
    "message": "잘못된 형식의 요청입니다."
}
```

`서버에서 예상치 못한 예외가 발생하는 경우(500)`
```json
"서버에서 예기치 못한 예외가 발생하였습니다."
```

## 인증 관련 API 

### 회원가입 
- `인증이 필요하지 않습니다.`
- 회원가입을 합니다. 

#### URL 
- `POST /members`
#### Request Body
|param|type|required|description|
|------|---|---|-----|
|email|string|true|이메일|
|password|string|true|비밀번호|
|name|string|true|서비스에서 사용할 이름|

Request 예시
```json
{
  "email": "user@example.com",
  "password": "pass1",
  "name": "서프"
}
```
Response 예시
- 성공 (201)
  - 따로 응답 body는 없습니다. 

실패 케이스 
- `중복된 이메일이 존재하는 경우(409)`
```json
{
  "message": "이미 계정이 존재하는 이메일입니다."
}
```

---

### 로그인 
- `인증이 필요하지 않습니다.`
- 회원가입을 한 유저는 로그인을 할 수 있습니다. 

#### URL 
- `POST /login`

#### Request Body
|param|type|required|description|
|------|---|---|-----|
|email|string|true|이메일|
|password|string|true|비밀번호|

Request 예시
```json
{
  "email": "user@example.com",
  "password": "pass1",
}
```
Response 예시
- 성공 (200)
- 응답 쿠키에 인증에 사용할 token을 세팅해줍니다. 
```text
Set-Cookie: token=eyJhbGciOiJIUzI1NiJ9.eyJyb2xlIjoiTUVNQkVSIiwibmFtZSI6IkFsaWNlIiwic3ViIjoidXNlcjFAZXhhbXBsZS5jb20iLCJpYXQiOjE3NDkyNjQ0NzEsImV4cCI6MTc0OTI2ODA3MX0.P3s5-a-8Ld78NijgKwRlwxS_8yQ2-qFUaZ7jG7ThfHM
```

실패 케이스 
- `이메일이 존재하지 않는 경우(400)`
```json
{
  "message": "존재하지 않는 이메일입니다."
}
```

- `비밀번호가 맞지 않는 경우(400)`
```json
{
  "message": "잘못된 비밀번호입니다."
}
```

---

### 내 정보 확인 
- `로그인이 필요합니다.`
- 로그인한 사용자의 정보를 알 수 있습니다. 

#### URL 
- `GET /login/check`

Response 예시
- 성공 (200)
```json
{ 
  "name": "서프"
}
```

---

### 로그아웃
- `로그인이 필요합니다.`
- 로그아웃합니다. 

#### URL 
- `POST /logout`

Response 예시
- 성공 (200)
- 인증에 사용한 쿠키정보를 지웁니다.

---

## Member API 

### 모든 사용자 조회 
- `인증이 필요하지 않습니다.`
- 모든 사용자를 조회합니다. 

#### URL 
- `GET /members`

Response 예시
- 성공 (200)
```json
{
  [
    {"id": 1, "name": "서프"},
    {"id": 2, "name": "메이"}
  ]
}
```

## Theme API 

### 테마 생성
- `인증이 필요하지 않습니다.`
- 모든 사용자를 조회합니다. 

#### URL 
- `POST /themes`

#### Request Body
|param|type|required|description|
|------|---|---|-----|
|name|string|true|테마 이름|
|description|string|true|테마 설명|
|thumbnail|string|true|테마 이미지 URL|

Request 예시
```json
{
  "name": "어둠의 제군들",
  "description": "스릴만점 테마입니다.",
  "thumbnail": "https://i.namu.wiki/i/zfRtOmLQlnowdqQsfQPPFtjIuZcXI0sXsCYCypGmAGlg4L89S5q7s38sMYwYLdHkV6tYgDwKDIk38StNo_TdaovVMbYKJz46DL3yMjR3VglSFodoABoZQ2VG83vNOMuHuwmsrPlmz6KOot8MbLsNjQ.webp"
}
```

Response 예시
- 성공 (201)
- Location 헤더를 줍니다.
```text
HTTP/1.1 201 Created
Location: /themes/1
```
```json
{
  "id": 1,
  "name": "어둠의 제군들",
  "description": "스릴만점 테마입니다.",
  "thumbnail": "https://i.namu.wiki/i/zfRtOmLQlnowdqQsfQPPFtjIuZcXI0sXsCYCypGmAGlg4L89S5q7s38sMYwYLdHkV6tYgDwKDIk38StNo_TdaovVMbYKJz46DL3yMjR3VglSFodoABoZQ2VG83vNOMuHuwmsrPlmz6KOot8MbLsNjQ.webp"
}
```
---

### 모든 테마 조회
- `인증이 필요하지 않습니다.`
- 만들어진 모든 테마를 조회합니다. 

#### URL 
- `GET /themes`

Response 예시
- 성공 (200)
```json
{
  [
    {
      "id": 1,
      "name": "어둠의 제군들",
      "description": "스릴만점 테마입니다.",
      "thumbnail": "https://i.namu.wiki/i/zfRtOmLQlnowdqQsfQPPFtjIuZcXI0sXsCYCypGmAGlg4L89S5q7s38sMYwYLdHkV6tYgDwKDIk38StNo_TdaovVMbYKJz46DL3yMjR3VglSFodoABoZQ2VG83vNOMuHuwmsrPlmz6KOot8MbLsNjQ.webp"
    },
    {
      "id": 2,
      "name": "어둠의 제군들2",
      "description": "스릴만점 테마입니다.",
      "thumbnail": "https://i.namu.wiki/i/zfRtOmLQlnowdqQsfQPPFtjIuZcXI0sXsCYCypGmAGlg4L89S5q7s38sMYwYLdHkV6tYgDwKDIk38StNo_TdaovVMbYKJz46DL3yMjR3VglSFodoABoZQ2VG83vNOMuHuwmsrPlmz6KOot8MbLsNjQ.webp"
    }
  ]
}
```

---

### 인기 테마 조회
- `인증이 필요하지 않습니다.`
- 최근 일주일간 예약이 많은 테마를 요청한 size만큼 순서대로 보여줍니다.

#### URL 
- `GET /themes/ranking?size={size}`

#### Request Param
|param|type|required|description|
|------|---|---|-----|
|size|number|false|응답받기 원하는 테마의 갯수입니다. size를 명시하지 않을경우 기본적으로 10개의 테마를 불러옵니다.|

Response 예시
- 성공 (200)
```json
{
  [
    {
      "id": 1,
      "name": "어둠의 제군들",
      "description": "스릴만점 테마입니다.",
      "thumbnail": "https://i.namu.wiki/i/zfRtOmLQlnowdqQsfQPPFtjIuZcXI0sXsCYCypGmAGlg4L89S5q7s38sMYwYLdHkV6tYgDwKDIk38StNo_TdaovVMbYKJz46DL3yMjR3VglSFodoABoZQ2VG83vNOMuHuwmsrPlmz6KOot8MbLsNjQ.webp"
    },
    {
      "id": 2,
      "name": "어둠의 제군들2",
      "description": "스릴만점 테마입니다.",
      "thumbnail": "https://i.namu.wiki/i/zfRtOmLQlnowdqQsfQPPFtjIuZcXI0sXsCYCypGmAGlg4L89S5q7s38sMYwYLdHkV6tYgDwKDIk38StNo_TdaovVMbYKJz46DL3yMjR3VglSFodoABoZQ2VG83vNOMuHuwmsrPlmz6KOot8MbLsNjQ.webp"
    },
    ...
  ]
}
```

--- 

### 테마 삭제
- `인증이 필요하지 않습니다.`
- 테마를 삭제합니다.

#### URL 
- `DELETE /themes/{themeId}`

#### Request Pathvariable
|param|type|required|description|
|------|---|---|-----|
|themeId|number|true|삭제하기 원하는 테마 id|

Response 예시
- 성공 (204)
- 따로 응답 body는 없습니다. 

#### 실패 케이스 
- `스케줄에 사용중인 테마인 경우`(400)
```json
{
  "message": "사용중인 테마입니다."
}
```

---

## 예약 시간 API

### 예약 시간 생성
- `인증이 필요하지 않습니다.`
- 예약 시간을 생성합니다.

#### URL 
- `POST /times`

#### Request Body
|param|type|required|description|
|------|---|---|-----|
|startAt|string|true|생성하기 원하는 예약 시간입니다. HH:mm 형식으로 요청해주세요.|

Request 예시
```json
{
  "startAt": "12:00"
}
```

Response 예시
- 성공 (201)
```json
{
  "id": 1, 
  "startAt": "12:00"
}
```

---

### 예약 시간 전체 조회
- `인증이 필요하지 않습니다.`
- 예약 시간 모두 조회합니다.

#### URL 
- `GET /times`

Response 예시
- 성공 (200)
```json
{
  [
    {"id": 1, "startAt": "11:00"},
    {"id": 2, "startAt": "12:00"},
  ]
}
```

---

### 예약 가능 시간 조회
- `인증이 필요하지 않습니다.`
- 특정 날짜의 테마에 대해 예약 가능한 시간을 모두 조회합니다. 

#### URL 
- `GET /times/available-time?themeId={themeId}&date={date}`

#### Request Parameter
|param|type|required|description|
|------|---|---|-----|
|themeId|number|true|테마 id|
|date|string|true|날짜 yyyy-MM-dd 형식으로 요청해주세요.|

Response 예시
- 성공 (200)
```json
{
  [
    {"id": 1, "startAt": "11:00"},
    {"id": 2, "startAt": "12:00"},
  ]
}
```

---

### 예약 시간 삭제
- `인증이 필요하지 않습니다.`
- 예약 시간을 삭제합니다.

#### URL 
- `DELETE /times/{timeId}`

#### Request Pathvariable
|param|type|required|description|
|------|---|---|-----|
|timeId|number|true|삭제하기 원하는 예약 시간 id|

Response 예시
- 성공 (204)
- 따로 응답 body는 없습니다. 

#### 실패 케이스 
- `스케줄에 사용중인 예약 시간인 경우`(400)
```json
{
  "message": "예약시간이 사용중입니다."
}
```
- `존재하지 않는 예약 시간 id인 경우`(404)
```json
{
  "message": "예약시간이 존재하지 않습니다."
}
```

---

## 스케줄 API

### 스케줄 생성
- `인증이 필요하지 않습니다.`
- 예약이 가능한 스케줄을 생성합니다.

#### URL 
- `POST /schedules`

#### Request Body
|param|type|required|description|
|------|---|---|-----|
|date|string|true|스케줄 날짜입니다. yyyy-MM-dd 형식으로 요청해주세요.|
|reservationTimeId|number|true|예약 시간 id입니다.|
|themeId|string|true|테마 id입니다.|

Request 예시
```json
{
  "date": "2025-06-07",
  "reservationTimeId": 1,
  "themeId" : 1
}
```

Response 예시
- 성공 (201)
```json
{
  "id": 1,
  "date": "2025-06-07",
  "reservationTimeId": 1,
  "themeId" : 1
}
```

#### 실패 케이스
- `존재하지 않는 예약 시간 id인 경우(404)`
```json
{
  "message": "예약시간이 존재하지 않습니다."
}
```
- `존재하지 않는 테마 id인 경우(404)`
```json
{
  "message": "존재하지 않는 테마입니다."
}
```
- `이미 존재하는 스케줄인 경우(409)`
```json
{
  "message": "이미 존재하는 스케줄입니다."
}
```

---

## 예약 주문 API 

### 예약 주문을 생성합니다.
- `로그인이 필요합니다.`
- 예약에 대한 주문을 생성합니다.

#### URL 
- `POST /orders`

#### Request Body
|param|type|required|description|
|------|---|---|-----|
|id|string|true|생성할 예약 주문 id|
|amount|number|true|주문에 대한 금액|
|date|number|true|예약하기 원하는 날짜 yyyy-MM-dd 형식으로 요청해주세요.|
|timeId|number|true|예약하기 원하는 시간에 대한 id|
|themeId|number|true|예약하기 원하는 테마에 대한 id|

Request 예시
```json
{
  "id": "SURFMAY_ANJFJQHQSZX"
  "amount": 1000,
  "date": "2025-06-07",
  "timeId": 1,
  "themeId" : 1
}
```

Response 예시
- 성공 (201)
- 응답 body는 따로 없습니다.

#### 실패 케이스
- `요청한 날짜, 테마, 시간에 대한 스케줄이 존재하지 않는 경우(400)`
```json
{
  "message": "스케줄이 존재하지 않습니다."
}
```
- `요청한 amount와 스케줄의 가격이 다를경우(400)`
```json
{
  "message": "주문 금액이 스케줄의 가격과 다릅니다."
}
```

---

## 예약 API 

### 예약을 생성합니다.
- `로그인이 필요합니다.`
- 예약을 생성합니다. 결제 

#### URL 
- `POST /reservations`

#### Request Body
|param|type|required|description|
|------|---|---|-----|
|orderId|string|true|예약 주문 id|
|amount|number|true|주문에 대한 금액|
|date|number|true|예약하기 원하는 날짜 yyyy-MM-dd 형식으로 요청해주세요.|
|timeId|number|true|예약하기 원하는 시간에 대한 id|
|themeId|number|true|예약하기 원하는 테마에 대한 id|
|paymentKey|string|true|결제의 키 값입니다. toss 위젯을 띄우고 결제 수단 인증 성공시 받아오는 paymentKey값을 넣어주세요|

Request 예시
```json
{
  "orderId": "SURFMAY_ANJFJQHQSZX"
  "amount": 1000,
  "date": "2025-06-07",
  "timeId": 1,
  "themeId" : 1,
  "paymentKey": "dwjlisvjidsjflajldjwakldjas..."
}
```

Response 예시
- 성공 (201)
- 응답 body는 따로 없습니다.

#### 실패 케이스
- `요청한 날짜, 테마, 시간에 대한 스케줄이 존재하지 않는 경우(400)`
```json
{
  "message": "스케줄이 존재하지 않습니다."
}
```
- `요청한 주문 id가 없을 경우(404)`
```json
{
  "message": "주문이 존재하지 않습니다."
}
```
- `과거 날짜로 예약을 생성하기 원하는 경우(400)`
```json
{
  "message": "과거 날짜로 예약할 수 없습니다."
}
```
- `이미 해당 스케줄에 예약이 존재하는 경우(409)`
```json
{
  "message": "이미 존재하는 예약입니다."
}
```
- `여러 가지 이유로 결제 승인에 실패한 경우(400)`
```json
{
  "message": "결제 승인 실패: ${실패이유}"
}
```

---

### 예약 전체 조회
- `인증이 필요없습니다.`
- 생성된 예약을 전체 조회합니다.

#### URL 
- `GET /reservations`

Response 예시
- 성공 (200)
```json
{
  [
    {
      "id": 1, 
      "schedule": {
         "id": 1,
         "date": "2025-06-07",
         "time": {
           "id": 1,
           "startAt": "11:00" 
         },
         "theme": {
           "id": 1,
           "name": "어둠의 제군들",
           "description": "흥미진진 테마입니다.",
           "thumbnail": "https://i.namu.wiki/i/zfRtOmLQlnowdqQsfQPPFtjIuZcXI0sXsCYCypGmAGlg4L89S5q7s38sMYwYLdHkV6tYgDwKDIk38StNo_TdaovVMbYKJz46DL3yMjR3VglSFodoABoZQ2VG83vNOMuHuwmsrPlmz6KOot8MbLsNjQ.webp"
         }
       },
       "member": {
         "id": 1,
         "name": "서프"
       }
    },
    ...
  ]
}
```

---

### 예약 삭제
- `인증이 필요없습니다.`
- 생성된 예약을 삭제합니다.

#### URL
- `POST /reservations/{reservationId}`

#### Request Pathvariable
|param|type|required|description|
|------|---|---|-----|
|reservationId|number|true|삭제할 예약 id|

Response 예시
- 성공 (204)
- 응답 body는 따로 없습니다.

#### 실패 케이스
- `삭제할 예약 id가 존재하지 않는 경우`
```json
{
  "message": "예약이 존재하지 않습니다."
}
```

---

### 내 예약 조회 API 
- `로그인이 필요합니다.`
- 사용자가 예약한 예약 목록과 예약 대기 목록을 모두 조회합니다.

#### URL
- `GET /bookings`

Response 예시
- 성공 (200)
```json
{
  [
    {
      "id": 1,
      "schedule": {
         "id": 1,
         "date": "2025-06-07",
         "time": {
           "id": 1,
           "startAt": "11:00" 
         },
         "theme": {
           "id": 1,
           "name": "어둠의 제군들",
           "description": "흥미진진 테마입니다.",
           "thumbnail": "https://i.namu.wiki/i/zfRtOmLQlnowdqQsfQPPFtjIuZcXI0sXsCYCypGmAGlg4L89S5q7s38sMYwYLdHkV6tYgDwKDIk38StNo_TdaovVMbYKJz46DL3yMjR3VglSFodoABoZQ2VG83vNOMuHuwmsrPlmz6KOot8MbLsNjQ.webp"
         }
       },
       "status": "예약",
       "paymentKey": "sdgliearawilhdl",
       "amount": 1000
    }

  ]
}
```

---

## 예약 대기 API 

### 예약 대기를 생성합니다.
- `로그인이 필요합니다.`
- 스케줄에 대한 예약 대기를 합니다.

#### URL 
- `POST /waitings`

#### Request Body
|param|type|required|description|
|------|---|---|-----|
|date|number|true|예약하기 원하는 날짜 yyyy-MM-dd 형식으로 요청해주세요.|
|timeId|number|true|예약하기 원하는 시간에 대한 id|
|themeId|number|true|예약하기 원하는 테마에 대한 id|

Request 예시
```json
{
  "date": "2025-06-07",
  "timeId": 1,
  "themeId" : 1
}
```

Response 예시
- 성공 (201)
```json
{
  "id": 1,
  "schedule": {
    "id": 1,
    "date": "2025-06-07",
    "time": {
      "id": 1,
      "startAt": "11:00" 
    },
    "theme": {
      "id": 1,
      "name": "어둠의 제군들",
      "description": "흥미진진 테마입니다.",
      "thumbnail": "https://i.namu.wiki/i/zfRtOmLQlnowdqQsfQPPFtjIuZcXI0sXsCYCypGmAGlg4L89S5q7s38sMYwYLdHkV6tYgDwKDIk38StNo_TdaovVMbYKJz46DL3yMjR3VglSFodoABoZQ2VG83vNOMuHuwmsrPlmz6KOot8MbLsNjQ.webp"
     }
  },
  "member": {
    "id": 1,
    "name": "서프"
  },
  "createdAt": "2025-06-09T11:30"
}
```

#### 실패 케이스
- `요청한 날짜, 테마, 시간에 대한 스케줄이 존재하지 않는 경우(400)`
```json
{
  "message": "스케줄이 존재하지 않습니다."
}
```
- `예약이 존재하지 않는데 예약 대기를 하는 경우(400)`
```json
{
  "message": "스케줄에 대한 예약이 존재하지 않습니다."
}
```

---

### 예약 대기 삭제
- `인증이 필요합니다.`
- 생성된 예약 대기를 삭제합니다.

#### URL
- `POST /waitings/{waitingId}`

#### Request Pathvariable
|param|type|required|description|
|------|---|---|-----|
|waitingId|number|true|삭제할 예약 대기 id|

Response 예시
- 성공 (204)
- 응답 body는 따로 없습니다.

