# Edison API

## Functions
| URL | Method | Description | Note |
| :--- | :---: | :-------------: | :--- | 
| [`/auth`](#auth) | `POST` | 로그인 | Form: `username`, `password` |
| [`/ticket/new`](#ticketnew) | `POST` | 새로운 티켓을 발급받음 | HEADER: `ticket/expire`, `ticket/token` |
| [`/place/notice`](#placenotice) | `POST` | 위치 알림 | HEADER: `ticket/expire`, `ticket/token` , FIELD: `region`, `name` | 

## Function usages

### `/auth`
##### Request
| Param | Description | Example |
| :---- | :---------: | :-----: |
| username | DIMIGOIN 아이디 | admin |
| password | DIMIGOIN 비밀번호 | password

##### Response
###### Success
```json
{
  "response_code" : 200,
  "message" : "Success",
  "user_data" : {
    "name" : "최지훈",
    "grade" : 1,
    "clazz" : 1,
    "number" : 1
  },
  "ticket" : {
    "expires" : "2017-01-01 00:00:00",
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
  }
}
```

###### Failure :: Authentication Error
```json
{
  "response_code" : 401,
  "message" : "fail",
  "user_data" : null,
  "ticket" : null
}
```

### `/ticket/new`
##### Request
| Param | Description | Example | Location |
| :---- | :---------: | :-----: | :------: |
| ticket/expires | 티켓 만료 일자 | 2017-01-01 00:00:00 | Header |
| ticket/token | 티켓 토큰 | `eyJhbGciOiJIUzI1NiIsIn...` | Header |

##### Response
###### Success
```json
{
  "response_code" : 200,
  "ticket" : {
    "expires" : "2017-01-01 00:00:00",
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
  }
}
```
###### Failure :: Token doesn't expires
```json
{
  "response_code" : 403,
  "ticket" : null
}
```

### /place/notice
##### Request
| Param | Description | Example | Location |
| :---- | :---------: | :-----: | :------: |
| ticket/expires | 티켓 만료 일자 | 2017-01-01 00:00:00 | Header |
| ticket/token | 티켓 토큰 | `eyJhbGciOiJIUzI1NiIsIn...` | Header |
| region_id | 위치 고유코드 | 1 | Body |
| name | 위치 이름 | "EB실" | Body |

##### Response
###### Success
```json
{
  "response_code" : 401,
  "message" : "Success"
}
```

###### Failure :: Expired token
```json
{
  "response_code" : 401,
  "message" : "Failed. Please issue new token"
}
```