# CLAUDE.md
이 파일은 Java-Service-Tree-Framework-Engine-Fire 모듈을 claude code와 연동해서 개발하기 위한 가이드 문서이다.

## 프로젝트 개요
Java21을 사용하는 Engine-Fire 모듈은 암스 요구사항과 ALM 이슈를 OpenSearch를 통해 수집하고 집계하는 어플리케이션이다.

<img src="https://private-user-images.githubusercontent.com/96724302/442354156-e4f47695-2c5d-4906-8a87-c5b3814909fb.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzQ4NDUwMDcsIm5iZiI6MTc3NDg0NDcwNywicGF0aCI6Ii85NjcyNDMwMi80NDIzNTQxNTYtZTRmNDc2OTUtMmM1ZC00OTA2LThhODctYzViMzgxNDkwOWZiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjAzMzAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwMzMwVDA0MjUwN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPThmYjJlMTcwM2IxM2I0Y2I1NTAzZDU4ZmEyNzdiNGY4YzUxYTQ4MTVhN2Y0YTUzMWQxNzJiZTgyNmYyYzk0MjAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.TqIof6vSc3p0Fhc3u20o_esd4leGF3ZeyVi3s4CFe40" width="500" height="300" alt="이미지 설명">

## Spring Module 

### spring-boot-starter-web
- spring-web과 spring-webmvc를 모두 포함한 Spring MVC 패턴으로 구현한다.

### spring-boot-starter-aop
- 로깅 등의 기능을 비즈니스 로직을 건드리지 않고 추가한다. 

### spring-webflux
- 비동기·논블로킹(Asynchronous & Non-blocking) 방식의 웹 애플리케이션을 만든다. 
- Jira 외부 API 호출의 I/O 효율 + rate limit 대응 재시도를 위해 WebFlux를 사용한다.

### spring-cloud-starter-openfeign
- A-RMS는 MSA 아키텍처 구조를 가지고 있으며 모듈 간 API 통신을 위해서 사용한다.
- 집계한 결과를 Backend-Core 모듈에 전달하기 위해서 등의 목적으로 사용한다.

### springdoc-openapi-starter-webmvc-ui
- swagger로 원활한 API 테스트와 API 실시간 반영 여부를 확인한다.

## Dependency 

### org.projectlombok:lombok
- DTO와 VO의 보일러플레이트 코드를 줄이고, 깔끔한 생성자 주입을 돕는다.

## 디렉토리 구조

```
src/
├── main/                    
│    └── java/               
│       ├── api/                                  # API 개발  
│       ├── config/                               # 설정 Bean
│       └── egovframework.javaservice.esframework # es 프레임워크
```

### API 디렉토리 구조
- 새로운 API를 만들 때 `api` 하위에 도메인별로 생성한다. 
- API 개발 시 `config`, `egovframework.javaservice.esframework`는 수정하지 않는다. 

```
reportperformance/       # 새로 만들려는 API의 도메인   
│    ├── controller/     # controller          
│    ├── model/          # model
│       ├── entity/       
│       ├── dto/          
│       └── vo/           
│    └── service/        # service
```


---- 
## API 개발 패턴
> API를 새로 만들 때는 신규 문서 엔티티를 추가하지 말고 `AlmIssueEntity`를 활용해서 문서를 조회한다.

이 패턴들은 클로드에게 코딩을 맡길 때 프롬프트에 같이 명시한다.

### 지연 빌더 패턴

한 줄 체이닝 빌더를 쓰지 말고, 추가 가공이나 조건 처리를 위해 빌더를 변수로 분리한다.

```java
AlmIssueVO.AlmIssueVOBuilder almIssueVOBuilder = AlmIssueVO.builder();

almIssueVOBuilder
.fields(IssueFieldData)
.armsStateCategory(getMappingCategory(serverInfoVO, IssueFieldData))
.linkedIssuePdServiceIds(onPremissRedmineIssueVO.getLinkedIssuePdServiceIds())
.linkedIssuePdServiceVersions(onPremissRedmineIssueVO.getLinkedIssuePdServiceVersions());

return almIssueVOBuilder.build();           
```

### 인자 넘기기 패턴

조건 데이터, 원데이터, 결과값 데이터를 모두 인자로 넘겨서 처리한다.
결과적으로 인자로 넘긴 객체에 값이 채워지도록 만든다.

```java
@Override
public List<AlmIssueEntity> getRelationIssuesByRequirementDTO(TimeAggrDTO timeAggrDTO) {

    List<AlmIssueEntity> returnList = new ArrayList<>();
    Set<String> totalRecentIdSet = new HashSet<>();
    Set<String> linkedIssuesRecentIdSet = new HashSet<>();
    Set<String> keySet = new HashSet<>();

    String field = "updated";
    String startDate = timeAggrDTO.getStartDate();
    String endDate = timeAggrDTO.getEndDate();

    processLinkedIssues(totalRecentIdSet, linkedIssuesRecentIdSet, returnList, field, startDate, endDate);
    processSubtasks(totalRecentIdSet, keySet.stream().toList(), returnList, field, startDate, endDate);

    return returnList.stream()
            .filter(e -> !Boolean.TRUE.equals(e.getIsReq()))
            .toList();
}
```

### 쿼리 인자 패턴

SimpleQuery를 그대로 Repository에 넘겨서 처리한다.

```java
@Override
public List<AlmIssueEntity> getIssuesByRequirementDTO(SimpleQuery<SearchDocDTO> simpleQuery) {

    esCommonRepositoryWrapper.findRecentHits(simpleQuery).toDocs();

    if (ObjectUtils.isEmpty(depth1IssueList)) {
        return Collections.emptyList();
    }

    return returnList;
}
```

### 최종 조립 패턴

필드를 먼저 계산하고 마지막에 객체를 한 번에 생성한다.

```java
double avgIssuesPerAssignee = ...
long maxIssues = ...
long minIssues = ...

return new AssigneeIssueCountVO(
    totalIssueCount,
    totalAssigneeCount,
    avgIssuesPerAssignee,
    maxIssues,
    minIssues,
    assigneeCounts
);
```

---

## 기본 개발 패턴

이 패턴들은 따로 명시하지 않아도 기본적으로 적용한다.

### 생성자 주입
클래스는 기본적으로 롬복 어노테이션 기반의 생성자 주입을 원칙으로 한다.

### No Record
자바의 record를 사용하지 않고 model/vo/에 정식 VO 클래스로 분리하거나 최종 조립 패턴으로 대체한다.

### 가드 절 패턴

조건이 맞지 않으면 초기에 바로 return 또는 throw로 빠져나온다.
불필요한 중첩(if depth)을 줄인다.

```java
BbsEntity findBbsEntity = esCommonRepositoryWrapper.findDocById(bbsDTO.getId());

if (findBbsEntity == null) {
    throw new IllegalArgumentException("삭제된 게시글입니다.");
}
```

### 설명 변수 패턴

복잡한 값이나 의미 있는 결과를 이름 있는 변수로 분리해서 의도를 드러낸다.

```java
@Override
public String createWiki(WikiDTO wikiDTO) {
    WikiEntity savedEntity = esCommonRepositoryWrapper.save(wikiDTO.createEntity());
    return savedEntity.generateIdWithVersion();
}
```
### 객체 생성 / 변환 패턴 가이드

#### 1. Static Factory Pattern (정적 팩토리 패턴, VO 내부 생성)

* VO 내부에 `static` 메서드로 생성 로직을 정의한다.
* 네이밍은 `from`, `of`, `create`를 사용한다.
* 도메인 지식과 생성 로직을 VO 내부로 캡슐화한다.

```java
public class ServerInfoVO {

    public static ServerInfoVO fromEntity(ServerInfoEntity entity) {
        return ServerInfoVO.builder()
                .connectId(entity.getConnectId())
                .userId(entity.getUserId())
                .passwordOrToken(entity.getPasswordOrToken())
                .type(entity.getType())
                .uri(entity.getUri())
                .createdDate(entity.getCreatedDate())
                .updatedDate(entity.getUpdatedDate())
                .build();
    }
}
```

#### 규칙

* 단순 변환은 VO 내부에서 처리한다.
* VO와 강하게 연관된 생성 로직은 외부로 분리하지 않는다.

---

#### 2. Converter / Mapper Pattern (외부 변환 분리)

* 변환 로직을 별도의 static 클래스에 분리한다.
* 클래스명은 `*Converter`를 사용한다.
* 모든 메서드는 `static`으로 선언한다.

```java
class WikiConverter {

    public static WikiVO toVO(WikiEntity entity) {
        if (entity == null) return null;

        return WikiVO.builder()
                .id(entity.getId())
                .contents(entity.getContents())
                .wikiId(entity.getWikiId())
                .author(entity.getAuthor())
                .version(entity.getVersion())
                .pdServiceId(entity.getPdServiceId())
                .createdDate(entity.getCreatedDate())
                .updatedDate(entity.getUpdatedDate())
                .build();
    }

    public static WikiVO emptyVO(String id) {
        return WikiVO.builder()
                .id(id)
                .contents("Empty - Document :: id → " + id)
                .version(0L)
                .diagramXmls(Collections.emptyList())
                .pdServiceId("")
                .author("")
                .build();
    }
}
```

#### 규칙

* 변환 로직이 복잡하거나 재사용되는 경우 분리한다.
* 여러 타입(Entity, DTO, VO) 간 변환이 존재할 때 사용한다.
* Service 내부에 static inner class로 두는 것도 허용한다.

---

#### 3. 선택 기준

* 단순 변환 → Static Factory 사용
* 변환 복잡 / 재사용 필요 → Converter 분리
* 도메인 응집도 중요 → VO 내부
* 계층 간 변환 많음 → 외부 분리

---

#### 4. 권장 네이밍

* VO 내부

    * fromEntity
    * of
    * create

* Converter

    * toVO
    * toDTO
    * from

### 객체, 컬렉션의 null, isEmpty 체크

ObjectUtils.isEmpty()를 사용해서 NPE를 방지한다.

```java
List<String> list = esCommonRepositoryWrapper.findAllHits().toDocs();

// ✅ 올바른 예시
if (ObjectUtils.isEmpty(list)) {}

// ❌ 잘못된 예시
if (list.isEmpty()) {}
```
---
## ES 쿼리 작성 패턴

### Multi-field Query Strategy (멀티 필드 쿼리 전략)

* Elasticsearch 인덱스에서 문자열 필드가 `text + keyword` 형태의 멀티 필드로 정의된 경우,
  기본 검색은 `.keyword` 서브필드를 사용한 `term query` 또는 `terms query`를 우선 적용한다.

* 유사도 기반 검색(Full-text search)이 명시적으로 요구되지 않는 한,
  `match`, `match_phrase` 등의 분석 기반 쿼리는 사용하지 않는다.

* 기본 원칙:

  * 정확 일치 / 필터 / 집계 → `<field>.keyword` 사용
  * 전문 검색 (유사도, 자연어 검색) → `<field>` (text 필드) 사용

* 예시:

  * `summary.keyword` → term query (정확 일치)
  * `summary` → match query (유사도 검색)

* 목적:

  * 불필요한 분석 기반 검색을 방지하고
  * 성능 최적화 및 예측 가능한 검색 결과를 보장한다.


### includeFields 작성 규칙

* `includeFields`를 작성하기 전에 반드시 `AlmIssueEntity.md`의 Index Mapping을 확인한다.
* 매핑에 정의된 필드 경로를 정확히 사용해야 한다. 경로가 틀리면 데이터가 있어도 반환되지 않는다.
* 필드 타입은 `AlmIssueEntity.md`의 Index Mapping을 직접 읽어 확인하고 경로를 결정한다.
* 멀티 필드(`text + keyword`)인 경우 `.keyword` 또는 `.text` 등 서브필드를 명시하지 않으면 데이터가 반환되지 않을 수 있다. 매핑을 확인하여 정확한 서브필드 경로를 사용한다.
* 중첩 필드는 점 표기법으로 접근한다. (예: `"priority.priority_name"`, `"cReqProperty.cReqPriorityName"`)
* 매핑에 존재하지 않는 필드는 추가하지 않는다.

### fieldAlias 사용 시 주의점 
* .valueByName(), .countByName()을 사용하지 않는다면 `mainFieldAlias()`, `subFieldAlias()`를 추가하지 않는다.

### 쿼리 필드 상수화 금지
* 쿼리 필드는 재사용하지 않는다. 따라서 상수 없이 리터럴로 그대로 유지한다.

--- 
# 개발 표준 가이드라인

## 1단계: 사전 분석 및 설계 (Preparation)

코드를 작성하기 전에 시스템의 근간이 되는 구조와 규칙을 먼저 정의하는 단계이다.

### 엔티티 분석

프로젝트 최상단의 `AlmIssueEntity.md`와 실제 Java 클래스 `AlmIssueEntity.java`를 반드시 대조하여 데이터 구조를 정확히 이해한다.
필드의 의미, 타입, 관계, 추가적인 파생 정보까지 모두 파악하는 것이 기본 전제이다.

### 패턴 결정

비즈니스 요구사항에 따라 사용할 쿼리 패턴을 사전에 결정한다.

* 단순 조회는 `SimpleQuery`를 사용한다
* 집계 기반 데이터는 `AggregationRequestDTO`를 사용한다
* 복합 집계 및 다중 조건은 `CompositeRequestDTO`를 사용한다

쿼리 타입 선택은 이후 구현 방향을 결정하는 핵심 기준이다.

### 표준 준수

`CLAUDE.md`에 정의된 ES 쿼리 작성 패턴을 반드시 숙지하고 이를 기준으로 설계를 진행한다.
임의 방식으로 쿼리를 작성하는 것은 금지한다.

---

## 2단계: 아키텍처 및 디렉토리 구조 설계 (Structure)

레이어드 아키텍처 원칙에 따라 시스템의 물리적 구조를 정의하는 단계이다.

### 디렉토리 네이밍

모든 디렉토리는 소문자로 작성한다.
동일한 목적의 디렉토리를 중복 생성하는 것은 금지한다.

### 레이어 분리

역할에 따라 명확히 분리한다.

* controller: 외부 요청 처리
* service: 비즈니스 로직
* model: 데이터 구조

  * dto: 요청 및 응답 객체
  * vo: 값 객체

각 레이어는 책임이 명확히 구분되어야 한다.

### 의존성 원칙

서비스는 레포지토리에 의존할 수 있다.
레포지토리가 서비스를 참조하는 역방향 의존은 허용하지 않는다.

의존성은 반드시 단방향으로 유지한다.

---

## 3단계: 서비스 레이어 구현 (Service & Business Logic)

비즈니스 로직의 중심이 되는 계층이다.

### 구성 방식

기능 단위로 인터페이스와 구현 클래스를 한 쌍으로 구성한다.
구현 클래스에는 `@Service`를 명시한다.

### 로직 배치

모든 비즈니스 로직은 서비스 레이어에만 작성한다.
컨트롤러에는 비즈니스 로직을 작성하지 않는다.

### 변환 로직 금지

서비스 내부에 데이터 변환 로직을 직접 작성하지 않는다.
동일한 변환 로직을 여러 곳에 중복 정의하는 것도 금지한다.

변환은 별도의 계층 또는 공통 모듈에서 처리하는 것이 원칙이다.

### 쿼리 구현

사전 단계에서 선택한 쿼리 패턴을 기반으로 로직을 구현한다.
ES 쿼리 작성 규칙을 반드시 준수한다.

---

## 4단계: 컨트롤러 레이어 구현 (Interface)

외부와의 통신을 담당하는 계층이다.

### 네이밍 및 설정

클래스명은 `~Controller`로 정의한다.
`@RestController`와 `@RequestMapping`을 사용한다.
JSP 기반 방식은 사용하지 않는다.

### 엔드포인트 설계

URL은 명확한 의미를 가지도록 작성한다.
버전 정보(v2 등)나 모호한 표현은 포함하지 않는다.
가독성을 위해 하이픈(-)을 사용한다.

### HTTP Method 기준

기본적으로 REST 원칙에 따라 Method를 선택한다.
단, GET 요청이라도 전달해야 할 DTO 필드가 많다면 POST 사용을 고려한다.

### 제약 사항

컨트롤러에서 VO 생성 또는 비즈니스 가공 로직을 작성하지 않는다.
서비스 호출에만 집중한다.

---

## 5단계: 모델 및 코드 컨벤션 (Detail & Documentation)

데이터 구조와 코드 가독성을 정의하는 규칙이다.

### 네이밍 규칙

데이터 전달 객체는 `~DTO`로 정의한다.
값 객체는 `~VO`로 정의한다.

이 규칙은 모든 모델에 일관되게 적용한다.

### 주석 규칙

#### 클래스 주석

클래스 최상단에 `/* */` 형태로 상세 설명을 작성한다.
해당 클래스의 역할과 책임을 명확히 기술한다.

#### 메서드 주석

라인 단위 `//` 주석 사용은 지양한다.
메서드 상단에 요약 형태로 작성하며 `DESC::` 접두어를 사용한다.
