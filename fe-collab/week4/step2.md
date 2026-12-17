# 4주차 2단계. 어노테이션을 일부러 망가뜨리기: 예측과 실제 결과

대상: `labs/backend/week25` 의 복사본 (포트 8091). 한 번에 한 가지만 고치고 서버를 다시 켠 뒤 요청을 보냈고, 매번 원본 파일로 원복했습니다. 원본과 복사본의 `src` 는 차이가 없습니다.

근거 표기: **응답** 은 curl 로 받은 상태 코드와 본문, **로그** 는 복사본 서버 로그, **소스** 는 `labs/backend/week25/src/main/java/library/` 아래 원본 파일과 줄 번호입니다.

## 예측과 실제 비교

| # | 고친 곳 | 보낸 요청 | 내 예측 | 실제 결과 | 판정 |
|---|---|---|---|---|---|
| a | `BookController.create` 의 `@Valid` 삭제 | 로그인 후 `POST /books` `{"isbn":"","title":"x","author":"y"}` | 런타임 에러 | `201 {"id":1,"isbn":"","title":"x","author":"y"}` | 불일치 |
| b | `ApiExceptionHandler` 의 `@RestControllerAdvice` 삭제 | `GET /books/99`, 로그인 후 빈 `isbn` 으로 `POST /books` | 모르겠음 | `500`, `400`. 둘 다 `{"timestamp","status","error","path"}` 형식 | 미예측 |
| c | `@PostMapping` → `@PutMapping` | 로그인 후 `POST /books` | 모르겠음 | `405` (Boot 기본 에러 JSON) | 미예측 |
| d | `get` 의 `@PathVariable` 삭제 | `GET /books/1` | 404 | `500` | 불일치 |
| e | `@RequestMapping("/books")` → `"/book"` | `GET /books` | 런타임 에러 | `404` (Boot 기본 에러 JSON) | 불일치 |
| f | `create` 의 `@RequestBody` 삭제 | 로그인 후 올바른 본문으로 `POST /books` | 조회 안됨 | `400 {"message":"author: 공백일 수 없습니다, isbn: 공백일 수 없습니다, title: 공백일 수 없습니다"}` | 불일치 |
| g | `@RestController` → `@Controller` | `GET /books`, `GET /books/1` | 모르겠음 | `GET /books` 는 `500`, `GET /books/1` 은 `404 {"message":"책을 찾을 수 없습니다: 1"}` | 미예측 |
| h | `LibraryService` 의 `@Transactional` 전부 삭제 | 대출 생성 후 `POST /loans/1/return` | 모르겠음 | 대출 생성 `201`, 반납 `500` | 미예측 |

## 항목별 근거

### a. `@Valid` 삭제 → 201, 빈 `isbn` 저장

- 소스: `Dto.java:17` 에서 `BookRequest(@NotBlank String isbn, @NotBlank String title, @NotBlank String author)`. `@NotBlank` 는 선언만 있고, 검사를 실행하는 트리거가 `BookController.java:29` 의 `@Valid` 입니다.
- 응답: `@Valid` 를 지우자 같은 요청이 `201` 이 되었고 본문에 `"isbn":""` 가 그대로 나왔습니다.
- 소스: `LibraryService.createBook`(`LibraryService.java:31-36`)은 `existsByIsbn` 만 확인하고 빈 문자열을 검사하지 않습니다. `Book.java:12` 의 `nullable = false` 는 `null` 만 막습니다.
- 결론: 에러가 나지 않고 잘못된 값이 저장됩니다. 예측한 "런타임 에러" 는 근거가 없었습니다.

### b. `@RestControllerAdvice` 삭제 → 500, 기본 에러 JSON

- 소스: `ApiExceptionHandler.java:17-18` 주석이 "모든 오류를 {"message": "..."} 로 바꾸는 단 한 곳" 이라고 적고 있고, `:20` 이 `@RestControllerAdvice` 입니다. `:23-26` 에서 `NotFoundException` 을 404 로, `:39-46` 에서 `MethodArgumentNotValidException` 을 400 으로 바꿉니다.
- 로그: `Request processing failed: library.NotFoundException: 책을 찾을 수 없습니다: 99` 가 ERROR 로 남았습니다. 처리하는 핸들러가 없어서 예외가 서블릿 밖으로 나가 500 이 되었습니다.
- 로그: 빈 `isbn` 요청은 `DefaultHandlerExceptionResolver : Resolved [org.springframework.web.bind.MethodArgumentNotValidException: Validation failed for argument [0] ... BookController.create(...)]` 가 WARN 으로 남았습니다. Spring 기본 처리기가 400 으로 바꿨고 본문은 `message` 없이 `timestamp`, `status`, `error`, `path` 입니다.
- 결론: 업무 예외가 404 가 되는 것과 `{"message"}` 형식은 이 클래스 하나에서 나옵니다.

### c. `@PostMapping` → `@PutMapping` → 405

- 소스: `BookController.java:24` 가 `@PostMapping`, 클래스 위 `:16` 이 `@RequestMapping("/books")` 입니다. URL 은 `/books` 로 그대로이고 메서드만 `PUT` 으로 바뀝니다.
- 응답: `POST /books` 가 `405 Method Not Allowed` 이고 본문은 Boot 기본 에러 JSON(`path":"/books"`)입니다. `ApiExceptionHandler` 에는 405 를 처리하는 핸들러가 없습니다(`:23-66` 의 `@ExceptionHandler` 목록에 해당 예외 없음).
- 같은 구조의 정상 동작 사례: 1단계 9번(`PUT /books/1` → 405)과 본문 형식이 같습니다.

### d. `@PathVariable` 삭제 → 500

- 소스: `BookController.java:40` 의 `@GetMapping("/{id}")` 와 `:44` 의 `get(@PathVariable long id)`.
- 로그: `IllegalStateException: Optional long parameter 'id' is present but cannot be translated into a null value due to being declared as a primitive type. Consider declaring it as object wrapper for the corresponding primitive type.` 스택 첫 줄이 `AbstractNamedValueMethodArgumentResolver.handleNullValue`, 즉 이름 있는 값(쿼리 파라미터) 해석 단계입니다.
- 해석: 어노테이션이 없는 단순 타입 `long id` 는 경로 변수가 아니라 요청 파라미터 `id` 로 해석됩니다. `GET /books/1` 에는 `?id=` 가 없어서 `null` 이 되는데 `long` 은 `null` 을 받을 수 없어 500 입니다. 예측한 404 가 아니라 서버 내부 오류입니다.
- 추가 확인: 책을 먼저 등록한 뒤에도 `GET /books/1` 은 `500` 이었고, `GET /books/1?id=1` 은 `200 {"id":1,"isbn":"1","title":"t","author":"a"}` 였습니다. `id` 가 경로가 아니라 쿼리 파라미터로 해석된다는 것이 응답으로 확인됩니다.

### e. `@RequestMapping("/books")` → `"/book"` → 404

- 소스: `BookController.java:16`. 경로 문자열이 이 한 줄에서 나옵니다.
- 응답: `GET /books` 가 `404` 이고 본문은 Boot 기본 에러 JSON(`"path":"/books"`)입니다. 서버는 정상적으로 기동했고 요청 시점에 404 가 났습니다. 기동 시점의 에러는 없었습니다.
- 추가 확인: 같은 복사본에서 `GET /book` 은 `200 []` 이고 `GET /books` 는 `404` 였습니다. 경로가 `@RequestMapping` 문자열을 따라 `/book` 으로 옮겨간 것입니다.

### f. `@RequestBody` 삭제 → 400, 모든 필드 공백

- 소스: `BookController.java:29` 가 `create(@Valid @RequestBody BookRequest req)` 이고, 여기서 `@RequestBody` 만 지웠습니다.
- 응답: 올바른 JSON 본문을 보냈는데도 `{"message":"author: 공백일 수 없습니다, isbn: 공백일 수 없습니다, title: 공백일 수 없습니다"}` 가 `400` 으로 왔습니다.
- 해석: 본문을 읽는 어노테이션이 없으면 `BookRequest` 가 JSON 이 아니라 폼·쿼리 파라미터에서 채워지고, 파라미터가 없으니 세 필드가 `null` 이어서 `@NotBlank` 에 걸립니다. `message` 형식은 `ApiExceptionHandler.java:39-46` 이 `필드: 설명` 을 정렬해 이어 붙인 것과 일치합니다.
- 추가 확인(로그인 후 `@RequestBody` 삭제 상태): `POST /books?isbn=1&title=t&author=a`(본문 없음) → `201`, 폼 본문 `isbn=2&title=t&author=a` → `201`, JSON 본문 → `400` 이었습니다. 쿼리 파라미터와 폼 값으로는 `BookRequest` 가 채워지고 JSON 본문만 읽히지 않는 것이 응답으로 확인됩니다.

### g. `@RestController` → `@Controller` → `GET /books` 500

- 로그: `Servlet.service() for servlet [dispatcherServlet] ... threw exception [Circular view path [books]: would dispatch back to the current handler URL [/books] again. Check your ViewResolver setup! (Hint: This may be the result of an unspecified view, due to default view name generation.)]`.
- 해석: `@RestController` 는 `@Controller` 와 `@ResponseBody` 를 합친 것이라, `@Controller` 만 남으면 `search` 의 반환값(`List`)이 JSON 이 아니라 뷰 이름으로 해석됩니다. 로그의 `books` 가 요청 경로 `/books` 에서 만들어진 기본 뷰 이름입니다.
- `GET /books/1` 은 DB 에 책이 있는지에 따라 결과가 갈립니다.
  - 책이 없을 때: `{"message":"책을 찾을 수 없습니다: 1"}` 404. 컨트롤러가 반환하기 전에 `LibraryService.findBook`(`LibraryService.java:89-91`)에서 `NotFoundException` 이 던져지고 `ApiExceptionHandler` 가 처리합니다.
  - 책이 있을 때: `{"timestamp":...,"status":404,"error":"Not Found","path":"/books/1"}`. 메시지 없는 Boot 기본 404 입니다. 이때 `GET /books` 는 `500`, `POST /books` 는 `ResponseEntity` 를 반환해서 `201`, `Location: /books/1`, `Content-Type: application/json` 으로 정상입니다.
- 한계: 책이 있을 때 `GET /books/1` 이 기본 404 가 되는 원인은 서버 로그에 예외가 없어서 확인하지 못했습니다(미확인). 반환값이 뷰 이름으로 해석된다는 `GET /books` 의 원인과 같은 계열일 것이라는 설명은 추론입니다.

### h. `@Transactional` 삭제 → 반납 500

- 소스: `LibraryService.java:15` 클래스 위, `:38`, `:46`, `:80` 의 `@Transactional(readOnly = true)` 총 4곳을 삭제했습니다.
- 로그: `org.hibernate.LazyInitializationException: Could not initialize proxy [library.Book#1] - no session`. 스택은 `Book$HibernateProxy.getIsbn` → `Dto$BookResponse.from(Dto.java:31)` → `Dto$LoanResponse.from(Dto.java:51)` → `LibraryService.giveBack(LibraryService.java:77)` → `LoanController.giveBack(LoanController.java:40)` 순서입니다.
- 소스: `Loan.java:13`, `:16` 의 `@ManyToOne(fetch = FetchType.LAZY, optional = false)` 로 `book`, `member` 가 지연 로딩 프록시입니다. 트랜잭션이 없으면 `giveBack` 이 끝날 때 세션이 닫혀, 응답을 만드는 `LoanResponse.from` 에서 `book.getIsbn()` 을 읽는 순간 실패합니다.
- 같은 복사본에서 대출을 만든 뒤 보낸 요청 결과: `lend` `201`, `GET /books/1` `200`, `GET /members/1/loans`(`activeLoans`) `200`, `GET /books` `200`, `POST /loans/1/return` `500`. 이번 실행에서 실패한 것은 `giveBack` 하나입니다.
- 한계: `lend`, `activeLoans` 는 성공하고 `giveBack` 만 실패하는 이유는 확인하지 못했습니다(미확인). 스택이 `giveBack` 안의 `LoanResponse.from` 에서 프록시를 읽다가 실패한다는 것까지만 로그로 확인했고, 다른 메서드가 성공하는 원인은 추론하지 않았습니다.

## 확인 범위

- 로그 근거는 b, d, g, h 에서 얻었고 a, c, e, f 는 응답과 소스만 근거입니다. f 의 추가 확인은 로그 없이 응답만 근거입니다.
- 책이 있는 상태의 `GET /books/1`(g)에서 기본 404 가 나는 원인과 h 에서 `giveBack` 만 실패하는 이유는 미확인입니다.
- 수정은 모두 복사본에서 했고 원본 `labs/backend/week25` 는 변경하지 않았습니다.
