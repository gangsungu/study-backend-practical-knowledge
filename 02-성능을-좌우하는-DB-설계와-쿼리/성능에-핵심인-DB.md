## 성능에 핵심인 DB

DB 성능은 DB를 쓰는 **모든 서버의 성능**에 영향을 준다.
DB에 부하가 생기면 연결된 모든 서버의 응답 시간이 늘어나고, 그 영향이 다시 클라이언트까지 전해진다.
그래서 DB 성능의 출발점인 **인덱스를 어떻게 설계할지**부터 정리한다.

### 인덱스 설계
+ 일반적인 시스템은 **조회 기능의 실행 비율이 높음**
    - 게시판이라면 대다수는 글을 읽고, 일부만 글을 등록·수정·삭제함
+ 같은 기능이라도 **트래픽 규모**가 다를 수 있음
    - 인기 커뮤니티 게시판과 사내 게시판은 사용자 수도, 새로 쌓이는 글 수도 다름
+ 테이블을 설계할 때는 **조회 패턴과 트래픽 규모**를 함께 고려해야 함
+ 예: 카테고리별로 게시글 목록을 보여주는 쿼리

    ```sql
    select id, category, writerId, title, content from article
    where category = 10 order by id desc limit 20, 10   -- 21번째부터 10개
    ```

#### 사내 공지 게시판이라면
+ 매주 1건 등록 → 1년에 52건, 10년이 지나도 **520건**
+ 직원 1,000명이 글 등록 후 5분 안에 모두 읽는다고 하면
    - 1,000명 ÷ 300초 ≈ **3.3 TPS** (목록 + 본문으로 2번 요청한다고 보면 약 6~7 TPS)
    - 어느 쪽이든 **10 TPS 미만**
+ 데이터도 적고 동시 사용자도 적어서 **풀 스캔해도 문제가 없음**
    - 이 경우 category 컬럼에 굳이 인덱스를 추가할 필요가 없음

#### 인기 커뮤니티 게시판이라면
+ 게시글이 수백만 건 이상 쌓이고 조회 요청도 많음
+ 특정 카테고리 글을 찾으려고 article 테이블을 풀 스캔하면 **조회 성능에 심각한 문제**가 생김
+ 풀 스캔이 생기지 않도록 **조회 패턴을 기준으로** 인덱스를 설계해야 함
    - 이 쿼리라면 `(category, id)` 인덱스가 있으면 **조건 검색과 정렬을 인덱스로 한 번에** 처리함
    - MySQL InnoDB는 세컨더리 인덱스 뒤에 PK를 함께 저장하므로 `(category)` 인덱스만 있어도 `category = ? order by id`는 인덱스 순서대로 읽을 수 있음
+ `limit 20, 10`처럼 OFFSET 방식은 뒤 페이지로 갈수록 앞의 행을 읽고 버리는 양이 늘어남
    - 페이지가 깊어지는 목록이라면 키셋 페이징(`where id < 마지막id`)을 고려함

### 전문 검색 인덱스
+ 제목·본문에 특정 단어가 들어간 글을 찾는 기능은 흔함
+ `LIKE`가 **모두 풀 스캔을 만드는 것은 아님**

    | 조건 | 인덱스 사용 |
    |------|:----------:|
    | `title like '백엔드%'` (앞부분 일치) | 가능 (인덱스 범위 검색) |
    | `title like '%백엔드%'` (중간 포함) | 불가 → 풀 스캔(또는 인덱스 풀 스캔) |

    - "단어가 포함된 글"을 찾으려면 앞에 `%`가 붙으므로 결국 풀 스캔이 됨
+ 해결 방법
    - **검색 엔진**(Elasticsearch, OpenSearch 등)을 따로 두고 검색은 거기서 처리
    - 검색 엔진을 구축·운영하기 어렵다면 **DB의 전문 검색(Full-Text) 기능**을 사용
+ DB별 전문 검색
    - MySQL: `FULLTEXT` 인덱스 + `MATCH ... AGAINST`
        + 기본 파서는 공백 기준으로 단어를 나눠 한국어에 잘 맞지 않음 → **`WITH PARSER ngram`** 을 사용

        ```sql
        create fulltext index ftx_title on article (title) with parser ngram;

        select id, title from article
        where match(title) against('백엔드' in boolean mode);
        ```

    - PostgreSQL: `tsvector` + GIN 인덱스, 부분 문자열 검색은 `pg_trgm` 확장
+ DB 전문 검색은 형태소 분석·검색 순위(랭킹)·동의어 처리 등이 검색 엔진보다 약함
    - 데이터와 검색 요구가 커지면 검색 엔진으로 옮기는 것을 고려함

### 단일 인덱스와 복합 인덱스
+ 사용자 활동 내역을 보관하는 `activityLog` 테이블

    | 컬럼 | 타입 |
    |------|------|
    | id | integer(10) |
    | userId | integer(10) |
    | activityType | varchar(20) |
    | activityDate | date |
    | activityDatetime | timestamp |
    | memo | varchar(200) |

+ 일평균 방문 회원 10만 명 × 평균 5번 활동 → 하루 **50만 건**, 한 달이면 **1,500만 건**

#### 사용자별 일자 조회
```sql
select * from activityLog
where userId = 123 and activityDate = '2024-07-31'
order by activityDatetime desc
```

+ userId를 포함한 인덱스는 반드시 필요함
    - 고민할 점은 **activityDate까지 포함할지**
+ 판단 기준: **사용자 한 명이 가질 수 있는 데이터 양**
    - 1주일에 하루 방문, 평균 5건 활동 → 1년에 260건, 5년이 지나도 약 **1,300건**
    - 이 정도면 `(userId)` **단일 인덱스**로도 문제가 없음
    - 매일 방문해 30번 이상 활동 → 1년이면 **1만 건 이상**
    - 이 정도면 `(userId, activityDate)` **복합 인덱스**가 필요함
+ 정렬까지 인덱스로 처리하고 싶다면 `(userId, activityDate, activityDatetime)`
    - 앞의 두 컬럼이 `=` 조건이므로 세 번째 컬럼 순서대로 이미 정렬되어 있음 → 별도 정렬(`Using filesort`)이 사라짐
    - 다만 하루치 데이터가 적다면 정렬 비용도 작으므로 굳이 늘리지 않아도 됨

#### 통계 조회
```sql
select activityDate, activityType, count(activityType)
from activityLog
where activityDate = '2024-07-28'
group by activityType;
```

+ 풀 스캔을 피하려면 activityDate가 인덱스에 있어야 함
    - 고민할 점은 **activityType까지 포함할지**
    - **쿼리 실행 빈도와 실행 시간**을 보고 결정함
+ `(activityDate)`만 인덱스로 쓰면
    - 해당 일자의 데이터(하루 50만 건)를 인덱스로 찾은 뒤 **실제 행을 모두 읽어야** activityType을 알 수 있음
    - 실행 시간이 10초 이상 걸릴 수 있음
    - 하루 한 번만 실행해서 결과를 별도 테이블에 저장한다면 오래 걸려도 문제 없음
+ 하루 데이터가 수백만 건으로 늘어나면 `(activityDate, activityType)` **복합 인덱스**를 적용함
    - 쿼리에 필요한 컬럼이 모두 인덱스에 있어 **실제 데이터를 읽지 않음** → [커버링 인덱스](#커버링-인덱스-활용하기)
    - 인덱스가 activityType 순서로 정렬되어 있어 `group by`도 정렬 없이 처리됨

#### 복합 인덱스의 컬럼 순서
+ 복합 인덱스는 **앞 컬럼부터 차례로 정렬**되어 있음 (전화번호부의 성 → 이름 순서와 같음)
+ 그래서 **왼쪽 컬럼부터** 조건에 써야 인덱스를 탈 수 있음

    | `(userId, activityDate)` 인덱스 기준 조건 | 인덱스 사용 |
    |------|:----------:|
    | `userId = ?` | 가능 |
    | `userId = ? and activityDate = ?` | 가능 |
    | `activityDate = ?` | 불가 (첫 컬럼이 없음) |

+ 범위 조건(`>`, `<`, `between`, `like 'a%'`)이 나온 컬럼 **뒤의 컬럼**은 검색 범위를 좁히는 데 쓰이지 못함
    - `=` 조건 컬럼을 앞에, 범위 조건 컬럼을 뒤에 둠
+ `(a, b)` 인덱스가 있으면 `(a)` 인덱스는 **중복**임 → 따로 만들 필요 없음

### 선택도를 고려한 인덱스 컬럼 선택
+ 인덱스 컬럼은 보통 **선택도(selectivity)가 높은** 컬럼을 고름
+ 선택도: 전체 행 중에서 컬럼의 **고유한 값이 차지하는 비율** (`고유 값 개수 ÷ 전체 행 수`)
    - 높을수록 고유한 값이 많음 → 조건 하나로 **후보를 많이 걸러냄** → 인덱스 효율이 좋음
    - 고유 값의 개수 자체는 **카디널리티(cardinality)** 라고 부름
    - 문헌에 따라 선택도를 "조건이 선택하는 행의 비율"로 정의하기도 함 (이때는 **낮을수록** 좋음). 용어보다 **"조건으로 얼마나 많이 걸러지는가"** 로 이해하면 헷갈리지 않음

```sql
create table member (
    memberId int not null primary key,
    gender char(1),
    birthyear int,
    ...
);
```

+ gender가 M, F, N 중 하나이고 M = 50만, F = 50만, N = 1,000건이라면

    ```sql
    select * from member
    where gender = 'F' and birthyear = 1900;
    ```

    - gender 인덱스로 F를 찾아도 **50만 건**을 확인해야 함 → 선택도가 낮아 효율이 떨어짐
    - 오히려 인덱스로 50만 번 행을 찾아가는 것보다 **풀 스캔이 더 빠를 수 있어서**, 옵티마이저가 인덱스를 쓰지 않기도 함 (대략 전체의 20~30% 이상을 읽어야 하면 풀 스캔을 고름)

#### 선택도가 낮아도 좋은 인덱스
+ 작업 큐 테이블이 대표적인 예

    ```sql
    create table jobqueue (
        jobid varchar(16) not null primary key,
        status char(1) not null,
        ...
    );
    ```

    - status는 W(waiting), P(progress), C(complete) 세 값만 가짐 → 선택도가 낮음
    - 작업 큐 특성상 대부분은 C이고 W, P는 아주 적음
+ 처리 코드는 **`status = 'W'`인 데이터만 조회**하므로, 인덱스로 소수의 행만 바로 찾을 수 있음
+ 핵심은 컬럼 전체의 선택도가 아니라 **실제로 조회하는 값이 얼마나 적게 걸리는가**
    - 값 분포가 치우친 컬럼은 옵티마이저가 잘못 판단할 수 있음
        + MySQL 8.0은 **히스토그램**(`ANALYZE TABLE ... UPDATE HISTOGRAM ON status`)으로 값 분포를 알려줄 수 있음
    - PostgreSQL은 **부분 인덱스**로 필요한 행만 인덱스에 넣을 수 있음

        ```sql
        create index idx_job_waiting on jobqueue (status) where status in ('W', 'P');
        ```

### 커버링 인덱스 활용하기
+ 쿼리 실행에 필요한 **컬럼을 모두 포함하는** 인덱스
+ `(activityDate, activityType)` 인덱스가 있을 때

    ```sql
    select * from activityLog
    where activityDate = '2024-07-31' and activityType = 'VISIT'
    ```

    - 인덱스로 읽을 행은 빠르게 고르지만, `*`의 나머지 컬럼을 위해 **각 행의 실제 데이터를 읽어야** 함
    - 고른 행이 많을수록 실제 데이터를 찾아가는 랜덤 I/O가 늘어남

    ```sql
    select activityDate, activityType from activityLog
    where activityDate = '2024-07-31' and activityType = 'VISIT'
    ```

    - 필요한 컬럼이 모두 인덱스에 있어 **실제 데이터에 접근하지 않음** → 실행 시간이 줄어듦
+ MySQL InnoDB는 세컨더리 인덱스에 **PK 값이 함께 들어 있음**
    - `select id, activityDate ...`처럼 PK를 함께 조회해도 커버링 인덱스로 처리됨
+ 커버링 인덱스인지는 실행 계획으로 확인
    - MySQL `EXPLAIN`의 `Extra`에 **`Using index`** 가 나오면 커버링 인덱스로 처리된 것
    - PostgreSQL은 `Index Only Scan`
+ `select *`를 습관적으로 쓰면 커버링 인덱스의 이점을 얻을 수 없음 → **필요한 컬럼만 조회**하는 습관이 중요함

### 인덱스는 필요한 만큼 생성하기
+ 효과가 적은 인덱스는 오히려 **성능을 떨어뜨림**
    - 조회는 빨라지지만, 데이터 추가·변경·삭제 때마다 **인덱스도 함께 갱신**해야 해서 쓰기가 느려짐
    - 인덱스도 데이터라서 많아질수록 **메모리와 디스크 사용량**이 늘어남 (버퍼 풀에 올라갈 공간을 나눠 씀)
+ 새 쿼리가 기존 인덱스를 쓰지 못할 때는 인덱스부터 추가하기보다 **요구사항을 조금 바꿀 수 있는지** 먼저 검토함

    ```sql
    create table reservation (
        id bigint not null primary key,
        name varchar(30) not null,
        reserveDate date not null,
        state char(2) not null,
        regDt timestamp not null
    );
    create index idxRdate on reservation (reserveDate);
    ```

    - 예약자 이름으로 조회하면 name 인덱스가 없어서 **풀 스캔**

        ```sql
        select * from reservation
        where name = '예약자 이름'
        order by regDt desc
        ```

    - **예약 일자를 함께 입력**받도록 요구사항을 바꾸면, 기존 `idxRdate` 인덱스로 해당 일자 데이터만 보고 이름을 비교함 → 새 인덱스 없이 풀 스캔을 피함

        ```sql
        select * from reservation
        where reserveDate = '2024-08-09' and name = '고객명'
        ```

+ 이미 만든 인덱스 중 **쓰이지 않는 인덱스**는 정리함
    - MySQL: `sys.schema_unused_indexes`, `sys.schema_redundant_indexes`
    - PostgreSQL: `pg_stat_user_indexes`의 `idx_scan`이 0인 인덱스

### 인덱스를 만들어도 안 타는 경우
+ 인덱스가 있어도 쿼리를 이렇게 쓰면 인덱스를 쓰지 못함

    | 원인 | 인덱스를 못 타는 예 | 바꾼 예 |
    |------|-------------------|--------|
    | 컬럼에 함수·연산 | `where date(regDt) = '2024-08-09'` | `where regDt >= '2024-08-09' and regDt < '2024-08-10'` |
    | 컬럼에 연산 | `where price * 1.1 > 1000` | `where price > 1000 / 1.1` |
    | 타입 불일치 (문자 컬럼에 숫자) | `where phone = 01012345678` | `where phone = '01012345678'` |
    | 앞에 `%`가 붙은 `LIKE` | `where title like '%백엔드'` | 전문 검색 사용 |
    | 복합 인덱스의 첫 컬럼 누락 | `(userId, activityDate)`에 `where activityDate = ?` | 조건에 userId 추가 또는 인덱스 재설계 |

+ 인덱스를 추가했다면 **`EXPLAIN`으로 실제로 쓰이는지** 확인함
    - `type`이 `ALL`이면 풀 스캔
    - `key`에 사용한 인덱스, `rows`에 예상 읽기 행 수가 나옴

### 자주 하는 착각
+ "조회하는 컬럼에는 무조건 인덱스를 건다"
    - 데이터가 적고 트래픽이 낮으면 풀 스캔으로 충분함. 인덱스는 쓰기 비용과 저장 공간을 씀
+ "`LIKE`는 무조건 풀 스캔이다"
    - `'abc%'`처럼 앞부분 일치는 인덱스를 탐. 앞에 `%`가 붙을 때 인덱스를 못 씀
+ "선택도가 낮은 컬럼은 인덱스로 쓰면 안 된다"
    - 작업 큐의 status처럼 **조회하는 값이 소수**라면 좋은 인덱스가 됨
+ "인덱스가 있으면 옵티마이저가 반드시 쓴다"
    - 읽을 행이 많으면 풀 스캔이 더 싸다고 판단해 인덱스를 무시함. 함수·타입 변환이 있어도 못 씀
+ "`(a, b)` 복합 인덱스는 `b` 조건만으로도 쓸 수 있다"
    - 왼쪽 컬럼부터 써야 함. `b`만으로는 범위를 좁히지 못함
+ "인덱스를 많이 만들수록 빠르다"
    - 쓰기마다 모든 인덱스를 갱신해야 해서 쓰기가 느려지고, 메모리도 나눠 씀
+ "인덱스 추가가 유일한 해결책이다"
    - 요구사항을 조금 바꿔 **기존 인덱스를 쓰게** 만드는 방법도 있음

### 관련 문서
+ DB가 느려지면 연결된 서버 전체가 느려지는 이유는 [병목지점과 서버 확장](../01-느려진-서비스-어디부터-봐야-할까/병목지점과-서버-확장.md) 문서 참고
+ 쿼리 실행 시간이 커넥션 풀 처리량에 미치는 영향은 [DB 커넥션 풀](../01-느려진-서비스-어디부터-봐야-할까/DB-커넥션-풀.md) 문서 참고
+ OFFSET 페이징의 문제와 키셋 페이징은 [가비지 컬렉터와 메모리 — OFFSET 페이징과 키셋 페이징](../01-느려진-서비스-어디부터-봐야-할까/가비지-컬렉터와-메모리.md#offset-페이징과-키셋-페이징) 문서 참고
+ 같은 조회를 DB까지 보내지 않는 방법은 [서버 캐시](../01-느려진-서비스-어디부터-봐야-할까/서버-캐시.md) 문서 참고
+ 조인하는 두 컬럼의 타입이 달라 인덱스를 못 타는 경우는 [몇가지 주의사항 — 타입이 다른 컬럼 조인](몇가지-주의사항.md#타입이-다른-컬럼-조인) 문서 참고
+ 인덱스 외에 조회 성능을 높이는 방법은 [미리 집계하기](미리-집계하기.md), [추가적인 조회 성능 개선 방법](추가적인-조회-성능-개선-방법.md) 문서 참고
