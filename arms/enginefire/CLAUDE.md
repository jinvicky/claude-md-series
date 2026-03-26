# CLAUDE.md

이 파일은 Java-Service-Tree-Framework-Engine-Fire 모듈을 claude code와 연동해서 개발하기 위한 가이드 문서이다.

## 프로젝트 개요

Arms (alm 통합 관리 솔루션) Engine-Fire - Java21 + OpenSearch 기반의 이슈를 수집하고 집계내는 이슈관리 어플리케이션이다.

## 애플리케이션 기본 실행 방법 (dev)

인텔리제이에서 spring.active.profiles 칸에 dev를 입력하고 애플리케이션 실행 버튼을 클릭하면 된다.

## 코드를 작성하기 전에 반드시 읽어야 할 파일 
- 쿼리를 작성하기 전에 프로젝트 최상단의 AlmIssueEntityAndQuery.md 파일 읽기 
- `@src/main/java/com/arms/api/issue/almapi/model/entity/AlmIssueEntity.java` 클래스를 읽는다

## 아키텍처 구조

### Layered Architecture + REST API

Engine-Fire 모듈은 Layered Architecture + REST API 구조를 따른다.
레이어는 다음과 같이 구성된다.

```
──────────────
Controller
──────────────
Service
──────────────
Repository
──────────────
ElasticSearch
```

시스템을 여러 Layer(층)로 나누고 위에서 아래로, 즉 단방향으로만 의존하도록 설계한다.

* Service → Repository 의존은 가능하지만 Repository → Service 의존은 하면 안 된다.
* Controller에는 service를 호출하는 것 외의 비즈니스 로직을 넣으면 안 된다.

### Bean 어노테이션 정의

* 레이어별 역할에 맞는 스프링 빈 어노테이션을 사용한다. (예: controller - @Controller)
* /config 폴더 안의 빈(bean)들은 @Configuration을 사용한다.
* 특정 레이어에 속하지 않는 클래스에는 @Component를 사용한다.

### 디렉토리 구조

```
src/
├── main/                    
│    └── java/               
│       ├── api/                                  # API 개발  
│       ├── config/                               # 설정 Bean
│       └── egovframework.javaservice.esframework # es 프레임워크
```

### 기능별 디렉토리 구조

새로운 API를 만들 때 아래 구조를 따라야 한다.

```
reportperformance/          
│    ├── controller/               
│    ├── model/
│       ├── entity/       
│       ├── dto/          
│       └── vo/           
│    └── service/                            
```

* API를 새로 만들 때는 가급적 신규 엔티티를 추가하지 말고 `AlmIssueEntity`를 활용해서 문서를 조회한다.

---

## API 개발 패턴

이 패턴들은 클로드에게 코딩을 맡길 때 프롬프트에 같이 명시하면 된다.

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

---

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

---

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

---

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

## No Record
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

---

### 설명 변수 패턴

복잡한 값이나 의미 있는 결과를 이름 있는 변수로 분리해서 의도를 드러낸다.

```java
@Override
public String createWiki(WikiDTO wikiDTO) {
    WikiEntity savedEntity = esCommonRepositoryWrapper.save(wikiDTO.createEntity());
    return savedEntity.generateIdWithVersion();
}
```

---

### 객체 생성 / 변환 패턴 가이드

#### 1. Static Factory Pattern (VO 내부 생성)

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

#### 4. 금지 규칙

* Service에 변환 로직을 직접 작성하지 않는다.
* 동일한 변환 로직을 여러 곳에 중복 작성하지 않는다.
* VO 생성 로직을 Controller에 두지 않는다.

---

#### 5. 권장 네이밍

* VO 내부

    * fromEntity
    * of
    * create

* Converter

    * toVO
    * toDTO
    * from

---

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

---

### includeFields 작성 규칙

* `includeFields`를 작성하기 전에 반드시 `AlmIssueEntityAndQuery.md`의 Index Mapping을 확인한다.
* 매핑에 정의된 필드 경로를 정확히 사용해야 한다. 경로가 틀리면 데이터가 있어도 반환되지 않는다.
* 필드 타입은 `AlmIssueEntityAndQuery.md`의 Index Mapping을 직접 읽어 확인하고 경로를 결정한다.
* 멀티 필드(`text + keyword`)인 경우 `.keyword` 또는 `.text` 등 서브필드를 명시하지 않으면 데이터가 반환되지 않을 수 있다. 매핑을 확인하여 정확한 서브필드 경로를 사용한다.
* 중첩 필드는 점 표기법으로 접근한다. (예: `"priority.priority_name"`, `"cReqProperty.cReqPriorityName"`)
* 매핑에 존재하지 않는 필드는 추가하지 않는다.