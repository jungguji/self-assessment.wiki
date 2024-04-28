Welcome to the self-assessment wiki!

# 자기평가 서비스

- 자기가 보낸 하루를 자기자신이 평가할 수 있는 서비스

## 핵심기능

1. 분단위 기간 설정 가능
2. 설정한 기간의 할일 기록
3. 기록에 대한 자기평가
	1. 점수로 표기 1 ~ 10 점
	2. 코멘트 작성
4. 일, 주, 월, 년 단위 평가
	1. 하루에 평가한 자기평가에 따른 평균 점수 산출하여 보여줌
	2. 기록과 상관없이 자기자신이 평가 가능
5. 비교 기능
	1. 전일, 전주, 전월, 전년
	2. yoy, qoq, mom, ytd, mtd

---

## DDL
```ddl
CREATE TABLE users (
  id UNSIGNED INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE activities (
  id UNSIGNED INT AUTO_INCREMENT PRIMARY KEY,
  user_id UNSIGNED INT NOT NULL,
  date DATE NOT NULL,
  start_time DATETIME NULL,
  end_time DATETIME NULL,
  description TEXT,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE TABLE evaluations (
  id UNSIGNED INT AUTO_INCREMENT PRIMARY KEY,
  activity_id UNSIGNED INT NOT NULL,
  score UNSIGNED TINYINT NOT NULL CHECK (score BETWEEN 1 AND 10),
  comment TEXT,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP
  FOREIGN KEY (activity_id) REFERENCES Activities(id)
);

-- 일단위 평가 저장 테이블
CREATE TABLE daily_evaluations (
  id UNSIGNED INT AUTO_INCREMENT PRIMARY KEY,
  user_id UNSIGNED INT NOT NULL,
  date DATE NOT NULL,
  score FLOAT NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY uk_daily_evaluations (user_id, date),
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- 주단위 평가 저장 테이블
CREATE TABLE weekly_evaluations (
  id UNSIGNED INT AUTO_INCREMENT PRIMARY KEY,
  user_id UNSIGNED INT NOT NULL,
  week_start_date DATE NOT NULL,  -- 주의 첫 번째 날 (월요일)
  score FLOAT NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY uk_weekly_evaluations (user_id, week_start_date),
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- 월단위 평가 저장 테이블
CREATE TABLE monthly_evaluations (
  id UNSIGNED INT AUTO_INCREMENT PRIMARY KEY,
  user_id UNSIGNED INT NOT NULL,
  month DATE NOT NULL,
  score FLOAT NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY uk_monthly_evaluations (user_id, month),
  FOREIGN KEY (user_id) REFERENCES users(user_id),
);

-- 년단위 평가 저장 테이블
CREATE TABLE yearly_evaluations (
  id UNSIGNED INT AUTO_INCREMENT PRIMARY KEY,
  user_id UNSIGNED INT NOT NULL,
  year DATE NOT NULL,
  score FLOAT NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY uk_yearly_evaluations (user_id, year),
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- 일단위 평가 그룹 테이블
create table daily_evaluations_group (
  evaluation_id UNSIGNED INT not null,
  daily_evaluation_id UNSIGNED INT not null,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (evaluation_id, daily_evaluation_id)
  FOREIGN KEY (evaluation_id) REFERENCES evaluations(id)
  FOREIGN KEY (daily_evaluation_id) REFERENCES daily_evaluations(id)
);

-- 주 단위 평가 그룹 
CREATE TABLE weekly_evaluations_group (
  evaluation_id INT UNSIGNED NOT NULL,
  weekly_evaluation_id INT UNSIGNED NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (evaluation_id, weekly_evaluation_id),
  FOREIGN KEY (evaluation_id) REFERENCES evaluations(id),
  FOREIGN KEY (weekly_evaluation_id) REFERENCES Weekly_Evaluations(id)
);

-- 월 단위 평가 그룹 
CREATE TABLE monthly_evaluations_group (
  evaluation_id INT UNSIGNED NOT NULL,
  monthly_evaluation_id INT UNSIGNED NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (evaluation_id, monthly_evaluation_id),
  FOREIGN KEY (evaluation_id) REFERENCES evaluations(id),
  FOREIGN KEY (monthly_evaluation_id) REFERENCES monthly_evaluations(id)
);

-- 연 단위 평가 그룹 
CREATE TABLE yearly_evaluations_group (
  evaluation_id INT UNSIGNED NOT NULL,
  yearly_evaluation_id INT UNSIGNED NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (evaluation_id, yearly_evaluation_id),
  FOREIGN KEY (evaluation_id) REFERENCES evaluations(id),
  FOREIGN KEY (yearly_evaluation_id) REFERENCES yearly_evaluations(id)
);
```

### ER-D

```mermaid
erDiagram
    USERS ||--o{ ACTIVITIES : "has"
    USERS ||--o{ DAILY_EVALUATIONS : "has"
    USERS ||--o{ WEEKLY_EVALUATIONS : "has"
    USERS ||--o{ MONTHLY_EVALUATIONS : "has"
    USERS ||--o{ YEARLY_EVALUATIONS : "has"
    ACTIVITIES ||--o{ EVALUATIONS : "is involved in"
    EVALUATIONS ||--o{ DAILY_EVALUATIONS_GROUP : "includes"
    DAILY_EVALUATIONS ||--o{ DAILY_EVALUATIONS_GROUP : "is part of"
    DAILY_EVALUATIONS_GROUP ||--o{ WEEKLY_EVALUATIONS_GROUP : "includes"
    WEEKLY_EVALUATIONS ||--o{ WEEKLY_EVALUATIONS_GROUP : "is part of"
    WEEKLY_EVALUATIONS_GROUP ||--o{ MONTHLY_EVALUATIONS_GROUP : "includes"
    MONTHLY_EVALUATIONS ||--o{ MONTHLY_EVALUATIONS_GROUP : "is part of"
    MONTHLY_EVALUATIONS_GROUP ||--o{ YEARLY_EVALUATIONS_GROUP : "includes"
    YEARLY_EVALUATIONS ||--o{ YEARLY_EVALUATIONS_GROUP : "is part of"

    USERS {
        int id PK "Primary Key"
        string username "User's name"
        string email "Unique email"
        string password "User's password"
        datetime created_at "Account creation timestamp"
        datetime updated_at "Last update timestamp"
    }

    ACTIVITIES {
        int id PK "Primary Key"
        int user_id FK "Foreign Key to USERS"
        date date "Date of activity"
        datetime start_time "Activity start time"
        datetime end_time "Activity end time"
        string description "Activity description"
        datetime created_at "Creation timestamp"
        datetime updated_at "Last update timestamp"
    }

    EVALUATIONS {
        int id PK "Primary Key"
        int activity_id FK "Foreign Key to ACTIVITIES"
        tinyint score "Score (1-10)"
        string comment "Evaluation comment"
        datetime created_at "Creation timestamp"
        datetime updated_at "Last update timestamp"
    }

    DAILY_EVALUATIONS {
        int id PK "Primary Key"
        int user_id FK "Foreign Key to USERS"
        date date "Date of evaluation"
        float score "Score"
        datetime created_at "Creation timestamp"
        datetime updated_at "Last update timestamp"
    }

    WEEKLY_EVALUATIONS {
        int id PK "Primary Key"
        int user_id FK "Foreign Key to USERS"
        date week_start_date "Start date of the week"
        float score "Score"
        datetime created_at "Creation timestamp"
        datetime updated_at "Last update timestamp"
    }

    MONTHLY_EVALUATIONS {
        int id PK "Primary Key"
        int user_id FK "Foreign Key to USERS"
        date month "Month of evaluation"
        float score "Score"
        datetime created_at "Creation timestamp"
        datetime updated_at "Last update timestamp"
    }

    YEARLY_EVALUATIONS {
        int id PK "Primary Key"
        int user_id FK "Foreign Key to USERS"
        date year "Year of evaluation"
        float score "Score"
        datetime created_at "Creation timestamp"
        datetime updated_at "Last update timestamp"
    }

    DAILY_EVALUATIONS_GROUP {
        int evaluation_id PK_FK "Foreign Key to EVALUATIONS"
        int daily_evaluation_id PK_FK "Foreign Key to DAILY_EVALUATIONS"
        datetime created_at "Creation timestamp"
        datetime updated_at "Last update timestamp"
    }

    WEEKLY_EVALUATIONS_GROUP {
        int daily_evaluations_group_id PK_FK "Foreign Key to DAILY_EVALUATIONS_GROUP"
        int weekly_evaluation_id PK_FK "Foreign Key to WEEKLY_EVALUATIONS"
        datetime created_at "Creation timestamp"
        datetime updated_at "Last update timestamp"
    }

    MONTHLY_EVALUATIONS_GROUP {
        int weekly_evaluations_group_id PK_FK "Foreign Key to WEEKLY_EVALUATIONS_GROUP"
        int monthly_evaluation_id PK_FK "Foreign Key to MONTHLY_EVALUATIONS"
        datetime created_at "Creation timestamp"
        datetime updated_at "Last update timestamp"
    }

    YEARLY_EVALUATIONS_GROUP {
        int monthly_evaluations_group_id PK_FK "Foreign Key to MONTHLY_EVALUATIONS_GROUP"
        int yearly_evaluation_id PK_FK "Foreign Key to YEARLY_EVALUATIONS"
        datetime created_at "Creation timestamp"
        datetime updated_at "Last update timestamp"
    }
```