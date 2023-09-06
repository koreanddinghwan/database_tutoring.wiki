## 22-2학기 프로젝트 예시

- [22-2학기 프로젝트 예시](https://github.com/PreswotLab/preswotlab)

<br>

## 실습 준비하기

### docker 설치하기

- 사용하는 운영체제에 따라 다르게 발생하는 여러가지 이슈를 사전에 차단하고자 `docker`를 사용하고자합니다.

- [window에 docker desktop 설치](https://www.lainyzine.com/ko/article/a-complete-guide-to-how-to-install-docker-desktop-on-windows-10/)
- [mac에 docker desktop 설치](https://docs.docker.com/desktop/install/mac-install/)

<br>

### docker-compose를 사용하기

- docker container를 여러개 만들기 위해 사용하는 툴
- 주어진 docker-compose를 `docker-compose up -d`커맨드를 사용해 올립니다.


<br><br>

## 구조

### mysql

<img width="525" alt="스크린샷 2023-09-06 15 34 25" src="https://github.com/koreanddinghwan/database_tutoring/assets/76278794/fc4e6c17-0ea2-44a1-a2c9-4beaa754f922">  

[mysql docs](https://dev.mysql.com/doc/refman/8.0/en/pluggable-storage-overview.html)

기본적으로 설치되는 mysql프로그램은 크게 2가지로 나눌 수 있다.  
- 실제 데이터를 담고 관리해주는 `mysqld`(데이터베이스 서버)
- 그리고 이 데이터베이스 서버에 접근하는 인터페이스 다양한 종류의 인터페이스들.

이외에도 다양한 프로그램이 있지만, 저도 잘 모르기에 크게 2가지가 있다고 생각하면될듯 싶습니다.

<br>

- Application(e.g 백엔드 서버)와 연결을 관리하는 `Connector`가 서버와 데이터베이스를 연결한다.
    - 아마 예시로 JDBC를 들어주실 것.

<br>

- 강의에서 다루겠지만, 쿼리 파서, 쿼리 옵티마이저,
- 각종 쿼리, 뷰, 트리거, 프로시져를 가진 SQL interface,
- 여러 부분이 모듈화되어 있습니다.

<br>

- mysql의 storage engine은 대부분 InnoDB를 사용하긴 하지만, 특수한 목적에 맞게 다른 스토리지 엔진을 사용할수도 있습니다.

<br>

- 그리고 각 스토리지 엔진은 자신의 특징에 맞게
- File system과 연결/실제 데이터 및 로그파일을 관리합니다.

<br><br>

## 실습 


```sh
mysql -u root -p;
```

### 현재 데이터베이스 확인;

```
show databases;
```


### 사용할 데이터베이스 선택

```
use preswot;
```

### 현재 데이터베이스의 테이블들 확인

```
show tables;
```


### 테이블 생성

```
create table user (
	id int PRIMARY KEY AUTO_INCREMENT,
	name varchar(20),
	age int,
);
```
