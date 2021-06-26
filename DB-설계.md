## DB 설계

* RDBMS: ```MySQL```
* DB_NAME: ```trello```
* DB_TABLE_NAMES:
   1. <a href="#lists">lists</a>
   2. <a href="#cards">cards</a>

<br>

## Table
#### lists

| No | 논리명 | 물리명 | 자료형 | Key | Null | Default | 비고 |
|--|--|--|--|--|--|--|--|
| 1 | no | 일련번호 | INT | PK | NOT NULL | | AUTO_INCREMENT |
| 2 | title | 제목 | VARCHAR(50) | | NOT NULL | "EMPTY" | |

#### cards

| No | 논리명 | 물리명 | 자료형 | Key | Null | Default | 비고 |
|--|--|--|--|--|--|--|--|
| 1 | no | 일련번호 | INT | PK | NOT NULL | | AUTO_INCREMENT |
| 2 | list_no | 리스트 일련번호 | INT | FK | NOT NULL | | 리스트 테이블의 PK |
| 3 | content | 내용 | TEXT | | | | |
| 4 | position | 위치 | TINYINT(1) | | NOT NULL | 1 | |

<br>

## ERD
> 조만간 추가될 예정입니다..

![ERD](https://user-images.githubusercontent.com/56839474/123523006-fe820000-d6fb-11eb-8ecd-bb9a2ed4de31.png)

<br>