# User email check API

# Request
## Method
`GET`

## URL
`/api/auth/check`

## Query Parameters
| name | value| Description |
|:-------|:----------|:-----|
|email| String | 가입하고자 하는 이메일|
### URL example
```
http://localhost:8080/api/auth/check?email=6@gmail.com
```

***

# Response

## Header
| Method | Parameter | Description |
|:-------|:----------|:-----|
| statusCode | {statusCode} |

## Body
| Field | Type | Description |
|:-------|:----------|:-----|
| status | int | 상태코드 |
| message | String | status 메시지|
| data | Boolean | 유효하면 true, 유효하지 않으면 false  |

#### SUCCESS example
```json
{
  "status": 200,
  "message": "유효한 이메일입니다.",
  "data": true
}
```

## Error Code
| Code | Error Messsage |
|:-------|:----------|
| 400 | Bad Request |
| 409 | DUPLICATE_PHONE_NUMBER |
| 500 | Server Error |

#### FAIL example
```json
{
  "timestamp": "2022-01-24T18:31:35.4089697",
  "status": 409,
  "error": "CONFLICT",
  "code": "DUPLICATE_EMAIL",
  "message": "이미 가입된 이메일입니다."
}
```
