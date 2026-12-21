# codistill

<p align="center">
  <img src="codistill.webp" alt="웹 프레임워크 소스에서 구조화된 명세를 추출하는 codistill" width="480">
</p>

[![Version](https://img.shields.io/badge/version-v0.1.11-blue.svg)](https://github.com/park-jun-woo/codistill/releases)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![skills.sh](https://skills.sh/b/park-jun-woo/codistill)](https://skills.sh/park-jun-woo/codistill)

**API 명세를 자동으로 작성합니다.** codist는 웹 프레임워크 소스를 읽어 OpenAPI 명세, DDL 스키마, SQL 쿼리의 기본 구조를 추출합니다.

- 소스에서 몇 초 만에 OpenAPI 3.0 명세 생성
- 라우터 등록 정보를 기준으로 기존 openapi.yaml에 병합
- DDL 마이그레이션을 테이블별 스냅숏으로 병합(ALTER COLUMN 지원)
- 래칫 방식으로 sqlc 쿼리 초안 작성
- 정적 분석만 수행해 계측이나 런타임 부담 없음

## 빠른 시작

```bash
npx skills add park-jun-woo/codistill
```

[Go](https://go.dev/dl/)가 있다면 CLI를 직접 설치할 수 있습니다.

```bash
git clone https://github.com/park-jun-woo/codistill.git
cd codistill && make install
```

프로젝트를 스캔합니다.

```bash
codist scan --openapi ./my-project
```

## 지원 프레임워크

| 프레임워크 | 언어 | 상태 |
|---|---|---|
| **Go + Gin** | Go | 안정판. `go/ast`와 `go/types`, oapi-codegen `.gen.go` 지원 |
| **Fiber** | Go | 안정판. tree-sitter, `fiber.New()`와 `app.Get()` 라우팅 |
| **Echo** | Go | 안정판. tree-sitter, `echo.New()`와 `e.GET()` 라우팅 |
| **NestJS** | TypeScript | 안정판. tree-sitter, 데코레이터 기반 추출 |
| **Fastify** | TypeScript | 안정판. tree-sitter, `fastify.get()` 및 스키마 검증 |
| **Hono** | TypeScript | 안정판. tree-sitter, 미들웨어 포함 `app.get()` 라우팅 |
| **FastAPI** | Python | 안정판. tree-sitter, Pydantic 모델 추출 |
| **Flask** | Python | 안정판. tree-sitter, `@app.route()` 데코레이터 추출 |
| **Django** | Python | 안정판. tree-sitter, `urlpatterns` 및 `ViewSet` 추출 |
| **Express** | TypeScript | 안정판. tree-sitter, 함수 호출 라우팅과 파일 간 라우터 연결 |
| **Spring Boot** | Java | 안정판. tree-sitter, 애너테이션 추출 |
| **Quarkus** | Java | 안정판. tree-sitter, JAX-RS 애너테이션 추출 |
| **ASP.NET Core** | C# | 안정판. tree-sitter, `[HttpGet]`/`[Route]` 속성 추출 |
| **Supabase Edge Functions** | Deno TypeScript | 안정판. 파일 기반 라우팅, `serve()`/`Deno.serve()` 추출 |
| **Actix Web** | Rust | 안정판. tree-sitter, `#[get]`/`web::resource()` 추출 |
| **Laravel** | PHP | 안정판. tree-sitter, `Route::get()` 및 리소스 컨트롤러 추출 |

`go.mod`, `package.json`, `requirements.txt`, `pom.xml`/`build.gradle`, `*.csproj`, `Cargo.toml`, `composer.json`, `supabase/functions/`에서 프레임워크를 감지합니다. 직접 지정하려면 `--framework`를 사용합니다.

```bash
codist scan --framework gogin ./project
codist scan --framework fiber ./project
codist scan --framework echo ./project
codist scan --framework nestjs ./project
codist scan --framework fastify ./project
codist scan --framework hono ./project
codist scan --framework fastapi ./project
codist scan --framework flask ./project
codist scan --framework django ./project
codist scan --framework express ./project
codist scan --framework spring ./project
codist scan --framework quarkus ./project
codist scan --framework dotnet ./project
codist scan --framework supafunc ./project
codist scan --framework actix ./project
codist scan --framework laravel ./project
```

## 사용법

### OpenAPI 3.0 추출

```bash
codist scan --openapi ./my-project
codist scan --openapi -o api.yaml ./my-project
```

기존 `openapi.yaml`이 있으면 자동 병합합니다. 구조는 코드에서, 설명은 기존 명세에서 가져오며 라우터에 없는 항목은 제외합니다.

```bash
# Explicit base spec
codist scan --openapi --base existing-openapi.yaml ./my-project
```

### 엔드포인트 색인 추출(YAML/JSON)

```bash
codist scan ./my-project
codist scan --json ./my-project
```

### DDL 마이그레이션 분석

```bash
codist ddl ./migrations -o ./schema
```

CREATE/DROP TABLE, ADD/DROP COLUMN, ALTER COLUMN(SET/DROP NOT NULL, SET/DROP DEFAULT, TYPE), ADD/DROP CONSTRAINT, CREATE/DROP INDEX를 지원합니다.

### 래칫 방식으로 SQL 쿼리 초안 작성

```bash
codist sql next --repo ./repository --queries ./db/query
codist sql status
```

## 추출 대상

| 계층 | 출력 |
|---|---|
| 라우팅 | HTTP 메서드, 경로, 핸들러 위치, 미들웨어 |
| 요청 | 본문 바인딩 타입과 구조체 필드, 쿼리·폼·경로 매개변수, 파일 업로드 |
| 응답 | 상태 코드, 본문 타입과 구조체 필드, `json`/`validate` 태그 |
| OpenAPI | Paths, parameters, requestBody, responses, components/schemas |
| DDL | 마이그레이션 이력에서 테이블별 CREATE TABLE 스냅숏 생성(ALTER COLUMN 지원) |
| SQL | CRUD 유형, 테이블, 인수, 반환값을 담은 저장소 메서드 초안 |

## 옵션

```
codist scan [flags] [project-root]

  --openapi       Output OpenAPI 3.0 YAML
  --json          Output JSON
  --framework     Framework override (gogin, fiber, echo, nestjs, fastify, hono, fastapi, flask, django, express, spring, quarkus, dotnet, supafunc, actix, laravel)
  --base string   Base OpenAPI spec to merge with
  -o string       Write to file instead of stdout

codist ddl [flags] [migrations-dir]

  -o string   Output directory (one .sql file per table)

codist sql [flags] [repository-dir]

  --json      Output JSON (default YAML)
  -o string   Output file path
```

## 변경 이력

### v0.1.11

**실제 저장소로 스캐너 정확도 개선** Immich, Ghost, Wiki.js, NocoDB, Plane, AppFlowy, Medusa에서 합성 데이터로 발견하지 못한 결함 12건을 수정했습니다. `go test ./...`와 `filefunc validate`를 통과했고 tsma가 모든 함수의 테스트 상태를 확인했습니다.

- **NestJS** `@Controller(Enum.X)`의 실제 경로를 찾고 `@Get(['/a','/b'])`를 경로별로 분리합니다(NocoDB 90→553). 데코레이터 뒤 주석으로 인한 누락을 고쳤습니다. DTO와 열거형은 재귀 등록하고 `$ref`와 스키마의 대소문자를 보존합니다. 입력 경로가 `src/`로 끝나면 경고하고 대체 경로로 처리합니다.
- **Express** `req.get()`, `config.get()`, `model.get()` 오인식을 줄였습니다(Ghost 오탐 53% 감소). 인증 미들웨어를 부분 문자열로 식별하고 `res.render`, `res.redirect` 및 기본 응답(POST 201, DELETE 204)을 추론합니다. 마운트가 다른 동일 경로도 보존합니다.
- **Django** `BaseViewSet`과 `BaseAPIView` 등 중간 클래스의 상속을 추적하고 `as_view({"get":"list",...})`의 메서드 매핑을 반영합니다(Plane 쓰기 메서드 7→219). `__init__.py`의 일괄 가져오기를 따라 `include()` 접두사를 구성합니다.
- **Actix(Rust)** 여러 파일에 걸친 `fn() -> Scope`와 `App.service(workspace_scope())` 등록을 추적해 경로를 합칩니다(AppFlowy 1→185).

### v0.1.10

**함수별 테스트 점검** tsma로 1,729개 함수를 모두 측정했습니다. 분기 100%는 PASS, 단위 테스트에서 도달하기 어려운 분기(예를 들어 go.mod에 없는 프레임워크가 필요한 `golang.org/x/tools/go/packages.Load`)는 DONE으로 분류했습니다. 평균 커버리지는 약 91%이며 `go test ./...`를 통과했습니다.

- 모든 스캐너(actix, django, express, fastapi, fastify, flask, fiber, gogin, hono, nestjs, quarkus, spring, laravel, dotnet, echo, zod, supafunc)와 `internal/ddl`의 `*_test.go`를 보강했습니다.
- **BUG-001 / Phase130** `internal/scanner/echo`의 `resolveCallTarget`에서 `info == nil`이면 `token.NoPos`를 반환하도록 수정해 nil 포인터 역참조를 막았습니다.

### v0.1.9

**생성 DDL 실행 검증** Express, TypeScript, Prisma, 다중 테넌트 복합 외래 키, pgvector 임베딩, 열거형을 사용하는 사례를 PostgreSQL 16과 pgvector에서 재현했습니다.

- 테이블보다 먼저 `CREATE TYPE … AS ENUM (…)`을 생성하고 기본값을 `DEFAULT 'USER'`처럼 인용합니다.
- Prisma처럼 테이블, 열, 열거형, 외래 키 이름을 큰따옴표로 감싸 예약어(`User`, `Order`)와 대소문자(`orgId`)를 보존합니다.
- 참조 대상을 먼저 배치하도록 위상 정렬하고 `00_enums.sql`, `01_…`과 같은 접두사를 붙입니다. 순환하면 경고하고 일정한 대체 순서를 사용합니다.

**Express의 OpenAPI 추출 개선**

- OpenAPI 3.0에 따라 상태 코드를 `"200"`처럼 문자열로 출력합니다.
- 다른 파일의 Joi 스키마(`validate(authValidation.register)`), 재내보내기(`export { default as x } from './x'`), 체인 라우트(`router.route().post(validate(...), …)`)에서 `requestBody`와 매개변수를 추출합니다. Joi와 zod 모두 미들웨어 순서와 무관하게 지원합니다.
- `auth(...)`를 감지한 보호 경로에 `security: [{ bearerAuth: [] }]`와 bearerAuth 스키마를 추가합니다. 공개 경로는 유지합니다.

`internal/scanner/joi` 파서를 추가하고 `internal/prisma`와 `internal/ddl`을 확장했습니다. 파일당 함수 하나 원칙에 따라 `filefunc validate`와 `go test ./...`를 통과했습니다.

### v0.1.8

**CLI를 cobra/pflag로 이전** 직접 작성한 `flag` 분기를 `spf13/cobra`로 교체했습니다.

- `codist scan <path> --openapi -o out.yaml`에서 경로 뒤 옵션이 무시돼 파일 대신 표준 출력으로 YAML이 나오던 문제를 수정했습니다. pflag는 어느 위치에서나 옵션을 처리합니다.
- `scan`, `ddl`, `prisma`, `sql`, `sql next|status|list|skip|reset`, `version`을 cobra 명령 트리에 등록하고 도움말을 자동 생성합니다.
- 긴 옵션은 `-framework` 대신 `--framework`로 표기합니다. `-o` 같은 짧은 옵션은 그대로입니다.

명령 생성 함수는 파일당 하나씩 두며 `filefunc validate`와 `go test ./...`를 통과했습니다.

### v0.1.7

**Prisma 지원** `codist prisma`가 `schema.prisma`를 직접 분석하고 `ddl` 렌더러로 전체 데이터 모델을 추출합니다.

- `model`에서 `CREATE TABLE`을 생성하고 `@@map`/`@map`으로 테이블·열 이름을 지정합니다.
- 탐색용 필드는 제외하고 `@relation(fields:[...], references:[...])`에서 `FOREIGN KEY`를 만듭니다. `(entity_id, org_id)` 같은 복합 외래 키도 지원합니다.
- `DateTime`→`timestamp(3)`, `Json`→`jsonb` 등으로 매핑합니다. `@db.*`가 우선이며 pgvector와 PostGIS의 `Unsupported("vector(768)")` 형태를 보존합니다.
- `@id`/`@@id`(복합 기본 키), `@unique`/`@@unique`(복합 유일성), `@@index`, `@default(autoincrement())`→`serial`, `onDelete`/`onUpdate`를 지원합니다.
- 단일 `schema.prisma` 또는 여러 파일이 있는 `prisma/schema/`를 받습니다.

**Express JavaScript 지원** `.ts` 외에 `.js`, `.jsx`, `.mjs`, `.cjs`도 읽습니다. `node-express-boilerplate` 등에서 누락된 경로와 CommonJS `require()`의 접두사 해석을 복구하고 확장자 목록을 통합했습니다.

`internal/prisma` 패키지와 Express 분석기를 파일당 함수 하나로 구성했습니다. `filefunc validate`와 `go test ./...`를 통과했습니다.

### v0.1.6

**경로 정확도 개선** 실제 앱을 다시 스캔했습니다. Flask의 flasky에서 `/login`과 `/posts/`로 잘리던 경로를 `/auth/login`과 `/api/v1/posts/{id}/comments/`로 복원했습니다.

- **Django** DRF 라우터 외에 `urlpatterns`, `path()`/`re_path()`, 재귀 `include()`, 함수와 `as_view()`, `i18n_patterns()`를 지원합니다.
- **Flask** 파일 간 별칭을 해석하고 `register_blueprint(bp, url_prefix=...)`의 접두사를 보존합니다.
- **Hono** `.tsx`와 `OpenAPIHono`, `app.openapi(createRoute({method,path}))`를 인식합니다. `(file, var)`별로 `app.route('/prefix', subApp)` 경로를 합칩니다.
- **Echo** `go/types`로 `e.GET(config.X, h)`와 그룹 상수를 해석합니다. v4, v5를 지원하고 `*`를 `{wildcard}`로 바꿉니다.
- **Fastify** 비동기 래퍼를 포함한 `register(plugin, {prefix})`와 `@fastify/autoload` 디렉터리 접두사를 조합합니다.
- **Laravel** `apiResource`의 `{/product}`를 `{product}`로 수정하고 중첩 그룹, `routes/api.php`의 `/api`와 체인 경로를 처리합니다.
- **ASP.NET Core** `[Route("seg")]`/`[HttpGet("seg")]`를 컨트롤러 경로에 연결하고 `{version:apiVersion}`을 정규화합니다.
- **Actix** 여러 줄의 `web::resource().route()`, 인라인 클로저, 메서드 없는 `.to()`(ANY)를 감지합니다.
- `tests/`, `__tests__`, `*.test.*`와 중복 경로를 제외하고 템플릿과 와일드카드를 정규화하며 `operationId` 반복을 제거합니다.

**요청 본문** Fiber `c.Bind().Body()`, Flask `request.form`/`request.json`, Fastify TypeBox, ASP.NET `[FromBody]`에서 `requestBody`를 추출합니다.

**응답 스키마** Go `c.JSON`/`c.Status`와 ASP.NET·Laravel 응답 형식에 상태 코드와 본문 타입을 추가했습니다. Flask처럼 응답 정보가 적은 경우는 추가 개선이 필요합니다.

파일당 함수 하나로 스캐너를 정리하고 `filefunc validate`와 `go test ./...`를 통과했습니다.

### v0.1.5

- **Express** 라우터를 `(file, varName)`으로 구분해 여러 접두사와 같은 파일의 여러 라우터를 보존합니다. 수렴 반복에 상한을 뒀습니다.
- `scanPass2`의 파일 순서와 `operationId` 중복 처리 순서를 고정했습니다. 경로·메서드 충돌은 `(File, Line)`으로 판정해 같은 입력에서 동일한 바이트를 출력합니다.
- `buildSpecNode`가 중복 경로·메서드를 표준 오류로 경고합니다.
- **`go test ./...`에서 발견한 오류 수정**
  - Actix의 `web::scope().service()...`에서 수신자 방향으로 체인을 순회해 무한 재귀와 메모리 고갈을 막았습니다.
  - Laravel의 `Route::middleware([...])->group()` 중복 수집을 막고 `auth:sanctum` 같은 미들웨어를 보존합니다.
  - `status` 등 `-us` 단어의 단수형을 유지합니다.
- testify 등 간접 테스트 의존성의 해시를 `go.sum`에 추가해 새로 복제한 환경에서도 `go test`를 실행할 수 있습니다.

### v0.1.4

- 스캐너 10종 추가로 총 16개 프레임워크 지원
- Flask(Python)의 `@app.route()`와 Blueprint 지원
- Fiber(Go)의 `fiber.New()`, `app.Get()` 라우팅과 그룹 접두사 전파
- Echo(Go)의 `echo.New()`, `e.GET()` 라우팅과 그룹 미들웨어
- Fastify(TypeScript)의 `fastify.get()`과 JSON Schema 검증 추출
- Hono(TypeScript)의 `app.get()` 미들웨어 체인 처리
- Quarkus(Java)의 JAX-RS `@Path`/`@GET`/`@POST` 애너테이션 추출
- Django(Python)의 `urlpatterns`, `ViewSet`, `@api_view` 추출
- ASP.NET Core(C#)의 `[HttpGet]`/`[Route]`와 컨트롤러 라우팅 추출
- Laravel(PHP)의 `Route::get()`, 리소스 컨트롤러, Form Request 검증
- Actix Web(Rust)의 `#[get]`/`#[post]` 매크로와 `web::resource().route()` 빌더 지원
- Express의 `validateRequest({ body: Schema })`에서 Zod 요청 본문 추출
- `res.status(N).json()`과 `res.sendStatus(N)`에서 응답 상태와 종류 추출
- `authenticate`/`authorize('admin')`에서 OpenAPI `security`와 역할 추출

### v0.1.3

- Express(TypeScript)의 `app.get()`/`router.post()` 함수 호출 라우팅 추출
- 파일 간 `app.use("/prefix", importedRouter)` 접두사 전파
- 중첩 라우터의 다단계 접두사 수렴 반복
- `router.route("/:id").get().put()` 체인과 미들웨어 추출
- 이름 가져오기 `{ x }`와 별칭 `{ x as y }` 추출
- tsconfig `@/*` 별칭 해석
- 함수 인수 `(router: express.Router) => {}` 인식
- `routes.forEach(r => router.use(r.path, r.route))` 동적 마운트 추출
- Supabase Edge Functions의 `supabase/functions/*/index.ts`에서 경로 추출
- `serve()`/`Deno.serve()`의 `req.method` 분기 분석
- 메서드별 Edge Functions 본문과 응답 분리
- `const { x } = await req.json()` 구조 분해와 `body.field` 접근 추출
- `searchParams.get("x")` 쿼리 인수 추출
- `new Response(..., { status: N })` 상태 코드 추출
- Supabase DDL의 `*.sql`, `/* */` 주석, `$$` 인용, 스키마 한정 테이블 이름 지원

### v0.1.2

- Spring Boot(Java)의 `@RestController`, `@GetMapping`/`@PostMapping`, `@RequestBody`, `@PathVariable`, `@RequestParam` 추출
- Bean Validation(`@NotNull`, `@NotBlank`, `@Size`, `@Min`, `@Max`, `@Email`, `@JsonProperty`)을 포함한 Spring DTO 필드 추출
- `@PreAuthorize`, `@Secured`, `@RolesAllowed`를 OpenAPI `security`에 연결
- Spring 인터페이스 상속 `implements XxxApi`에서 엔드포인트 추출
- `ResponseEntity.ok()`/`.status(N)`의 상태 코드 분석
- `PagedResponse<T>`의 실제 타입 치환
- 다른 패키지의 부모 클래스에서 DTO 필드 상속
- 같은 파일의 내부 클래스 DTO 해석
- `serialVersionUID` 등 `static final` 필드 제외
- `hasRole('A') or hasRole('B')`에서 여러 역할 추출
- `defaultValue` 상수 해석(`AppConstants.DEFAULT_PAGE_NUMBER` → `"0"`)
- `@RequestHeader`와 공통 모델 `Request.Headers` 추가
- DTO의 `List<T>`를 `$ref`가 있는 `items`로 정의
- `isAuthEndpoint()`가 `Endpoint.Roles`를 인증 필요로 인식

### v0.1.1

- 이름 있는 타입용 OpenAPI `$ref` 생성(필드 미확인 시 자리표시자)
- 경로 접두사 중복을 제거해 상속 컨트롤러별 `operationId` 생성
- OpenAPI의 `required`/`enum`/`minLength`/`maxLength`/`minimum`/`maximum` 제약 지원
- FastAPI 쿼리의 `default: None`을 `null`로 변환
- NestJS BaseController 팩토리의 제네릭 치환
- Guard/Depends에서 `securitySchemes`와 엔드포인트별 `security` 추출
- `OmitType([...] as const)` 배열 추출 수정
- main.ts 외부에서도 `setGlobalPrefix` 감지
- FastAPI `include_router(module.router)`의 속성 childVar 지원
- 기본형 인라인 스키마(`bool` → `type: boolean`)
- Pydantic/SQLModel 상속 필드를 부모에서 자식으로 병합
- 수렴 반복으로 다단계 `include_router` 접두사 전파
- DTO 팩토리(`OmitType`/`PartialType`)의 선택 및 검증 속성 유지
- 키 없는 `@Param()`에서 경로 변수 추출
- `@IsEnum(TaskStatus)`에서 파일 간 열거형 값 추출
- FastAPI의 `hasDefault`와 `Field(default=...)`로 `required` 배열 생성
- NestJS `export * from`에서 다시 내보낸 DTO 해석
- `from ... import a, b, c`의 dotted_name 파싱 수정

### v0.1.0

- 첫 배포
- Go+Gin, NestJS, FastAPI 엔드포인트 추출
- 기본 명세와 병합한 OpenAPI 3.0 생성
- DDL 마이그레이션 분석(CREATE/ALTER/DROP TABLE)
- 래칫 방식으로 SQL 쿼리 초안 생성

## 라이선스

MIT
