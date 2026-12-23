# Spring MVC · HTTP 요청과 응답

같은 이름과 나이를 URL 경로, 폼, JSON으로 전달할 때 Spring MVC가 각각 어떤 방식으로 값을 읽는지 비교했습니다.

## 요청 예제

[DataRequestController](src/main/java/com/metaverse/springmvc/controller/DataRequestController.java)의 기본 경로는 `/hello/request`입니다.

| 전달 방식 | 요청 | 확인할 내용 |
| --- | --- | --- |
| 경로 변수 | `GET /star/Yurim/24` | 경로의 두 값을 메서드 인자로 전달 |
| 폼 | `POST /form/model` | 폼 필드를 @ModelAttribute로 묶기 |
| JSON | `POST /form/json` | 요청 본문을 @RequestBody로 읽기 |

JDK 17에서 `bash gradlew bootRun` 또는 Windows의 `.\gradlew.bat bootRun`으로 실행합니다. 아래는 기본 포트에서 사용할 예시입니다.

```bash
curl -H "Content-Type: application/json" -d '{"name":"Yurim","age":24}' http://localhost:8080/hello/request/form/json
```

[응답 처리 예제](src/main/java/com/metaverse/springmvc/controller/DataResponseController.java) · [테스트 코드](src/test/java)
