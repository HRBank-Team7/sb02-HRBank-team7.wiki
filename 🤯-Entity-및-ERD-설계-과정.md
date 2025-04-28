# Entity Diagram
![image](https://github.com/user-attachments/assets/c099cc20-c9e0-4b83-aa0f-2af68105af51)


# 최종 ERD
<img width="1105" alt="Screenshot 2025-04-28 at 10 27 27 AM" src="https://github.com/user-attachments/assets/80af56a6-c53f-4f8a-ab12-81744d564eb0" />


# 비즈니스 규칙 및 제약사항
## 부서 관리 기능
- 부서 필드: id, 이름, 설명, 설립일, createdAt, updatedAt
- 부서를 등록할 수 있다. <- 이름은 중복될 수 없다.
- 부서를 수정할 수 있다. <- 이름은 중복될 수 없다.
- 부서를 삭제할 수있다. <- 소속된 직원이 없어야 한다.e
- 부서 목록을 조회할 수 있다.
  - 이름 또는 설명으로 조회
  - 부분 일치 조건: 예) ‘애자일 어쩌구…” <- “애” 나 “애자”로도 검색 가능
  - 조회 조건이 여러 개면 모든 조건을 만족해야함
  - 페이지네이션 구현
  - 정렬 조건을 1개만 지정할 수 있다.
  - 이전 페이지의 마지막 요소 ID를 활용해 정확한 페이지네이션 구현

## 직원 정보 관리
- 직원 필드: id, 이름, 이메일, 사원 번호, 부서, 직함, 입사일, 상태(재직중, 휴직중, 퇴사), 프로필 이미지, createdAt, updatedAt
- 직원을 등록할 수 있다.
  - 이메일이 중복되면 안된다.
  - 프로필 이미지: 선택 사항, 파일 관리 요구사항 따라 만들어
  - 사원 번호: 자동 부여
  - 상태: 3개중에 기본은 “재직중”으로 초기화
- 직원 정보를 수정할 수 있다.
  - 사원번호 빼고 다 바꿀 수 있다.
  - 이메일은 중복되면 안 된다.
- 직원 정보를 삭제할 수 있다.
  - 직원 삭제할 때 프로필 이미지도 삭제되어야 한다.
  - 퇴사자는 해당 행을 삭제하지말고 상태를 퇴사(회원 상태)로 수정하여야 한다.
- 직원 정보 목록을 조회할 수 있다.
  - 부분 일치 조건: (이름 또는 이메일), 부서, 직함, 사원번호
  - 범위 조건: 입사일
  - 완전 일치 조건: 상태
  - 조회 조건이 여러개면 모든 조건을 만족하여야 한다.
- 직원의 상세 정보를 조회할 수 있다.
  - Id를 사용해 조회.
## 파일 관리
- 파일 메타 정보 필드: id, 파일명, 파일 형식, 크기, createdAt, updatedAt
- 파일을 저장할 수 있다
  - 메타 정보 -> DB, 실제 파일 -> 로컬 디스크
- 파일을 다운로드 할 수 있다.
  - 메타 정보의 id를 통해 파일 다운로드 가능
## 직원 정보 수정 이력 관리
- 직원 정보 수정 이력 필드: id, 유형(직원 추가, 정보 수정, 직원 숙제), 대상 직원 사번, 변경 상세 내용(변경 전, 후), 메모, IP 주소, 시간
- 수정 이력을 등록할 수 있다.
  - 직원 추가, 정보 수정 화면에서 메모 정보 입력값을 “메모”에 입력
  - ‘메모’는 선택적인 값
  - IP 주소는 서버에서 자동 추출
- 수정 이력 목록을 조회할 수 있다.
  - 부분 일치 조건: 대상 직원 사번, 메모, IP 주소
  - 범위 조건: 시간
  - 완전 일치 조건: 유형
  - 조회 조건이 여러개면 모든 조건을 만족하여야 한다.
  - 정렬 및 페이지네이션
    - 여러 정렬 조건 중 선택적으로 1개의 정렬 조건
    - 이전 페이지의 마지막 요소 ID를 활용하여 페이지네이션
    - 변경 상세 내용은 포함하지 않는다.
- 변경 상세 내용을 조회할 수 있다.
  - Id로 조회
## 데이터 백업 관리
- 데이터 백업 이력 필드: id, 작업자, 시작 시간, 종료 시간, 상태(진행중, 완료, 실패, 건너뜀), 백업 파일
- 데이터를 백업 할 수 있다.
1. 데이터 백업 필요 여부를 판단해야 한다.
  - 가장 최근 배치 작업 이후 직원 데이터 변경 -> 해당 데이터는 백업이 필요한 것으로 간주
  - 백업이 필요 없다면 건너뜀 상태로 배치 이력을 저장 -> 프로세스 종료
2. 데이터 백업 필요 시 -> 데이터 백업 이력을 등록해야 한다.
  - 작업자: 요청자의 IP 주소
  - 상태: 진행중으로 설정
3. 실제 데이터 백업 수행
  - 이때 STEP 2에서 등록한 데이터 조회가 가능해야 한다.
  - 전체 직원 정보를 파일 관리 요구사항에 따라 CSV로 저장합니다. <- 압축효율 고려 X
  - 모든 직원을 한번에 처리하면 OOM 발생 <- 적절한 방안 찾아
4-1. 백업 성공시 STEP 2에서 등록한 백업 이력을 아래와 같이 수정
  - 상태: 완료
  - 종료 시간: 현재 시간
  - 백업 파일: 백업 파일 정보
4-2. 백업 실패시 STEP 2에서 등록한 백업 이력을 아래와 같이 수정
  - 상태: 실패
  - 종료 시간: 현재 시간
  - 백업 파일: 에러 로그 파일 정보
- 배치에 의한 데이터 백업
  - 데이터 백업을 일정한 주기(1시간)마다 자동으로 반복.
    - 배치 주기는 애플리케이션 설정을 통해 주입
    - Spring Scheduler활용
  - 작업자(데이터 백업 이력 필드)는 “system”으로 입력
- 데이터 백업 이력 목록 조회
  - 부분 일치 조건: 작업자
  - 범위 조건: 시작 시간
  - 완전 일치 조건: 상태
  - 조회 조건이 여러 개이면 모든 조건을 만족한 결과로 조회
- 정렬 및 페이지네이션
  - 여러 정렬 조건 중 선택적으로 1개의 정렬 조건
  - 이전 페이지의 마지막 요소 ID를 활용하여 페이지네이션
  - 적절한 페이지네이션
## 대시보드 관리
- 대시보드 정보: 총 직원 수, 최근 일주일 수정 이력 건수, 이번달 입사자 수, 마지막 백업 시간, 최근 1년 월별 직원수 변동 추이, 부서별 직원 분포, 직무별 직원 분포
- 각 정보마다 도메인별로 각각의 API가 있음 

# 주요 엔티티 및 속성 정의
엔티티 이름, 필드, 필드 제약조건
## employees
- id : 직원을 식별하는 고유 아이디
- name : 직원 이름
- email : 직원의 고유 이메일
- employee_number : 자동 생성되는 직원 넘버
- department_id : 디비용 부서 식별자
- department_name : 부서 이름
- position: 직함
- hire_date: 입사일
- status: 고용 상태(재직중, 등)
- profile_image_id : 프로필 사진 식별자
- profile_image : 프로필 사진(디???)
- created_at : 직원 정보 생성일
- updated_at : 직원 정보 수정 시간

## departments
- id : 부서를 식별하는 고유 아이디
- name : 부서 이름
- description : 부서 설명
- established_date : 부서 설립일
- created_at : 부서 정보 생성일
- updated_at : 부서 정보 수정일

## files
- id : 파일을 식별하는 고유 아이디
- name : 파일명
- type : 파일 형식
- size : 파일 크기
- created_at : 파일 정보 생성일
- updated_at : 파일 정보 수정일

## employee_change_logs
- id : 직원 수정 이력을 식별하는 고유 아이디
- type : 수정 이력 유형(Created, Updated, Deleted)
- employee_number : 대상 직원 사번
- employee_diffs : 변경 상세 내용(변경 전, 후)
- memo : 직원 수정 이력 메모
- ip_address : 직원 정보를 수정한 ip 주소
- at : 직원 정보 수정 일시

## backups
- id : 데이터 백업을 식별하는 고유 아이디
- worker : 데이터 백업 작업을 하는 작업자 ip 주소, 혹은 system(자동 백업일 경우) 
- started_at : 데이터 백업 시작 시간
- ended_at : 데이터 백업 종료 시간
- status : 데이터 백업 상태(Completed, Failed, Skipped, In_Progress, 기본 값 : Completed)
- file_id : 데이터 백업할 파일 id

# 엔티티별 주요 제약조건
## employees
- id : BIGSERIAL PK
- name : VARCHAR(50) NOT NULL
- email : VARCHAR(50) NOT NULL, UNIQUE
- employee_number : VARCHAR(50) Not Null, UNIQUE
- department_id : BIGINT FK NOT NULL
- position : VARCHAR(100) NOT NULL
- hire_date: TIMESTAMPTZ  NOT NULL
- status: ENUM(ACTIVE, ON_LEAVE, RESIGNED) DEFAULT ‘ACTIVE’
- profile_image_id : BIGINT FK
- created_at : TIMESTAMPTZ  NOT NULL
- updated_at : TIMESTAMPTZ  NOT NULL

## departments
- id : BIGSERIAL PK 
- name : VARCHAR(50) NOT NULL  UNIQUE
- description : TEXT
- established_date : TIMESTAMPTZ NOT NULL
- created_at : TIMESTAMPTZ NOT NULL
- updated_at : TIMESTAMPTZ NOT NULL

## files
- id : BIGSERIAL PK
- name : VARCHAR(100) NOT NULL
- type : VARCHAR(100) NOT NULL
- size : BIGINT NOT NULL
- created_at : TIMESTAMPTZ, NOT NULL
- updated_at : TIMESTAMPTZ, NOT NULL

## employee_change_logs
- id : BIGSERIAL PK
- type : VARCHAR(100) NOT NULL
- employee_number : VARCHAR(50) NOT NULL
- employee_diffs : JSONB
- memo : TEXT
- ip_address : VARCHAR(50) NOT NULL
- at : TIMESTAMPTZ NOT NULL

## backups
- id : BIGSERIAL PK
- worker : VARCHAR(50) NOT NULL
- started_at : TIMESTAMPTZ NOT NULL
- ended_at : TIMESTAMPTZ
- status : ENUM(IN_PROGRESS, COMPLETED, SKIPPED, FAILED) NOT NULL
- file_id : BIGINT

ERD
https://drive.google.com/file/d/1zdz--poJn18wHH92f0rebpGIdig83sGt/view?usp=sharing



# DDL
```SQL
CREATE TABLE files(
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    type VARCHAR NOT NULL,
    size BIGINT NOT NULL,
    created_at timestamptz NOT NULL,
    updated_at timestamptz NOT NULL
);

CREATE TABLE departments (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE,
    description TEXT NOT NULL,
    established_date DATE NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TYPE employee_status AS ENUM('ACTIVE', 'ON_LEAVE', 'RESIGNED');

CREATE TABLE employees(
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(50) NOT NULL UNIQUE,
    employee_number VARCHAR(50) NOT NULL UNIQUE,
    department_id BIGINT NOT NULL,
    position VARCHAR(100) NOT NULL,
    hire_date DATE NOT NULL,
    status employee_status DEFAULT 'ACTIVE',
    profile_image_id BIGINT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_employees_profile_image_id
        FOREIGN KEY (profile_image_id)
            REFERENCES files(id)
            ON DELETE SET NULL,

    CONSTRAINT fk_employees_department_id
        FOREIGN KEY (department_id)
            REFERENCES departments(id)
            ON DELETE RESTRICT
);

CREATE TABLE employee_change_logs (
    id BIGSERIAL PRIMARY KEY,
    type VARCHAR(100) NOT NULL,
    employee_number VARCHAR(50) NOT NULL,
    employee_diffs JSONB,
    memo TEXT,
    ip_address VARCHAR(50) NOT NULL,
    at TIMESTAMPTZ NOT NULL
);

CREATE TYPE backup_status AS ENUM ('IN_PROGRESS', 'COMPLETED', 'SKIPPED', 'FAILED');
CREATE TABLE backups (
    id BIGSERIAL PRIMARY KEY,
    worker VARCHAR(50) NOT NULL,
    started_at TIMESTAMPTZ NOT NULL,
    ended_at TIMESTAMPTZ,
    status backup_status,
    file_id BIGINT,
    CONSTRAINT fk_file
        FOREIGN KEY (file_id)
            REFERENCES files(id)
            ON DELETE SET NULL
);
```
https://drive.google.com/file/d/1gkojIMZDHTWyaqmuVmD-zXJQsWV4mldy/view?usp=sharing
