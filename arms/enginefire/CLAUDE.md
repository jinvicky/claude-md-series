# CLAUDE.md
이 파일은 Java-Service-Tree-Framework-Engine-Fire 모듈을 claude code와 연동해서 개발하기 위한 가이드 문서이다.

## 프로젝트 개요
Java21을 사용하는 Engine-Fire 모듈은 암스 요구사항과 ALM 이슈를 OpenSearch를 통해 수집하고 집계하는 어플리케이션이다.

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
│       ├── api/                                  # API들을 정의  
│       ├── config/                               # Configuration Bean들을 정의
│       └── egovframework.javaservice.esframework # es 프레임워크를 정의
```

# AutoCode (Template Driven)

## 목적
Claude가 단일 입력값을 기반으로 Spring API 코드의 빈 템플릿만 생성하기 위한 규칙이다.
모든 코드는 `${}` 변수 치환 방식으로 생성한다.

---

## 입력 파라미터 정의

```text
${domain}   // 예: Report
```

---

## 내부 파생 규칙

```text
${requestDto} = ${domain}RequestDTO
${vo} = ${domain}VO
${entity} = ${domain}Entity
```

---

## 1. Controller 템플릿

```java
package com.arms.api.${domain}.controller;

import lombok.AllArgsConstructor;
import org.springframework.web.bind.annotation.*;
import java.util.List;

import com.arms.api.${domain}.service.${domain}Service;
import com.arms.api.${domain}.model.dto.${requestDto};
import com.arms.api.${domain}.model.vo.${vo};

@RestController
@RequestMapping("/${domain}")
@AllArgsConstructor
public class ${domain}Controller {

    private final ${domain}Service ${domain}Service;

    @PostMapping("/${domain}")
    public List<${vo}> ${domain}(
        @RequestBody ${requestDto} requestDTO
    ) {
        return ${domain}Service.${domain}(requestDTO);
    }
}
```

---

## 2. Service Interface 템플릿

```java
package com.arms.api.${domain}.service;

import java.util.List;
import com.arms.api.${domain}.model.dto.${requestDto};
import com.arms.api.${domain}.model.vo.${vo};

public interface ${domain}Service {

    List<${vo}> ${domain}(${requestDto} requestDTO);
}
```

---

## 3. Service Impl 템플릿

```java
package com.arms.api.${domain}.service;

import lombok.AllArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.util.List;

import com.arms.api.${domain}.model.dto.${requestDto};
import com.arms.api.${domain}.model.vo.${vo};

@Slf4j
@Service("${domain}Service")
@AllArgsConstructor
public class ${domain}ServiceImpl implements ${domain}Service {

    private final EsCommonRepositoryWrapper<${entity}> esCommonRepositoryWrapper;

    @Override
    public List<${vo}> ${domain}(${requestDto} requestDTO) {

        log.info("요청: {}", requestDTO);

        return List.of();
    }
}
```

---

## 4. Request DTO 템플릿

```java
package com.arms.api.${domain}.model.dto;

import lombok.Getter;
import lombok.Setter;
import lombok.NoArgsConstructor;
import lombok.AllArgsConstructor;
import lombok.ToString;

@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@ToString
public class ${requestDto} extends SearchRequestDTO {

}
```

---

## 5. VO 템플릿

```java
package com.arms.api.${domain}.model.vo;

import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.AllArgsConstructor;
import lombok.Builder;

@Getter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class ${vo} {

}
```

---

## 생성 규칙

Claude는 다음 규칙을 반드시 따른다:

1. 입력은 `${domain}` 하나만 사용한다
2. 나머지 값은 내부 규칙으로 자동 생성한다
3. 템플릿 구조만 생성한다
4. 메서드 내부 로직을 절대 작성하지 않는다
5. 비즈니스 로직, 조건문, 반복문 작성 금지
6. return은 반드시 기본값만 사용 (`List.of()` 등)
7. 추가 필드, 추가 메서드 생성 금지
8. 주석 생성 금지
9. 설명 문장 출력 금지

---

## 결과

Claude는 다음만 생성해야 한다:

* Controller
* Service Interface
* Service Impl
* DTO
* VO

그 외 아무 것도 생성하지 않는다.

---- 
## API 개발 패턴 가이드

### 1. 기본 원칙

- Auto Code를 통해 생성된 템플릿을 기반으로 구현한다.
- 생성된 구조(Controller / Service / Repository)는 변경하지 않는다.
- 비즈니스 로직만 Service 계층에 작성한다.

---

### 2. 엔티티 사용 규칙 (중요)

- 새로운 API를 개발할 때 **신규 문서 엔티티를 생성하지 않는다.**
- 기존 테이블 구조를 재사용하는 것을 원칙으로 한다.

---

### 3. 구현 규칙

- DTO는 요청, VO는 응답 전용으로만 사용한다. Record 타입은 사용하지 않는다.
- 기존 구조를 변경하지 않고 확장하는 방식으로 구현한다.
- 서비스에서 응답을 반환하는 로직은 아래 중 하나를 선택한다. 
#### 1. 지연 빌더 패턴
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

#### 2. 최종 조립 패턴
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

#### 3. 정적 팩토리 패턴 (VO 내부 생성)

* VO 내부에 `static` 메서드로 생성 로직을 정의한다.
* 네이밍은 `from`, `of`, `create`를 사용한다.
* 도메인 지식과 생성 로직을 VO 내부로 캡슐화한다.
* VO와 강하게 연관된 생성 로직은 외부로 분리하지 않는다.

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
---

## 기본 개발 패턴

이 패턴들은 따로 명시하지 않아도 기본적으로 적용한다.

### 생성자 주입
클래스는 기본적으로 롬복 어노테이션 기반의 생성자 주입을 원칙으로 한다.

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
