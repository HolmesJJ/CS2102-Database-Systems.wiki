### 数据库操作
```
## 创建数据库
CREATE DATABASE dbtest
    WITH 
    OWNER = postgres
    ENCODING = 'UTF8'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1;

COMMENT ON DATABASE dbtest
    IS 'This is my first database';

ALTER ROLE postgres IN DATABASE dbtest
    SET application_name TO 'DEFAULT';

## 数据库授权
GRANT CREATE, CONNECT ON DATABASE dbtest TO postgres;
GRANT TEMPORARY ON DATABASE dbtest TO postgres WITH GRANT OPTION;

GRANT TEMPORARY, CONNECT ON DATABASE dbtest TO PUBLIC;

## 修改数据库属性
ALTER DATABASE dbtest WITH CONNECTION LIMIT = 20;

## 删除数据库
DROP DATABASE dbtest
```

### 表，主键，外键操作
```
## 创建students表
CREATE TABLE public.students
(
    id integer NOT NULL,
    name "char",
    module_id integer,
    CONSTRAINT students_pkey PRIMARY KEY (id)
)

## 修改OWNER
ALTER TABLE public.students
    OWNER to postgres;

## 创建transcripts表
CREATE TABLE public.transcripts
(
    id integer NOT NULL,
    module "char",
    score integer,
    CONSTRAINT transcripts_pkey PRIMARY KEY (id)
)

ALTER TABLE public.transcripts
    OWNER to postgres;
```