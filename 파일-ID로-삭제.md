# File delete by id API

# Request
## Method
`DELETE`

## URL
`/api/file/{fileId}`

## Header
| Method | Parameter | Description |
|:-------|:----------|:-----|
|Content-Type| application/json |
|token | {token} | access token값 |

## Path Variable
| Parameter | Type | Description | Required |
|:-------|:----------|:-----|:-----|
| fileId | Long | 삭제할 파일 번호 | Y |

***

# Response

## Header
| Method | Parameter | Description |
|:-------|:----------|:-----|
| statusCode | {statusCode} | http 상태 코드 값 |

## Body
| Field | Type | Description |
|:-------|:----------|:-----|
| code | Integer | 응답 코드 |
| message | String | 응답 메세지 |

#### SUCCESS example
```json
{
    "status": 200,
    "messsage": "파일 삭제 성공"
}
```

## Error Code
| Code | Error Messsage |
|:-------|:----------|
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | File Not Found |
| 500 | Server Error |

#### FAIL example
```json
{
    "status": 404,
    "message": "존재하지 않는 파일입니다.",
    "error": "NOT_FOUND",
    "code": "FILE_NOT_FOUND",
    "timestamp": "2022-01-18T19:30:16.3072905",
}
```
