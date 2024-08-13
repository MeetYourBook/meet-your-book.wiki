# Specification
- `org.springframework.data.jpa.domain.Specification` 을 사용해 제목, 저자, 출판사 검색 기능을 구현

# 코드 개선
## 1. 가독성 개선
- `Specification`은 specification 객체를 만들 때 가독성이 떨어지는 단점이 존재한다. 
- add, or 하는 부분 때문에 코드가 길어지고, `null` 처리 코드에 의해 가독성이 떨어짐
- 초기 `where` 문을 `null`로 초기화하는 부분도 문제
```java
Specifications<Check> specs = Specifications.where(null);

if (searchRequest.hasTeamCd())
    specs = specs.and(CheckSpecs.teamCd(searchRequest.getTeamCd()));

if (searchRequest.hasPlanDate())
    specs = specs.and(CheckSpecs.planDate(searchRequest.getPlanDate()));

List<Check> checks = checkRepository.findAll(specs);

// 출처: 최범균님 블로그 (https://javacan.tistory.com/entry/Simple-Spec-Builder-for-Spring-Data-Specification-Composition)
```
- `SpecBuilder` 클래스를 정의해 null 체크를 builder에서 처리하도록 변경
- 아래와 같이 메서드 체이닝 방식으로 `Specification`을 생성할 수 있게 됨
```java
private Specification<Book> createBookSpec(BookSearchRequest request) {  
    return SpecBuilder.builder(Book.class)  
        .ifNotNullOr(request.title(), BookSpecs::titleContains)  
        .ifNotNullOr(request.author(), BookSpecs::authorContains)  
        .ifNotNullOr(request.publisher(), BookSpecs::publisherContains)  
        .ifNotNullAnd(request.libraries(), BookSpecs::inLibraries)  
        .toSpec();  
}
```

<br>

## 2. 특정 도서관에 존재하는 책 검색 오류 수정
- `libraries=1, 2, 3`과 같이 도서관 ID로 특정 도서관에 존재하는 책 검색이 가능 (or 조건)
- 도서관 1과 2에 존재하는 책을 검색할 때 `libraries=1`처럼 검색하면 연관된 도서관이 `libraryId=1`인 도서관만 조회되는 문제가 발생
- 기존 코드는 다음과 같다.
	```java
	public static Specification<Book> inLibraries(List<Long> libraryIds) {  
	    return (root, query, criteriaBuilder) -> {  
	        Join<Book, BookLibrary> bookLibraryJoin = root.join("bookLibraries");  
	        return bookLibraryJoin.get("library").get("id").in(libraryIds);  
	    };  
	}
	```
- `findAll` 메서드 실행 시 아래와 같은 쿼리가 발생한다.
	```SQL
	SELECT
	    b1_0.id,
	    ...
	FROM
	    book b1_0 
	LEFT JOIN
	    book_library bl1_0 
	        ON b1_0.id = bl1_0.book_id 
	LEFT JOIN
	    library l1_0 
	        ON l1_0.id = bl1_0.library_id 
	WHERE
	    bl1_0.library_id IN (?)
	```
- JOIN 연산한 뒤 library_id in 연산의 결과가 true인 row만 반환하기 때문에 `library_id IN libraryIds`의 결과가 false인 row는 반환되지 않기 때문에 문제가 발생
- 특정 도서관에 존재하는 책을 검색하는 sub query를 실행하고, 해당 결과의 book_id와 일치하는 book을 조회하는 메인 쿼리를 날리도록 변경
	```java
	public static Specification<Book> inLibraries(List<Long> libraryIds) {  
	    return (root, query, cb) -> {  
	        Subquery<UUID> subquery = query.subquery(UUID.class);  
	        Root<Book> subRoot = subquery.from(Book.class);  
	        Join<Book, BookLibrary> subJoin = subRoot.join("bookLibraries");  
	  
	        subquery.select(subRoot.get("id"))  
	            .where(subJoin.get("library").get("id").in(libraryIds));  
	  
	        query.distinct(true);  
	  
	        return root.get("id").in(subquery);  
	    };  
	}
	```
- 변경 후 다음과 같은 쿼리가 실행됨
	```sql
	SELECT DISTINCT
	    b1_0.id,
	    ...
	    bl1_0.book_id,
	    ...
	    l1_0.id,
	    ...
	    
	FROM
	    book b1_0 
	LEFT JOIN
	    book_library bl1_0 
	        ON b1_0.id = bl1_0.book_id 
	LEFT JOIN
	    library l1_0 
	        ON l1_0.id = bl1_0.library_id 
	WHERE
	    b1_0.id IN (
	        SELECT
	            b3_0.id 
	        FROM
	            book b3_0 
	        JOIN
	            book_library bl2_0 
	                ON b3_0.id = bl2_0.book_id 
	        WHERE
	            bl2_0.library_id IN (?)
	    )
	```
<br>

## 3. N+1 문제 해결
- 책 검색 시 연관된 도서관 정보가 필수로 필요
- 관계 테이블 조인을 위한 쿼리와 Library 테이블 join을 위한 쿼리가 추가로 발생
- 아래와 같이 `@EntityGraph`를 추가해 N+1 문제 해결
	```java
	@EntityGraph(attributePaths = {"bookLibraries", "bookLibraries.library"})  
	List<Book> findAll(Specification<Book> spec);
	```