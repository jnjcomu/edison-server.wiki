## Functions
| URL | Method | Description | Note |
| :--- | :---: | :-------------: | :--- | 
| [`/auth`](#auth) | `POST` | 로그인 | Form: `username`, `password` |
| [`/ticket/new`](#authrenew) | `POST` | 새로운 티켓을 발급받음 | HEADER: `ticket/expire`, `ticket/token` |
| [`/place/notice`](#placenotice) | `POST` | 위치 알림 | HEADER: `ticket/expire`, `ticket/token` , FIELD: `region`, `name` | 

## Function usages

### `/auth`
##### Request
| Param | Description | Example |
| :---- | :---------: | :-----: |
| username | DIMIGOIN 아이디 | admin |
| password | DIMIGOIN 비밀번호 | password |

##### Response
###### 200
`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ`

###### 401

### `/auth/renew`
기존 토큰을 받아서 갱신해 줍니다.

##### Request
| Param | Description | Example |
| :---- | :---------: | :-----: |
| token | 기존 토큰 | `eyJhbGciOiJIUzI1NiIsIn...` |

##### Response
###### 200: 신규 토큰
`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ`

### /place/notice
내가 이 위치에 있다고 서버에게 알려줍니다.

##### Request
| Param | Description | Example |
| :---- | :---------: | :-----: |
| token | 토큰 | `eyJhbGciOiJIUzI1NiIsIn...` |
| place | 위치 ID | 1032 |

##### Response
###### 200
###### 401