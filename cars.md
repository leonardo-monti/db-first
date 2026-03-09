| Column name | Data type      | Attribute           | Index       |
| ----------- | -------------- | ------------------- | ----------- |
| id          | BIGINT         | UNIQUE, NOTNULL, AI | PRIMARY KEY |
| brand       | VARCHAR(50)    | NOT NULL            |             |
| model       | VARCHAR(50)    | NOT NULL            |             |
| km          | INT            | NOT NULL            |             |
| year        | YEAR           | NOT NULL            |             |
| fuel_type   | VARCHAR(20)    | NOT NULL            |             |
| color       | VARCHAR(30)    | NOT NULL            |             |
| price       | DECIMAL (10,2) | NOT NULL            |             |
| services    | TINYINT        | NULL                |             |
| is_incident | BOOLEAN        | NOT NULL            |             |
| desctiption | TEXT           | NULL                |             |
