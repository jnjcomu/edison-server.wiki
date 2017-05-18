## Functions
| URL | Method | Description | Note |
| :--- | :---: | :-------------: | :--- | 
| [`/auth`](#auth) | `POST` | 로그인 | Form: username, password |
| [`/places`](#places) | `POST` | 위치 목록 | Form: token |
| [`/places/:id`](#placesid) | `POST` | 위치의 자세한 정보 | Form: token |

## Function usages

### `/auth`
##### Request
| Param | Description | Example |
| :---- | :---------: | :-----: |
| username | DIMIGOIN 아이디 | admin |
| password | DIMIGOIN 비밀번호 | P@ssw0rd

##### Response
###### Success
```json
{
  "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVC..."
}
```

###### Failure :: Authentication Error


### `/places`
##### Request
| Param | Description | Example |
| :---- | :---------: | :-----: |
| token | 토큰 | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...` |

##### Response
###### Success
```json
[
{
  "name": "EB실",
  "location": "본관 2층",
  "people": [
    {
      "code": 1222,
      "name": "은영진"
    },
    {
      "code": 1521,
      "name": "구영진"
    },
    {
      "code": 1101,
      "name": "하태희"
    }
    {
      "code": 1423,
      "name": "홍윤서"
    }
  ]
},
{
  "name": "디컨실",
  "location": "본관 2층",
  "people": [
    {
      "code": 1222,
      "name": "금경춘"
    }
  ]
}
]
```

### `/places/:id`
##### Request
| Param | Description | Example |
| :---- | :---------: | :-----: |
| token | 토큰 | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...` |

##### Response
###### Success
```json
{
  "name": "디컨실",
  "location": "본관 2층",
  "people": [
    {
      "code": 1222,
      "name": "금경춘"
    }
  ]
}
```
