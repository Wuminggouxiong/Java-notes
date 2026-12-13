```shell
C:\Program Files\MySQL\MySQL Server 8.4\bin>mysql -h MySQL localhost -u root -p
```

指定本地主机，可以连接

```shell
mysql -u root -p
```

# 结构化查询语言

## `SQL分类`

结构化查询语句（`Structured Query Language`）简称SQL。结构化查询语句分为数据定义语言、数据操作语言、数据查询语言和数据控制语言四大类。

| 名称                | 描述                             | 命令                    |
| ------------------- | -------------------------------- | ----------------------- |
| 数据定义语言（DDL） | 数据库、数据表的创建、修改和删除 | CREATE、ALTER、DROP     |
| 数据操作语言（DML） | 数据的增加、修改和删除           | INSERT、UPDATE、DELETE  |
| 数据查询语言（DQL） | 数据的查询                       | SELECT                  |
| 数据控制语言（DCL） | 用户授权、事务的提交和回滚       | GRANT、COMMIT、ROLLBACK |

## 层级关系：

```mermaid
flowchart TD
    A["MySQL 服务器实例"] --> B1["数据库 lesson"]
    A --> B2["数据库 test"]
    B1 --> C1["数据表 student"]
    B1 --> C2["数据表 course"]
    B2 --> C3["数据表 users"]
```

## 字符集和排序规则

字符集Character Set和排序规则（Collation）是处理文本数据的两个基础概念。

字符集：决定能储存哪些字符、字符如何编码成字节。如`utf8mb4`、`latin1`、`gbk`

排序规则：决定字符串如何比较、排序、是否区分大小写/重音。如`utf8mb4_0900_ai_ci`、`utf8mb4_bin`

一个字符集可以有多个排序规则；排序规则必须属于某个字符集。

常见字符集：

| 字符集             | 说明                                                |
| :----------------- | :-------------------------------------------------- |
| `utf8mb4`          | 完整 UTF-8，支持 1~4 字节，支持 emoji、生僻字，推荐 |
| `utf8` / `utf8mb3` | MySQL 旧别名，最多 3 字节，不支持 emoji，不推荐     |
| `latin1`           | 西欧字符，MySQL 5.7 常见默认                        |
| `gbk`              | 中文编码，旧系统常见                                |

**MySQL 中 `utf8` 通常不是完整 UTF-8，`utf8mb4` 才是完整 UTF-8。** 新项目一般统一用 `utf8mb4`。

对于排序规则，MySQL 5.7 常见默认可能是 `latin1`，所以很多项目会手动改成 `utf8mb4`。

选择建议：

- 字符集：统一用 `utf8mb4`。
- 排序规则：
  - MySQL 8 一般用 `utf8mb4_0900_ai_ci`。
  - MySQL 5.7 兼容可用 `utf8mb4_unicode_ci` 或 `utf8mb4_general_ci`。
  - 需要区分大小写：用 `utf8mb4_bin` 或 `utf8mb4_0900_as_cs`。
  - 中文特殊排序可考虑 `utf8mb4_zh_0900_as_cs`，但一般业务用默认即可。
- 连接字符集也要设为 `utf8mb4`，避免乱码。

### 查看字符集和排序规则

```mysql
SHOW CHARACTER SET;
SHOW COLLATION LIKE 'utf8mb4%';

SHOW VARIABLES LIKE 'character_set%';
SHOW VARIABLES LIKE 'collation%';

SHOW CREATE TABLE users;
SHOW FULL COLUMNS FROM users;
```



## 数据库操作

### CREAT创建数据库

```mysql 
CREATE DATABASE [IF NOT EXISTS] 数据库名称 DEFAULT CHARACTER SET 字符集 COLLATE 排序规则;
```

创建数据库lesson，指定字符集为`GBK`，排序规则`GBK_CHINESE_CI`

```mysql
CREATE DATABASE IF NOT EXISTS lesson DEFAULT CHARACTER SET GBK COLLATE GBK_CHINESE_CI;
```

如果尝试再次创建一次，会出错

```shell
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'STE GBK  COLLATE GBK_CHINESE_CI' at line 1
```

### ALTER修改数据库

```mysql
ALTER DATABASE 数据库名称 CHARACTER SET 字符集 collate 排序规则;
```

修改数据库lesson的字符集为`UTF8`	,排序规则为`UTF8_GENERAL_CI`

```mysql
ALTER DATABASE lesson CHARACTER SET UTF8 COLLATE UTF8_GENERAL_CI;
```

不推荐写 `UTF8` / `UTF8_GENERAL_CI`，MySQL 中通常是 `utf8mb3` 别名，不能存 emoji，且会出现如下 warning。

```mysql
Query OK, 1 row affected, 2 warnings (0.01 sec)
```

### DELETE删除数据库

```mysql
DROP DATABASEE [IF EXISTS] 数据库名称;
```

删除数据库lesson

```mysql
DROP DATABASE IF EXISTS lesson;
```

### SHOW查看数据库

```mysql
SHOW DATABASES;
```

```MYSQL
mysql> SHOW DATABASES
    ->
    -> ;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| lesson             |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.00 sec)
```

### USE使用（切换）数据库

```mysql
USE 数据库名称;
```

```mysql
mysql> USE lesson;
Database changed
```

----

## 列类型

在MySQL中，常用列类型主要分为数值类型、日期时间类型、字符串类型

### 数值类型

| 类型                            | 说明                           | 存储需求           | 有符号范围                                                   | 无符号范围                                                   |
| :------------------------------ | :----------------------------- | :----------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| `TINYINT`                       | 很小整数                       | 1 字节             | -128 ~ 127                                                   | 0 ~ 255                                                      |
| `SMALLINT`                      | 小整数                         | 2 字节             | -32768 ~ 32767                                               | 0 ~ 65535                                                    |
| `MEDIUMINT`                     | 中等整数                       | 3 字节             | -8388608 ~ 8388607                                           | 0 ~ 16777215                                                 |
| `INT` / `INTEGER`               | 普通整数                       | 4 字节             | -2147483648 ~ 2147483647                                     | 0 ~ 4294967295                                               |
| `BIGINT`                        | 大整数                         | 8 字节             | -2⁶³ ~ 2⁶³-1                                                 | 0 ~ 2⁶⁴-1                                                    |
| `FLOAT`                         | 单精度浮点数                   | 4 字节             | -3.402823466E+38 ~ -1.175494351E-38；0；1.175494351E-38 ~ 3.402823466E+38 | 0 ~ 3.402823466E+38                                          |
| `DOUBLE` / `REAL`               | 双精度浮点数                   | 8 字节             | -1.7976931348623157E+308 ~ -2.2250738585072014E-308；0；2.2250738585072014E-308 ~ 1.7976931348623157E+308 | 0 ~ 1.7976931348623157E+308                                  |
| `DECIMAL(M,D)` / `NUMERIC(M,D)` | 定点数（字符串形式），精确存储 | 变长，decimal(m,d) | 取决于 M、D                                                  | 取决于 M、D，decimal(5,2)，表示的最大数字有多少位，保留两位有效数字 |
| `BIT(M)`                        | 位字段                         | 约 `(M+7)/8` 字节  | 1 ≤ M ≤ 64                                                   | 同左                                                         |

### 日期时间类型

| 类型        | 说明                              | 存储需求                        | 格式                             | 有符号范围                                        | 零值                  |
| :---------- | :-------------------------------- | :------------------------------ | :------------------------------- | :------------------------------------------------ | :-------------------- |
| `YEAR`      | 年份                              | 1 字节                          | `YYYY`                           | 1901 ~ 2155，另有 `0000`                          | `0000`                |
| `DATE`      | 日期（年月日）                    | 3 字节                          | `YYYY-MM-DD`                     | 1000-01-01 ~ 9999-12-31                           | `0000-00-00`          |
| `TIME`      | 时间或时间间隔                    | 3 字节                          | `hh:mm:ss[.fraction]`            | -838:59:59 ~ 838:59:59                            | `00:00:00`            |
| `DATETIME`  | 日期 + 时间                       | 5 字节 + 小数秒存储（0~3 字节） | `YYYY-MM-DD hh:mm:ss[.fraction]` | 1000-01-01 00:00:00 ~ 9999-12-31 23:59:59         | `0000-00-00 00:00:00` |
| `TIMESTAMP` | 日期 + 时间（带时区）时间范围更小 | 4 字节 + 小数秒存储（0~3 字节） | `YYYY-MM-DD hh:mm:ss[.fraction]` | 1970-01-01 00:00:01 UTC ~ 2038-01-19 03:14:07 UTC | `0000-00-00 00:00:00` |

### 字符串类型

| 类型         | 说明                       | 存储需求                | 最大长度                                    |
| :----------- | :------------------------- | :---------------------- | :------------------------------------------ |
| `CHAR(M)`    | **固定长度**非二进制字符串 | `M × 字符宽度` 字节     | 255 字符                                    |
| `VARCHAR(M)` | **可变长度**非二进制字符串 | `L + 1` 或 `L + 2` 字节 | 65,535 字节（受行大小限制）                 |
| `TEXT`       | 普通文本                   | `L + 2` 字节            | 65,535 字节（字符数取决于字符集）2^16-1字节 |

> `L` = 实际值的字节长度。`CHAR`、`VARCHAR` 长度以字符为单位，`TEXT` 上限以字节为单位。

### 列类型的修饰属性

| 属性名           | 说明                                                         | 示例                              |
| :--------------- | :----------------------------------------------------------- | :-------------------------------- |
| `ZEROFILL`       | 不足显示宽度时左侧补 0；隐式 `UNSIGNED`；8.0.17 起弃用       | `code INT(5) ZEROFILL`            |
| `NOT NULL`       | 不允许为空                                                   | `name VARCHAR(50) NOT NULL`       |
| `DEFAULT`        | 指定默认值                                                   | `status TINYINT DEFAULT 1`        |
| `AUTO_INCREMENT` | 自动递增，仅整数列，通常用于主键，且不能为空                 | `id INT AUTO_INCREMENT`           |
| `PRIMARY KEY`    | 主键，唯一且非空                                             | `id INT PRIMARY KEY`              |
| `COMMENT`        | 列注释                                                       | `name VARCHAR(50) COMMENT '姓名'` |
| `UNSIGNED`       | 无符号，仅数值类型；范围从 0 开始，正数上限约翻倍。该列不能出现负数 | `age TINYINT UNSIGNED`            |

## 数据表操作

### 数据表类型

数据表类型有`MyISAM`、`InnoDB`、`HEAP`、`BOB`、`CSV`等。其中最常用的就是`MyISAM`和`InnoDB`

`MyISAM`和`InnoDB`的区别：

| 名称       | `MyISAM` | `InnoDB`    |
| ---------- | -------- | ----------- |
| 事物处理   | 不支持   | 支持        |
| 数据行锁定 | 不支持   | 支持        |
| 外键约束   | 不支持   | 支持        |
| 全文索引   | 支持     | 不支持      |
| 表空间大小 | 较小     | 较大，约2倍 |

事务：涉及的所有操作是一个整体，要么都执行，要么都不执行

数据行锁定：一行数据，当一个用户在修改该数据时，可以直接讲该条数据锁定。类似Java中的锁

外键约束：一个主键跑到另外一个表中，在另一个表就叫外键

全文索引：可以在整个文本当中查找

`InnoDB`在查询时效率没有`MyISAM`高。当涉及业务操作以查询居多，修改和删除较少时，可以使用`MyISAM`。当涉及的业务操作经常会有修改和删除操作，使用`InnoDB`

### CREATE创建数据表

字段名也就是通常意义上的列名

```mysql
CREATE TABLE [IF NOT EXISTS] 数据表名称(
	字段名1 列类型(长度) [修饰属性] [键/索引] [注释],
    字段名2 列类型(长度) [修饰属性] [键/索引] [注释],
    字段名3 列类型(长度) [修饰属性] [键/索引] [注释],
    ......
    字段名n 列类型(长度) [修饰属性] [键/索引] [注释]
)[ENGINE=数据表类型][CHARSET=字符集编码][COMMENT=注释]
```

```mysql
CREATE TABLE IF NOT EXISTS student (
	`number` VARCHAR(30) NOT NULL PRIMARY KEY COMMENT '学号，主键',
    name VARCHAR(30) NOT NULL COMMENT '姓名',
    sex TINYINT(1) UNSIGNED DEFAULT 0 COMMENT '性别：0-男 1-女 2-其他',
    score DOUBLE(5,2) UNSIGNED COMMENT '成绩'
) ENGINE=InnoDB CHARSET=UTF8 COMMENT='学生表';
```

### ALTER修改数据表

- 修改表名

  ```mysql
  ALTER TABLE 表名 RENAME AS 新表名;
  ```

- 增加字段

  ```mysql
  ALTER TABLE 表名 ADD 字段名 列类型(长度) [修饰属性] [键/索引] [注释];
  ```

  ```mysql
  ALTER TABLE student ADD phone VARCHAR(11) NOT NULL COMMENT '联系电话';
  ```

- 查看表结构

  ```mysql
  DESC 表名称;
  ```

  ```mysql
  mysql> desc student
      -> ;
  +--------+----------------------+------+-----+---------+-------+
  | Field  | Type                 | Null | Key | Default | Extra |
  +--------+----------------------+------+-----+---------+-------+
  | number | varchar(30)          | NO   | PRI | NULL    |       |
  | name   | varchar(30)          | NO   |     | NULL    |       |
  | sex    | tinyint unsigned     | YES  |     | 0       |       |
  | score  | double(5,2) unsigned | YES  |     | NULL    |       |
  | phone  | varchar(11)          | NO   |     | NULL    |       |
  +--------+----------------------+------+-----+---------+-------+
  5 rows in set (0.00 sec)
  ```

- 修改字段

  ```mysql
  -- MODIFY只能修改字段的修饰属性
  ALTER TABLE 表名 MODIFY 字段名 列类型(长度) [修饰属性] [键/索引] [注释];
  -- CHANGE 可以修改字段的名字以及修饰属性
  ALTER TABLE 表名 CHANGE 字段名 新字段名 列类型(长度) [修饰属性] [键/索引] [注释]; 
  ```

  ```mysql
  ALTER TABLE student MODIFY sex VARCHAR(2) DEFAULT '男' COMMENT '性别：男，女，其他';
  ```

  ```mysql
  mysql> desc student
      -> ;
  +--------+----------------------+------+-----+---------+-------+
  | Field  | Type                 | Null | Key | Default | Extra |
  +--------+----------------------+------+-----+---------+-------+
  | number | varchar(30)          | NO   | PRI | NULL    |       |
  | name   | varchar(30)          | NO   |     | NULL    |       |
  | sex    | varchar(2)           | YES  |     | 男      |       |
  | score  | double(5,2) unsigned | YES  |     | NULL    |       |
  | phone  | varchar(11)          | NO   |     | NULL    |       |
  +--------+----------------------+------+-----+---------+-------+
  5 rows in set (0.00 sec)
  ```

- 删除字段

  ```mysql
  ALTER TABLE 表名 DROP 字段名;
  ```

### DROP删除数据表

```mysql
DROP TABLE [IF EXISTS] 表名;
```

--------

### 整理（多自动增长、主键）

**创建数据库和数据表：**

```mysql
-- 如果数据库不存在，就创建数据库
CREATE DATABASE IF NOT EXISTS exercise DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
-- 使用数据库，切换到当前的数据库
USE exercise;
-- 在数据库中创建数据表
CREATE TABLE IF NOT EXISTS stu_course(
	`number` INT AUTO_INCREMENT PRIMARY KEY NOT NULL COMMENT '课程编号',
    name VARCHAR(20) NOT NULL COMMENT '课程名称',
    score DOUBLE(5,2) NOT NULL COMMENT '学分'
) ENGINE=InnoDB CHARSET=utf8mb4 COMMENT '课程表';
```

解释一下创建数据表的操作：

``number``：列名用反引号包起来，是为了避免和关键字冲突，加上更安全

`INT(11)`：表示整数类型。后面的长度是现实宽度，不影响能存多大的数。MySQL 8.0以后不建议写这个宽度，直接写INT就行

`AUTO_INCREMENT`：自动增长。每插入一条新纪录，这个字段会自动加1，通常用于编号、ID

`PRIMARY KEY`：主键，它的意义是用来唯一标识表中每一行记录的字段

- 这里 `number` 就是主键。它的作用是：每一门课程都有一个独一无二的课程编号。
  比如：

  | number | name  | score |
  | :----- | :---- | :---- |
  | 1      | Java  | 3.00  |
  | 2      | MySQL | 2.50  |
  | 3      | Java  | 4.00  |

  虽然有两门课都叫 `Java`，但它们的 `number` 不一样，所以数据库知道它们是两条不同的记录。

- 主键有几个关键特点：

  - **不能重复**

    - 主键的值在整张表中必须唯一。
    - 不能有两行记录的 `number` 都是 `1`。

  - **不能为空**

    - 主键不能是 `NULL`。
    - 所以你的代码里写了 `NOT NULL`。其实主键本身已经隐含了“不能为空”，再写 `NOT NULL` 是冗余的，但写出来更直观。

  - **一张表只能有一个主键**

    - 一个表只能定义一个主键。
    - 但主键可以由多个字段组合而成，这叫“复合主键”。比如学生选课表可以用 `(学生编号, 课程编号)` 一起做主键。

  - **主键会自动建立索引**

    - 数据库会为主键创建索引。

    - 所以根据主键查数据非常快，比如：

      sql

      ```
      SELECT * FROM stu_course WHERE number = 2;
      ```

      

    - 这比按课程名称查要快，因为名称可能重复，而且没有索引。

`NOT NULL`：不能为空

`COMMENT '课程编号'`：给这个字段加注释，给开发人员看，不影响数据

`ENGINE=InnoDB`：指定表的存储引擎为`InnoDB`。支持事务、行级锁、外键等，是常用的储存引擎

`CHARACTER SET`和`CHARSET`可以相互替换，在表定义结束后的选项中，更倾向写短的

-------

创建表时如果不写字符集和排序规则，表会**继承数据库的默认值**；创建列时如果不写，列会**继承表的默认值**。

所以：

- 数据库已经设成 `utf8mb4`，表**可以不写**，它会自动继承。
- 但表一旦创建，字符集和排序规则就固定了。之后你再改数据库默认值，**已有表不会自动跟着变**。
- 如果表需要和数据库默认不一样，或者你想避免不同环境默认值不一致，就显式写。

现在表已经创建完毕：

```mysql
mysql> show tables
    -> ;
+--------------------+
| Tables_in_exercise |
+--------------------+
| stu_course         |
+--------------------+
1 row in set (0.01 sec)
```

**重命名课程表：**

```mysql
ALTER TABLE stu_course RENAME AS course;
```

**在课程表中添加字段学时（time），类型为整数，长度为3，非空：**

```mysql
ALTER TABLE course ADD `TIME` INT NOT NULL COMMENT '学时';
```

**描述表：**

```mysql
mysql> desc course;
+--------+-------------+------+-----+---------+----------------+
| Field  | Type        | Null | Key | Default | Extra          |
+--------+-------------+------+-----+---------+----------------+
| number | int         | NO   | PRI | NULL    | auto_increment |
| name   | varchar(20) | NO   |     | NULL    |                |
| score  | double(5,2) | NO   |     | NULL    |                |
| TIME   | int         | NO   |     | NULL    |                |
+--------+-------------+------+-----+---------+----------------+
4 rows in set (0.01 sec)
```

**修改表学分类型为浮点数，小数点后面保留一位有效数字，长度为3：**

```mysql
ALTER TABLE course MODIFY score DOUBLE(3,1) NOT NULL COMMENT '学分';
```

**删除表：**

```mysql
DROP TABLE IF EXISTS course;
```

**删除数据库：**

```mysql
DROP DATABASE IF EXISTS exercise;
```

-----

# MySQL数据增删改查

DML插入语句、修改语句、删除语句

DQL查询语句

## DML语句

DML全程为Data Manipulation Language，表示**数据操作语言**。主要体现于对**表数据（不是表）**的增删改操作。因此DML仅包括INSERT、UPDATE和DELETE语句。

### INSERT语句

```mysql
-- 需要注意，VALUES后的字段值必须与表名后的字段名一一对应
INSERT INTO 表名(字段名1,字段名2,...,字段名n) VALUES(字段值1,字段值2,...,字段值n);
-- 需要注意，VALUES后的字段值必与创建表时的字段顺序保持一一对应
INSERT INTO 表名 VALUES(字段值1,字段值2,...,字段值n);

-- 一次性插入多条数据
INSERT INTO 表名(字段名1,字段名2,...,字段名n) VALUES(字段值1,字段值2,...,字段值n),(字段值1,字段值2,...,字段值n),...,(字段值1,字段值2,...,字段值n);
INSERT INTO 表名 VALUES(字段值1,字段值2,...,字段值n),(字段值1,字段值2,...,字段值n),...,(字段值1,字段值2,...,字段值n);
```

```mysql
-- 向课程表中插入数据
INSERT INTO course(`number`, name, score, `time`) VALUES (1, 'Java基础', 4, 40);
INSERT INTO course VALUES (2, '数据库', 3, 20);
INSERT INTO course(`number`, score, name, `time`) VALUES (3, 5, 'Jsp', 40);
INSERT INTO course(`number`, name, score, `time`) VALUES (4, 'Spring', 4, 5), (5, 'Spring Mvc', 2, 5);
INSERT INTO course VALUES (6, 'SSM', 2, 3), (7, 'Spring Boot', 2, 2);
-- 当列为自增长列或者有默认值时，可以不给该列赋值
INSERT INTO course(name, score, `time`) VALUES ('HTML', 4, 20);
```

### UPDATE语句

```mysql
UPDATE 表名 SET 字段名1=字段值1[,字段名2=字段值2,...,字段名n=字段值n] [WHERE 修改条件]
```

#### WHERE条件子句

在Java中，条件的表示通常都是使用关系运算符来表示，在SQL语句中也是一样，使用>,<,>=,<=,!=来表示。不同的是，除此之外，SQL中还可以使用SQL专用的关键字来表示条件，这些事DQL的内容。

在Java中，条件之间的衔接通常都是使用逻辑运算符来表示，在SQL语句中也是一样，但通常使用AND来表示逻辑与，用OR来表示逻辑或

示例

```mysql
WHERE time>20 && time<40; -- 多用and/or来表示
```

#### UPDATE示例

```mysql
UPDATE course SET score=4,`time`=15 WHERE name='数据库';
```

--------

### DELETE和TRUNCATE的区别

- DELETE语句根据条件删除表中数据，而TRUNCATE语句则是将表中数据全部清空；如果DELETE语句要删除表中所有数据，那么在效率上要低于TRUNCATE语句
- 如果表中有自增长列，TRUNCATE语句会重置自增长的计数器，但DELETE语句不会
- TRUNCATE语句执行后，数据无法恢复，而DELETE语句执行后，可以使用事务回滚进行恢复

#### DELETE语句

```mysql
DELETE FROM 表名 [WHERE 删除条件];
```

#### TRUNCATE语句

```mysql
-- 清空表中数据
TRUNCATE [TABLE] 表名;
```

--------



## DQL语句

DQL全程是Data Query Language，表示数据查询语言。体现在数据的查询操作。因此，DQL仅包括SELECT语句。

### SELECT语句

```mysql
SELECT ALL/DISTINCT * | 字段名1 AS 别名1[,字段名2 AS 别名2,...,字段名n AS 别名n] FROM 表名 WHERE 查询条件
```

ALL表示查询所有满足条件的记录，可以省略；DISTINCT表示去掉查询结果中重复的记录

AS可以给数据列、数据表取一个别名

-----------

#### 查看表中所有数据

```mysql
SELECT * FROM course;
```

执行这条命令可以看到刚才插入的7条课程数据，如果number是自增的，最后一条的number会变成8

```mysql
mysql> SELECT * FROM course;
+--------+-------------+-------+------+
| number | name        | score | TIME |
+--------+-------------+-------+------+
|      1 | Java基础    |  4.00 |   40 |
|      2 | 数据库      |  3.00 |   20 |
|      3 | Jsp         |  5.00 |   40 |
|      4 | Spring      |  4.00 |    5 |
|      5 | Spring Mvc  |  2.00 |    5 |
|      6 | SSM         |  2.00 |    3 |
|      7 | Spring Boot |  2.00 |    2 |
|      8 | HTML        |  4.00 |   20 |
+--------+-------------+-------+------+
8 rows in set (0.00 sec)
```

#### 查看特定列的数据

```mysql
SELECT name,score FROM course;
```

```mysql
mysql> SELECT name,score FROM course;
+-------------+-------+
| name        | score |
+-------------+-------+
| Java基础    |  4.00 |
| 数据库      |  3.00 |
| Jsp         |  5.00 |
| Spring      |  4.00 |
| Spring Mvc  |  2.00 |
| SSM         |  2.00 |
| Spring Boot |  2.00 |
| HTML        |  4.00 |
+-------------+-------+
8 rows in set (0.00 sec)
```

#### 带条件查询

```mysql
SELECT * FROM course WHERE score>3;
SELECT * FROM course WHERE name='Java基础';
```

```mysql
mysql> SELECT * FROM course WHERE score>3;
+--------+------------+-------+------+
| number | name       | score | TIME |
+--------+------------+-------+------+
|      1 | Java基础   |  4.00 |   40 |
|      3 | Jsp        |  5.00 |   40 |
|      4 | Spring     |  4.00 |    5 |
|      8 | HTML       |  4.00 |   20 |
+--------+------------+-------+------+
4 rows in set (0.00 sec)
```

```mysql
mysql> SELECT * FROM course WHERE name='Java基础';
+--------+------------+-------+------+
| number | name       | score | TIME |
+--------+------------+-------+------+
|      1 | Java基础   |  4.00 |   40 |
+--------+------------+-------+------+
1 row in set (0.00 sec)
```

#### 排序和限制条数

按学分从高到低排序，只看前三条

```mysql
SELECT * FROM course ORDER BY score DESC LIMIT 3;
```

```mysql
mysql> SELECT * FROM course ORDER BY score DESC LIMIT 3;
+--------+------------+-------+------+
| number | name       | score | TIME |
+--------+------------+-------+------+
|      3 | Jsp        |  5.00 |   40 |
|      1 | Java基础   |  4.00 |   40 |
|      4 | Spring     |  4.00 |    5 |
+--------+------------+-------+------+
3 rows in set (0.00 sec)
```

### 比较操作符（有LIKE）

| 操作符          | 语法                             | 说明                                                         |
| :-------------- | :------------------------------- | :----------------------------------------------------------- |
| `IS NULL`       | 字段名 IS NULL                   | 如果字段的值为NULL，则条件满足                               |
| `IS NOT NULL`   | 字段名 IS NOT NULL               | 如果字段的值不为NULL，则条件满足                             |
| `BETWEEN...AND` | 字段名 BETWEEN 最小值 AND 最大值 | 如果字段的值在最小值与最大值之间（能够取到最小值和最大值），则条件满足 |
| `LIKE`          | 字段名 LIKE '%匹配内容%'         | 如果字段值包含有匹配内容，则条件满足                         |
| `IN`            | 字段名 IN(值1, 值2, ..., 值n)    | 如果字段值在值1,值2, ..., 值n中，则条件满足                  |

%和_都是特殊匹配符号

```mysql
SELECT * FROM course WHERE name IS NOT NULL;
SELECT * FROM course WHERE score BETWEEN 3 AND 5;
-- 假设页面上有两个输入框表示学分的最小值和最大值，而用户只输入了其中一个框的值，下面的写法更贴合开发场景
SELECT * FROM course WHERE score>=3 AND score<=5;
-- 查询课程名包含ing的信息
SELECT * FROM courseWHERE name LIKE '%ing%';-- %表示可能有也可能没有
-- 以ing开始
SELECT * FROM courseWHERE name LIKE 'ing%';
-- 以ing结尾
SELECT * FROM courseWHERE name LIKE '%ing';
-- 查询课程名只有三个字符的课程信息，每条下划线匹配一个字符
SELECT * FROM courseWHERE name LIKE '___';
-- 以S开始且只有三个字符
SELECT * FROM courseWHERE name LIKE 'S__';
-- 查询课程编号1 3 5 的
SELECT * FROM course WHERE `number` IN(1,3,5,10,12);-- 没有10 12就不展示
```

--------

### 分组

准备数据表

```mysql
DROP TABLE IF EXISTS student;
CREATE TABLE student(
    `no` BIGINT(20) AUTO_INCREMENT NOT NULL PRIMARY KEY COMMENT '学号，主键',
    name VARCHAR(20) NOT NULL COMMENT '姓名',
    sex VARCHAR(2) DEFAULT '男' COMMENT '性别',
    age INT(3) DEFAULT 0 COMMENT '年龄',
    score DOUBLE(5,2) COMMENT '成绩'
)ENGINE=InnoDB CHARSET=utf8mb4 COMMENT='学生表';
```

插入测试数据

```mysql
INSERT INTO student(no, name, sex, age, score) VALUES (DEFAULT, '张三', '男', 20, 59);
INSERT INTO student(no, name, sex, age, score) VALUES (DEFAULT, '李四', '女', 19, 62);
INSERT INTO student(no, name, sex, age, score) VALUES (DEFAULT, '王五', '其他', 21, 62);
INSERT INTO student(no, name, sex, age, score) VALUES (DEFAULT, '龙华', '男', 22, 75);
INSERT INTO student(no, name, sex, age, score) VALUES (DEFAULT, '金凤', '女', 18, 80);
INSERT INTO student(no, name, sex, age, score) VALUES (DEFAULT, '张华', '其他', 27, 88);
INSERT INTO student(no, name, sex, age, score) VALUES (DEFAULT, '李刚', '男', 30, 88);
INSERT INTO student(no, name, sex, age, score) VALUES (DEFAULT, '潘玉明', '女', 28, 81);
INSERT INTO student(no, name, sex, age, score) VALUES (DEFAULT, '风飞飞', '其他', 32, 90);
```

查询表

```mysql
mysql> SELECT * FROM student;
+----+-----------+--------+------+-------+
| no | name      | sex    | age  | score |
+----+-----------+--------+------+-------+
|  1 | 张三      | 男     |   20 | 59.00 |
|  2 | 李四      | 女     |   19 | 62.00 |
|  3 | 王五      | 其他   |   21 | 62.00 |
|  4 | 龙华      | 男     |   22 | 75.00 |
|  5 | 金凤      | 女     |   18 | 80.00 |
|  6 | 张华      | 其他   |   27 | 88.00 |
|  7 | 李刚      | 男     |   30 | 88.00 |
|  8 | 潘玉明    | 女     |   28 | 81.00 |
|  9 | 风飞飞    | 其他   |   32 | 90.00 |
+----+-----------+--------+------+-------+
9 rows in set (0.00 sec)
```

#### 分组查询

```mysql
SELECT ALL/DISTINCT * | 字段名1 AS 别名1[,字段名2 AS 别名2,...,字段名n AS 别名n] FROM 表名 WHERE 查询条件 GROUP BY 字段名1,字段名2,...,字段名n;
```

```mysql
-- 从学生表查询成绩在80分以上的学生信息并按性别分组
-- 这段代码会报错SELECT * FROM student WHERE score>80 GROUP BY sex;核心冲突在于SELECT*和GROUP BY在逻辑上打架。
```

注意：`GROUP BY`是为了聚合统计。把多行数据揉在一起，算出一个汇总结果，就是聚合统计

#### 聚合函数

- COUNT()：统计满足条件的数据总条数

  ```mysql
  SELECT COUNT(*) FROM student WHERE score>=80;
  ```

- SUM()：只能用于数值类型的字段或者表达式，计算满足条件的字段值的总和

  ```mysql
  SELECT COUNT(*) totalCount,SUM(score) totalScore FROM student WHERE score>=60;
  ```

- AVG()：只能用于数值类型的字段或者表达式，计算满足条件的字段值的平均值

  ```mysql
  SELECT sex,AVG(score) avgScore FROM student GROUP BY sex;
  ```

  ```mysql
  mysql> SELECT sex,AVG(score) avgScore FROM student GROUP BY sex;
  +--------+-----------+
  | sex    | avgScore  |
  +--------+-----------+
  | 男     | 74.000000 |
  | 女     | 74.333333 |
  | 其他   | 80.000000 |
  +--------+-----------+
  3 rows in set (0.01 sec)
  ```

- MAX()：只能用于数值类型的字段或者表达式，求最大值

  ```mysql
  SELECT MAX(age) FROM student;
  ```

- MIN()：

  ```mysql
  SELECT MIN(age) FROM student;
  ```

#### 分组查询结果筛选

分组查询后如果还需要满足其他条件，则需要HAVING子句实现筛选

```mysql
SELECT ALL/DISTINCT * | 字段名1 AS 别名1[,字段名2 AS 别名2,...,字段名n AS 别名n] FROM 表名 WHERE 查询条件 GROUP BY 字段名1,字段名2,...,字段名n HAVING 筛选条件;
```

示例：从学生表查询年龄在20~30之间的学生信息并按性别分组，找出组内平均分在60以上的组

一般聚合函数＋分组的写法：

```mysql
SELECT sex,AVG(score) avgScore FROM student WHERE age BETWEEN 20 AND 30 GROUP BY sex HAVING AVG(score)>60;;
```

```mysql
mysql> SELECT sex,AVG(score) avgScore FROM student WHERE age BETWEEN 20 AND 30 GROUP BY sex;
+--------+-----------+
| sex    | avgScore  |
+--------+-----------+
| 男     | 74.000000 |
| 其他   | 75.000000 |
| 女     | 81.000000 |
+--------+-----------+
3 rows in set (0.00 sec)
```

关于一些可能的报错：如果我们只是分组而不使用聚合函数，往往会报错。因为GROUP BY后，每个性别只输出一行，那么这一行我需要显示哪个学生的信息呢，多个不同的学生有不同的姓名、学号，故而报错。所以说为什么要用聚合函数，因为它能把多个可能的结果明确压缩在一个分组的行中，不会产生歧义。

```mysql
SELECT * FROM student WHERE age BETWEEN 20 AND 30 GROUP BY sex HAVING AVG(score)>60;
```

这段代码就是非常典型的错误，*和GROUP BY不能共存！

----------

### 排序

```mysql
SELECT ALL/DISTINCT * | 字段名1 AS 别名1[,字段名2 AS 别名2,...,字段名n AS 别名n] FROM 表名 WHERE 查询条件 ORDER BY 字段名1 ASC|DESC,...,字段名n ASC|DESC;
```

ASC升序 DESC降序

示例：从学生表查询年龄在18~30岁之间的学生信息并按成绩从高到低排序，如果成绩相同，则按年龄从小到大排序

```mysql
SELECT * FROM student WHERE age BETWEEN 18 AND 30 ORDER BY score DESC,age ASC;
```

-----

### 分页

```mysql
SELECT ALL/DISTINCT * | 字段名1 AS 别名1[,字段名1 AS 别名1,...,字段名n AS 别名n] FROM 表名 WHERE 查询条件 LIMIT 偏移量,查询条数;
```

示例：从学生表分页查询成绩及格的学生信息，每页显示3条，查询第2页学生信息

```mysql
SELECT * FROM student WHERE score>=60 LIMIT 0,3;
SELECT * FROM student WHERE score>=60 LIMIT 3,3;
SELECT * FROM student WHERE score>=60 LIMIT 6,3;-- 可能有三条，也可能到不了
```

```mysql
mysql> SELECT * FROM student WHERE score>=60 LIMIT 0,3;
+----+--------+--------+------+-------+
| no | name   | sex    | age  | score |
+----+--------+--------+------+-------+
|  2 | 李四   | 女     |   19 | 62.00 |
|  3 | 王五   | 其他   |   21 | 62.00 |
|  4 | 龙华   | 男     |   22 | 75.00 |
+----+--------+--------+------+-------+
3 rows in set (0.00 sec)

mysql> SELECT * FROM student WHERE score>=60 LIMIT 3,3;
+----+--------+--------+------+-------+
| no | name   | sex    | age  | score |
+----+--------+--------+------+-------+
|  5 | 金凤   | 女     |   18 | 80.00 |
|  6 | 张华   | 其他   |   27 | 88.00 |
|  7 | 李刚   | 男     |   30 | 88.00 |
+----+--------+--------+------+-------+
3 rows in set (0.00 sec)

mysql> SELECT * FROM student WHERE score>=60 LIMIT 6,3;-- 可能有三条，也可能到不了
+----+-----------+--------+------+-------+
| no | name      | sex    | age  | score |
+----+-----------+--------+------+-------+
|  8 | 潘玉明    | 女     |   28 | 81.00 |
|  9 | 风飞飞    | 其他   |   32 | 90.00 |
+----+-----------+--------+------+-------+
2 rows in set (0.00 sec)
```

------

# MySQL常用函数

## 常用数学函数

| 函数          | 说明                                                   | 示例                       |
| :------------ | :----------------------------------------------------- | :------------------------- |
| ABS(X)        | 返回X的绝对值。                                        | SELECT ABS(-8);            |
| FLOOR(X)      | 返回不大于X的最大整数。                                | SELECT FLOOR(1.3);         |
| CEIL(X)       | 返回不小于X的最小整数。                                | SELECT CEIL(1.3);          |
| TRUNCATE(X,D) | 返回数值X保留到小数点后D位的值，截断时不进行四舍五入。 | SELECT TRUNCATE(1.2328,3); |
| ROUND(X)      | 返回离X最近的整数，截断时要进行四舍五入                | SELECT ROUND(1.8);         |
| ROUND(X,D)    | 保留X小数点后D位的值，截断时要进行四舍五入。           | SELECT ROUND(1.2323,3);    |
| RAND()        | 返回0~1的随机数。                                      | SELECT RAND();             |
| MOD(N,M)      | 返回N除以M以后的余数。                                 | SELECT MOD(9,2);           |

```mysql
SELECT ABS(-10);
SELECT FLOOR(1.5);-- 1
SELECT FLOOR(-1.5);-- -2
SELECT CEIL(1.2);-- 2
SELECT TRUNCATE(1.23456,3);-- 小数点后三位
SELECT ROUND(1.6);
SELECT ROUND(-2.5);-- -3 先忽略符号四舍五入，再带上符号
SELECT ROUND(1.234567,4);
SELECT RAND();
SELECT MOD(10,3);
```

## 常用字符串函数

| 函数                  | 说明                                                         | 示例                                                   |
| :-------------------- | :----------------------------------------------------------- | :----------------------------------------------------- |
| CHAR_LENGTH(str)      | 计算字符串字符个数。                                         | SELECT CHAR_LENGTH('中国');                            |
| LENGTH(str)           | 返回值为字符串str的长度，单位为字节。                        | SELECT LENGTH('中国');                                 |
| CONCAT(s1,s2, ...)    | 将多个字符串拼接在一起，其中任意一个为 NULL则返回值为NULL。  | SELECT CONCAT('ad','min');                             |
| LOWER(str) LCASE(str) | 将str中的字母全部转换成小写。                                | SELECT LOWER('ABC'); SELECT LCASE('ABC');              |
| UPPER(str) UCASE(str) | 将字符串中的字母全部转换成大写。                             | SELECT UPPER('abc'); SELECT UCASE('abc');              |
| LEFT(s,n) RIGHT(s,n)  | 前者返回字符串s从最左边开始的n个字符 后者返回字符串s从最右边开始的n个字符。 | SELECT LEFT('abcdefg', 5); SELECT RIGHT('abcdefg', 5); |
| LTRIM(s) RTRIM(s)     | 前者返回字符串s，其左边所有空格被删除 后者返回字符串s，其右边所有空格被删除。 | SELECT LTRIM(' abcde '); SELECT RTRIM(' abcde ');      |
| TRIM(s)               | 返回字符串s删除了两边空格之后的字符串。                      | SELECT TRIM(' abcde ');                                |
| REPLACE(s,s1,s2)      | 返回一个字符串，用字符串s2替代字符串s中所有的字符串s1。      | SELECT REPLACE('ababac', 'ab', 'd');                   |
| SUBSTRING(s,n,len)    | 从字符串s中返回一个第n个字符开始 长度为len的字符串。         | SELECT SUBSTRING('abcdef', 2, 3);                      |

```mysql
SELECT CHAR_LENGTH('中国');-- 2计量单位是字符，有两个字
SELECT LENGTH('中国');-- 6计量单位是字节，一个汉字3个字节
SELECT CONCAT('中','华');
SELECT UPPER('abc'),LOWER('ABC');
SELECT LEFT('中华人民共和国',2),RIGHT('中华人民共和国',3);
SELECT LTRIM(' 空格 测试 '),RTRIM(' 空格 测试 '),TRIM(' 空格 测试 ');
SELECT REPLACE('有些字符会被替换','字符','字符串');
SELECT SUBSTRING('康神开播了，真的假的',2,3);
```

综合例子：

```mysql
SELECT COUNT(*) FROM stu WHERE LEFT(class,2)='软工';
SELECT LEFT(class,2),COUNT(*) FROM stu GROUP BY LEFT(class,2);

SELECT * FROM stu WHERE CHAR_LENGTH(`name`)=4;

SELECT * FROM score WHERE MOD(score,10)=0;
```

---

## 日期和时间函数

| 函数                                      | 说明                          | 示例                                                 |
| :---------------------------------------- | :---------------------------- | :--------------------------------------------------- |
| CURDATE() CURRENT_DATE()                  | 返回当前日期                  | SELECT CURDATE();                                    |
| CURTIME() CURRENT_TIME()                  | 返回当前时间                  | SELECT CURTIME();                                    |
| NOW() CURRENT_TIMESTAMP() SYSDATE()       | 返回当前日期和时间            | SELECT NOW();                                        |
| YEAR(d)                                   | 返回日期d中的年               | SELECT YEAR(NOW());                                  |
| MONTH(d)                                  | 返回日期d中的月份值，范围1~12 | SELECT MONTH(NOW());                                 |
| DAYOFMONTH(d)                             | 返回给定日期d是当月的第几天   | SELECT DAYOFMONTH(NOW());                            |
| HOUR(d)                                   | 返回给定日期d的小时数         | SELECT HOUR(NOW());                                  |
| MINUTE(d)                                 | 返回给定日期d的分钟数         | SELECT MINUTE(NOW());                                |
| SECOND(d)                                 | 返回给定日期d的秒数           | SELECT SECOND(NOW());                                |
| ADDDATE(d, n)                             | 返回起始日期d加上n天的日期    | SELECT ADDDATE(NOW(), 3);                            |
| TIMESTAMPDIFF(INTERVAL expr type, d1, d2) | 返回给定日期d1和d2的时间差    | SELECT TIMESTAMPDIFF(YEAR,'2019-10-10','2021-10-1'); |
| DATE_FORMAT(d,f)                          | 返回给定日期格式的字符串      | SELECT DATE_FORMAT(NOW(), '%Y-%m-%d %H:%i:%s');      |

```mysql
SELECT CURRENT_DATE(),CURRENT_TIME(),NOW(),SYSDATE(),CURRENT_TIMESTAMP();
mysql> SELECT CURRENT_DATE(),CURRENT_TIME(),NOW(),SYSDATE(),CURRENT_TIMESTAMP();
+----------------+----------------+---------------------+---------------------+---------------------+
| CURRENT_DATE() | CURRENT_TIME() | NOW()               | SYSDATE()           | CURRENT_TIMESTAMP() |
+----------------+----------------+---------------------+---------------------+---------------------+
| 2026-10-13     | 20:32:20       | 2026-10-13 20:32:20 | 2026-10-13 20:32:20 | 2026-10-13 20:32:20 |
+----------------+----------------+---------------------+---------------------+---------------------+
1 row in set (0.00 sec)

SELECT YEAR(NOW()),MONTH(NOW()),DAYOFYEAR(NOW()),DAYOFMONTH(NOW()),DAYOFWEEK(NOW()),HOUR(NOW()),MINUTE(NOW()),SECOND(NOW());
mysql> SELECT YEAR(NOW()),MONTH(NOW()),DAYOFYEAR(NOW()),DAYOFMONTH(NOW()),DAYOFWEEK(NOW()),HOUR(NOW()),MINUTE(NOW()),SECOND(NOW());
+-------------+--------------+------------------+-------------------+------------------+-------------+---------------+---------------+
| YEAR(NOW()) | MONTH(NOW()) | DAYOFYEAR(NOW()) | DAYOFMONTH(NOW()) | DAYOFWEEK(NOW()) | HOUR(NOW()) | MINUTE(NOW()) | SECOND(NOW()) |
+-------------+--------------+------------------+-------------------+------------------+-------------+---------------+---------------+
|        2026 |           10 |              286 |                13 |                3 |          20 |            35 |             1 |
+-------------+--------------+------------------+-------------------+------------------+-------------+---------------+---------------+
1 row in set (0.00 sec)

SELECT ADDDATE(NOW(),3),ADDDATE(NOW(),-3);

SELECT TIMESTAMPDIFF(DAY,'2026-10-1',NOW());

SELECT DATE_FORMAT(NOW(),'%Y-%m-%d %h:%i:%s');-- 大写的H24小时，小写的12小时
```

```mysql
-- 查询年龄在20岁以上的学生
SELECT * FROM stu WHERE TIMESTAMPDIFF(YEAR,birthday,NOW())>20;

-- 查询今天过生日的学生
SELECT * FROM stu WHERE MONTH(birthday)=MONTH(NOW()) AND DAYOFMONTH(birthday)=DAYOFMONTH(NOW());

-- 查询本周过生日的学生
SELECT RIGHT(DATE_FORMAT(ADDDATE(NOW(),-DAYOFMONTH(NOW())),'%Y-%m-%d'),5);
SELECT RIGHT(DATE_FORMAT(ADDDATE(NOW(),7-DAYOFWEEK(NOW())),'%Y-%m-%d'),5);
SELECT * FROM stu WHERE RIGHT(birthday,5)>RIGHT(DATE_FORMAT(ADDDATE(NOW(),-DAYOFMONTH(NOW())),'%Y-%m-%d'),5) AND RIGHT(birthday,5)<=RIGHT(DATE_FORMAT(ADDDATE(NOW(),7-DAYOFWEEK(NOW())),'%Y-%m-%d'),5);
```

--------

## 条件判断函数

### IF(条件,表达式1,表达式2)

如果条件满足执行1，否则执行2

```mysql
SELECT id,stu_name,course,IF(score>=60,'及格','不及格') SCORE FROM score;
```

### IFNULL(字段,表达式)

字段值为空，则使用表达式，否则使用字段值

```mysql
SELECT id,stu_name,course,IFNULL(score,'缺考') score FROM score;
```

### CASE...WHEN语句

如果条件1 满足，用表达式1，2满足用2。。。否则用n。相当于多重额，if else语句

```mysql
CASE WHEN 条件1 THEN 表达式1 [WHEN 条件2 THEN 表达式2...] ELSE 表达式 n END
```

示例

```mysql
SELET stu_name,course,(CASE WHEN (course='Java') THEN score ELSE 0 END) Java FROM score;
```

----------

## 其它函数

### 数字格式化函数

FORMAT(X,D)，将数字X格式化，将X保留到小数点后D位，截断时要进行四舍五入

```mysql
mysql> SELECT FORMAT(-2,5,0);
+----------------+
| FORMAT(-2,5,0) |
+----------------+
| -2.00000       |
+----------------+
1 row in set, 1 warning (0.00 sec)
```

### 系统信息函数

| 函数                                | 说明               | 示例                                |
| :---------------------------------- | :----------------- | :---------------------------------- |
| VERSION()                           | 获取数据库的版本号 | SELECT VERSION();                   |
| CONNECTION_ID()                     | 获取服务器的连接数 | SELECT CONNECTION_ID();             |
| DATABASE() SCHEMA()                 | 获取当前数据库名   | SELECT DATABASE(); SELECT SCHEMA(); |
| USER() SYSTEM_USER() SESSION_USER() | 获取当前用户名     | SELECT USER();                      |
| CURRENT_USER() CURRENT_USER         | 获取当前用户名     | SELECT CURRENT_USER;                |
| VERSION()                           | 获取数据库的版本号 | SELECT VERSION();                   |
| CONNECTION_ID()                     | 获取服务器的连接数 | SELECT CONNECTION_ID();             |
| DATABASE() SCHEMA()                 | 获取当前数据库名   | SELECT DATABASE(); SELECT SCHEMA(); |

--------

# 多表查询

## 表与表之间关系

数据表是用来描述实体信息的，比如可以使用数据表来描述学生信息，也可以用数据表来描述班级信息，这样就会存在学生表和班级表，而学生显然是属于班级的，这就是关系。

这种关系称为表与表之间的关系。数据库通过主外键关联关系来体现表与表之间的关联关系

**学生表**

| 学号 | 姓名 | 性别 | 年龄 |
| :--- | :--- | :--- | :--- |
| 1    | 张华 | 男   | 20   |
| 2    | 李刚 | 男   | 21   |
| 3    | 肖琳 | 女   | 20   |
| 4    | 赵宇 | 女   | 22   |

**班级表**

| 编号 | 名称 | 年级   |
| :--- | :--- | :----- |
| 1    | 1班  | 2021级 |
| 2    | 2班  | 2021级 |
| 3    | 3班  | 2021级 |

如图所示，此时学生表和班级表并没有任何关系，然而实际上学生和班级是存在归属关系。可以在学生表中添加一个字段，表名该学生所属班级，该字段值使用的是班级表中的主键，在学生表中称之为外键。这样学生表中的所属班级（外键）与班级表中的编号（主键）就产生关联关系，这种关联关系称为主外键关联关系。

**新学生表**

| 学号 | 姓名 | 性别 | 年龄 | 所属班级 |
| :--- | :--- | :--- | :--- | :------- |
| 1    | 张华 | 男   | 20   | 1        |
| 2    | 李刚 | 男   | 21   | 2        |
| 3    | 肖琳 | 女   | 20   | 1        |
| 4    | 赵宇 | 女   | 22   | 3        |

### 主外键关联关系的定义

```mysql
DROP TABLE IF EXISTS class;
CREATE TABLE class(
	id INT(11) AUTO_INCREMENT NOT NULL COMMENT '班级编号',
    name VARCHAR(30) NOT NULL COMMENT '班级名称',
   	grade VARCHAR(30) NOT NULL COMMENT '年级',
    PRIMARY KEY(id)
) ENGINE=INNODB CHARSET=utf8mb4 COMMENT='班级表';

DROP TABLE IF EXISTS stu;
CREATE TABLE stu(
	number BIGINT(20) AUTO_INCREMENT NOT NULL COMMENT '学号',
    name VARCHAR(30) NOT NULL COMMENT '姓名',
   	sex VARCHAR(2) NOT NULL DEFAULT '男' COMMENT '性别',
    age TINYINT(3) UNSIGNED DEFAULT 0 COMMENT '年龄',
    class_id INT(11) NOT NULL COMMENT '所属班级',
    PRIMARY KEY(number),
    FOREIGN KEY (class_id) REFERENCES class(id)
) ENGINE=INNODB CHARSET=utf8mb4 COMMENT='学生表';
```

### 约束

#### **主键约束**

```mysql
-- 添加主键约束，保证数据唯一性
ALTER TABLE 表名 ADD PRIMARY KEY(字段名1,字段名2,...,字段名n);
-- 删除主键约束
ALTER TABLE 表名 DROP PRIMARY KEY;
```

#### **外键约束**

```mysql
-- 添加外键约束
ALTER TABLE 表名1 ADD CONSTRAINT 添加约束的外键名称 FOREIGN KEY(表名1的字段名) REFERENCES 表名2(表名2的字段名); -- 添加约束
-- 删除外键约束
DROP TABLE 表名 DROP FOREIGN KEY 外键名称; -- 一个表可能有多个外键
```

```mysql
ALTER TABLE stu 
ADD CONSTRAINT AOE FOREIGN KEY (class_id) REFERENCES class(id);
```

(解释：在 `stu` 表中添加名为 `AOE` 的约束，将本表的 `class_id` 字段作为外键，关联到 `class` 表的 `id` 字段。)

也就是说添加外键约束并不能自动添加字段，必须在已有基础上创建关联.

#### **唯一约束**

给表里的某个字段（或几个字段的组合）定规矩：这一列的数据，每个人都必须不一样，不能出现重复的值

```mysql
-- 为字段添加唯一约束
ALTER TABLE 表名 ADD CONSTRAINT 约束名称 UNIQUE(字段名1,字段名2,...,字段名n);
-- 删除字段唯一约束
ALTER TABLE 表名 DROP KEY 约束名称;
```

如果一开始没有约束，已有数据重复，现在再次添加唯一约束会怎么样：这会直接报错。

唯一约束允许有多个NULL值，但不允许出现重复数据，若出现重复，必须手动调整干净再创建唯一约束

#### 非空约束

```mysql
-- 为字段添加非空约束
ALTER TABLE 表名 MODIFY 字段名 列类型 NOT NULL;
-- 删除字段非空约束
ALTER TABLE 表名 MODIFY 字段名 列类型 NULL;
```

#### 默认值约束

```mysql
-- 为字段添加默认值
ALTER TABLE 表名 ALTER 字段名 SET DEFAULT 默认值;
-- 删除字段的默认值
ALTER TABLE 表名 ALTER 字段名 DROP DEFAULT;
```

#### 自增约束

```mysql
-- 为字段添加自增约束
ALTER TABLE 表名 MODIFY 字段名 列类型 AUTO_INCREMENT;
-- 为字段删除自增约束
ALTER TABLE 表名 MODIFY 字段名 列类型;
```

-----

## 索引

在关系数据库中，索引是一种单独的、物理的对数据库表中一列或多列的值进行排序的一种存储结构，它是表中一列或多列值的集合和相应的指向表中物理标识这些值的数据页的逻辑指针清单

**索引的作用：**

- 保证数据的准确性
- 提高检索速度
- 提高系统性能

**索引的类型：**

- 唯一索引（UNIQUE）：不可以出现相同的值，可以有NULL值
- 普通索引（INDEX）：允许出现相同的索引内容
- 主键索引（PRIMARY KEY）：不允许出现相同的值
- 全文索引（FULLTEXT INDEX）：可以针对值中某个单词，但效率不敢恭维
- 组合索引：实质上是将多个字段建到一个索引里，**列值的组合必须唯一**

### 索引创建、查看、删除

```mysql
-- 创建索引
ALTER TABLE 表名 ADD INDEX 索引名称(字段名1,字段名2,...,字段名n);
-- 创建全文索引
ALTER TABLE 表名 ADD FULLTEXT 索引名称(字段名1,字段名2,...,字段名n);
-- 查看索引
SHOW INDEX FROM 表名;
-- 删除索引
ALTER TABLE 表名 DROP INDEX 索引名称;
```

### 使用索引注意事项

- 虽然索引大大提高了查询速度，但是也会降低更新表的速度，比如对表进行INSERT，UPDATE和DELETE操作，此时，数据库不仅要保存数据，还要保存一下索引文件
- 建立索引会占用磁盘空间的索引文件。如果索引创建过多（尤其是在字段多、数据量大的表上创建索引），就会导致索引文件过大，这样反而会降低数据库性能。因此，索引要建立在经常进行查询操作的字段上
- 不要在列上进行运算（包括函数运算），这会忽略索引的使用
- 不建议使用like操作，如果非使用不可，注意正确的使用方式。`like '%查询内容%'`不会使用索引，而`like '查询内容%'`可以使用索引
- 避免使用`IS NULL`、`NOT IN`、`<`、`>`、`!=`、`OR`操作，这些操作都会忽略索引而进行全表扫描

------

## 多表查询

### 笛卡尔积

表示两个集合相乘的结果

```mysql
A = {1, 2, 3},B = {x, y}
            B
          x         y
       ┌─────────┬─────────┐
    1  │  (1,x)  │  (1,y)  │
       ├─────────┼─────────┤
A   2  │  (2,x)  │  (2,y)  │
       ├─────────┼─────────┤
    3  │  (3,x)  │  (3,y)  │
       └─────────┴─────────┘
       
A × B = { (1,x), (1,y),
          (2,x), (2,y),
          (3,x), (3,y) }
```

### 内连接

内连接相当于在笛卡尔积的基础上加上了连接条件。当没有连接条件时，内连接上升为笛卡尔积

```mysql
SELECT 字段名1,字段名2,...,字段名n FROM 表1 [INNER] JOIN 表2 [ON 连接条件];

SELECT 字段名1,字段名2,...,字段名n FROM 表1,表2 [WHERE 关联条件 AND 查询条件];
```

-----

建表

```mysql
USE exercise;

-- 先删子表,再删父表
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS customers;

-- ============================================
-- 建表
-- ============================================
CREATE TABLE customers (
  customer_id   INT PRIMARY KEY AUTO_INCREMENT,
  customer_name VARCHAR(50) NOT NULL,
  city          VARCHAR(50),
  register_date DATE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE orders (
  order_id    INT PRIMARY KEY AUTO_INCREMENT,
  customer_id INT,                       -- 允许 NULL:游客订单
  amount      DECIMAL(10,2),
  order_date  DATE,
  status      VARCHAR(20),
  INDEX idx_customer (customer_id),      -- 连接列上建索引,很重要
  CONSTRAINT fk_orders_customer
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 放开递归深度(默认 1000,不够用)
SET SESSION cte_max_recursion_depth = 20000;

-- ============================================
-- 造数据:2000 个客户
-- ============================================
INSERT INTO customers (customer_name, city, register_date)
WITH RECURSIVE n AS (
  SELECT 1 AS i
  UNION ALL
  SELECT i + 1 FROM n WHERE i < 2000
)
SELECT
  CONCAT('客户', LPAD(i, 4, '0')),
  ELT((i % 10) + 1, '北京','上海','广州','深圳','杭州',
                    '成都','武汉','西安','南京','重庆'),
  DATE_ADD('2018-01-01', INTERVAL FLOOR(RAND()*2190) DAY)
FROM n;

-- ============================================
-- 造数据:10000 个订单
--   i % 10 = 0  → customer_id = NULL(游客,占 10%)
--   其余       → customer_id 落在 1~1800(1801~2000 客户无订单)
-- ============================================
INSERT INTO orders (customer_id, amount, order_date, status)
WITH RECURSIVE n AS (
  SELECT 1 AS i
  UNION ALL
  SELECT i + 1 FROM n WHERE i < 10000
)
SELECT
  CASE WHEN i % 10 = 0 THEN NULL
       ELSE (i % 1800) + 1 END,
  ROUND(50 + RAND()*9950, 2),
  DATE_ADD('2022-01-01', INTERVAL FLOOR(RAND()*1095) DAY),
  ELT((i % 4) + 1, '已支付','已发货','已完成','已退款')
FROM n;
```

验证数据量

```mysql
SELECT COUNT(*) AS 客户数 FROM customers;                          -- 2000
SELECT COUNT(*) AS 订单数 FROM orders;                             -- 10000
SELECT COUNT(*) AS 游客订单 FROM orders WHERE customer_id IS NULL; -- 1000
SELECT MAX(customer_id) FROM orders WHERE customer_id IS NOT NULL; -- 1800
```

内连接演示

```mysql
SELECT c.customer_id, c.customer_name, c.city,
       o.order_id, o.amount, o.order_date, o.status
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
ORDER BY o.order_id
LIMIT 10;
```

对比行数

```mysql
-- 内连接后的总行数
SELECT COUNT(*) AS 内连接行数
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;
-- 结果 ≈ 9000

-- 横向对比一下:
SELECT
  (SELECT COUNT(*) FROM customers) AS 客户表总行,
  (SELECT COUNT(*) FROM orders)    AS 订单表总行,
  (SELECT COUNT(*) FROM customers c
     INNER JOIN orders o ON c.customer_id = o.customer_id) AS 内连接行;
-- 2000 | 10000 | 9000
```

### 外连接

外连接涉及到两张表：主表和从表，要查询的信息主要来自于哪张表，哪张表就是主表

外连接查询的结果为主表中所有的记录。如果表中有和它匹配的，则显示匹配的值，这部分相当于内连接查询出来的结果；如果从表中没有和它匹配的，则显示null

**外连接查询的结果 = 内连接的结果 + 主表中有的而从表中没有的记录**

外连接分为左外连接和右外连接两种。左外连接使用`LEFT JOIN`关键字，JOIN左边的时主表。右外连接使用`RIGHT JOIN`关键字，JOIN右边的是主表

#### 左外连接

```mysql
SELECT 字段名1,字段名2,...,字段名n FROM 主表 LEFT JOIN 从表 [ON 连接条件];

SELECT * FROM stu a LEFT JOIN score b ON a.id=b.stu_id WHERE SCORE IS NULL;
```

#### 右外连接

```mysql
SELECT 字段名1,字段名2,...,字段名n FROM 从表 RIGHT JOIN 主表 [ON 连接条件];

SELECT * FROM stu a RIGHT JOIN score b ON a.id=b.stu_id WHERE SCORE IS NULL;
```

-------

## 子查询

子查询就是嵌套在其它查询中的查询。因此，子查询出现的位置只有三种情况：在SELECT...FROM之间、在FROM...WHERE之间、在WHERE之后

示例

```mysql
SELECT id,`name`,(SELECT * FROM dict WHERE typr='sex' AND value=sex) sex,birthday,class FROM stu;
```

```mysql
SELECT c.*,d.* FROM stu c 
INNER JOIN
	score d ON c.id=d.stu_id
INNER JOIN
	(SELECT
    	TIMESTAMPDIFF(YEAR,a.birthday,NOW()) age,
    	b.score
    FROM stu a INNER JOIN score b ON a.id=b.stu_id
    WHERE a.name='111'
    AND b.course='Java'
    ) e
ON TIMESTAMPDIFF(YEAR,c.birthday,NOW())=e.age AND d.score=e.score
WHERE d.course='Java';
```

```mysql
SELECT a.*,b.* FROM stu a INNER JOIN score b ON a.id=b.stu_ID
WHERE b.score=(SELECT MAX(score) FROM score WHERE course='Java')
AND b.course='Java';
```

