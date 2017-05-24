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
| password | DIMIGOIN 비밀번호 | password |

##### Response
###### Success
```json
{
  "user" : {
    "name" : "최지훈",
    "serial" : 1101
  },
  "ticket" : {
    "expires" : "2017-01-01 00:00:00",
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
  }
}
```

###### Failure :: Authentication Error
> 401

### `/ticket/new`
##### Request
| Param | Description | Example | Location |
| :---- | :---------: | :-----: | :------: |
| Ticket-Expires | 티켓 만료 일자 | 2017-01-01 00:00:00 | Header |
| Ticket-Token | 티켓 토큰 | `eyJhbGciOiJIUzI1NiIsIn...` | Header |

##### Response
###### Success
```json
{
  "ticket" : {
    "expires" : "2017-01-01 00:00:00",
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
  }
}
```
###### Failure :: Token doesn't expires
> 403

### /place/notice
내가 이 위치에 있다고 알림
##### Request
| Param | Description | Example | Location |
| :---- | :---------: | :-----: | :------: |
| Ticket-Expires | 티켓 만료 일자 | 2017-01-01 00:00:00 | Header |
| Ticket-Token | 티켓 토큰 | `eyJhbGciOiJIUzI1NiIsIn...` | Header |
| place | 위치 ID | 1032 | Body |

##### Response
###### Success
> 200

###### Failure :: Expired token
> 403
```json
{ "message": "Failed. Please issue new token" }
```