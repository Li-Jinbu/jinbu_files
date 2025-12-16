# SQL基本语法

---------

**AUTHOR:刘可可 CREATE DATE:2025/11/9 Last Modify:2025/11/14 Reference:梁灿**

---------

在学习具体的SQL语句之前，先来了解一下SQL语言的统一语法。 
1. SQL语句可以单行或多行书写，以分号结尾。
2. SQL语句可以使用空格/缩进来增强语句的可读性。
3. MySQL数据库的SQL语句不区分大小写，关键字建议使用大写。
4. 注释：

    单行注释：`--` 或 `#`

    多行注释：`/*` *注释内容* `*/`

## 1.1、DDL(数据库操作)
Data Definition Language，数据定义语言，用来定义数据库对象(数据库，表，字段)
### 1.1 数据库操作
#### 1.1.1 显示所有数据库
```SQL
SHOW DATABASES;
```

![alt text](img/SQL-1.1.1.png)

#### 1.1.2 查询当前使用的数据库
```SQL
SELECT database();
```

![alt text](img/SQL-1.1.2.png)

### 1.1.3 创建数据库
```SQL
CREATE DATABASE [ IF NOT EXISTS ] 数据库名 [ DEFAULT CHARSET 字符集 ] [ COLLATE 排序规则 ] ;
```

如果没有`test`数据库,创建成功:

![alt text](img/SQL-1.1.3(1).png)

如果有,会报错:

![alt text](img/SQL-1.1.3(2).png)

可以通过添加`IF NOT EXISTS`关键字防止报错,数据库存在则不操作,不存在则创建

![alt text](img/SQL-1.1.3(3).png)

### 1.1.4 删除数据库
```SQL
DROP DATABASE [ IF EXISTS ] 数据库名;
```

![alt text](img/SQL-1.1.4.png)

### 1.1.5 切换(使用)数据库
```SQL
USE 数据库名
```
要想访问数据库下的表,要先切换到(使用)这个数据库

![alt text](img/SQL-1.1.5.png)

## 1.2 DDL(表操作)
### 1.2.1 显示所有表
显示当前数据库所有表
```SQL
SHOW TABLES;
```

例如:查看sys库的所有表
```SQL
USE sys; #访问sys数据库
SHOW TABLES;
```

![alt text](img/SQL-1.2.1.png)

### 1.2.2 查看表的结构
表的结构:字段、字段类型、字段其他定义等
```SQL
DESC 表名;
```

![alt text](img/SQL-1.2.2.png)

### 1.2.3 创建表
```SQL
CREATE TABLE [ IF NOT EXISTS ] 表名 (
    字段1 字段1类型 [ COMMENT 字段1注释 ],
    字段2 字段2类型 [ COMMENT 字段2注释 ],
    ...
    字段n 字段n类型 [ COMMENT 字段n注释 ]
) [ COMMENT 表注释 ] ;
```

最后一个字段后面没有逗号

`eg1.2.3` 比如，我们在test数据库下创建一张表 tb_user，对应的结构如下

![alt text](img/SQL-1.2.3(1).png)

那么建表语句为：
```SQL
CREATE TABLE tb_user (
    id INT,
    name VARCHAR(50) COMMENT '姓名',
    age INT COMMENT '年龄',
    gender VARCHAR(1) COMMENT '性别'
);
```
看到这里你可能对有些数据类型疑惑,没关系先找着敲,数据类型我们之后介绍

![alt text](img/SQL-1.2.3(2).png)

通过DESC看一下表的结构

![alt text](img/SQL-1.2.3(3).png)

### 1.2.4 数据类型
#### 1.2.4.1 数值类型
MySQL 支持所有标准 SQL 数值数据类型。

![alt text](img/SQL-1.2.4(1).png)

`DECIMAL`：高精度小数

```
DECIMAL(5,2) #表示总共5位的数字，其中2位是小数 存储范围：-999.99-999.99
```

对于合适的数据（没有负数），定义为无符号更合适

举个很简单的例子，我要存年龄，如果正常用TINY存，数据范围是（-128,127），定义为无符号范围就是（0,255），会更合适些

定义方式也很简单

```SQL
CREATE TABLE tablename (
    age TINYINT UNSIGNED
);
```

#### 1.2.4.2 日期和时间类型
表示时间值的日期和时间类型为DATETIME、DATE、TIMESTAMP、TIME和YEAR。

每个时间类型有一个有效值范围和一个"零"值，当指定不合法的MySQL不能表示的值时使用"零"值。

![alt text](img/SQL-1.2.4(2).png)

#### 1.2.4.3 字符串类型
字符串类型指CHAR、VARCHAR、BINARY、VARBINARY、BLOB、TEXT、ENUM和SET。

![alt text](img/SQL-1.2.4(3).png)

**注意**:char(n) 和 varchar(n) 中括号中 n 代表字符的个数，并不代表字节个数，比如 CHAR(30) 就可以存储 30 个字符。

CHAR 和 VARCHAR 类型类似，但它们保存和检索的方式不同。它们的最大长度和是否尾部空格被保留等方面也不同。在存储或检索过程中不进行大小写转换。

BINARY 和 VARBINARY 类似于 CHAR 和 VARCHAR，不同的是它们包含二进制字符串而不要非二进制字符串。也就是说，它们包含字节字符串而不是字符字符串。这说明它们没有字符集，并且排序和比较基于列值字节的数值值。

BLOB 是一个二进制大对象，可以容纳可变数量的数据。有 4 种 BLOB 类型：TINYBLOB、BLOB、MEDIUMBLOB 和 LONGBLOB。它们区别在于可容纳存储范围不同。

有 4 种 TEXT 类型：TINYTEXT、TEXT、MEDIUMTEXT 和 LONGTEXT。对应的这 4 种 BLOB 类型，可存储的最大长度不同，可根据实际情况选择。

#### 1.2.4.4 其他
- ENUM: 枚举类型，用于存储单一值，可以选择一个预定义的集合。
- SET: 集合类型，用于存储多个值，可以选择多个预定义的集合。

GEOMETRY, POINT, LINESTRING, POLYGON, MULTIPOINT, MULTILINESTRING, MULTIPOLYGON, GEOMETRYCOLLECTION: 用于存储空间数据（地理信息、几何图形等）。

### 1.2.5 案例
`Practice 1.2.5` 
设计一张员工信息表(employee_info)，要求如下：

1. 编号(employee_id)（纯数字）
2. 员工工号(employee_workno) (字符串类型，长度不超过10位)
3. 员工姓名(employee_name)（字符串类型，长度不超过10位）
4. 性别(employee_gender)（男/女，存储一个汉字）
5. 年龄(employee_age)（正常人年龄，不可能存储负数）
6. 身份证号(employee_idcard)（二代身份证号均为18位，身份证中有X这样的字符）
7. 入职时间(employee_entrydate)（取值年月日即可）

**下面是答案先别往下翻，先自己想**

```SQL
CREATE TABLE IF NOT EXISTS employee_info(
    employee_id INT UNSIGNED,
    employee_workno VARCHAR(10),
    employee_name VARCHAR(10),
    employee_gender CHAR(10),
    employee_age TINYINT UNSIGNED,
    employee_idcard CHAR(18),
    employee_entrydate DATE
);
```

![alt text](img/SQL-1.2.5.png)

### 1.2.6 修改表结构
#### 1.2.6.1 添加字段

```SQL
ALTER TABLE 表名 ADD 字段名 类型 (长度) [ COMMENT 注释 ] [约束]
```

`案例`:

为emp表增加一个新的字段”昵称”为nickname，类型为varchar(20)

```SQL
ALTER TABLE emp ADD nickname varchar(20) COMMENT '昵称';
```


#### 1.2.6.2 **修改数据类型**

```SQL
ALTER TABLE 表名 MODIFY 字段名 新数据类型 (长度);
```

#### 1.2.6.3 **修改字段名和字段类型**

```SQL
ALTER TABLE 表名 CHANGE 旧字段名 新字段名 类型 (长度) [ COMMENT 注释 ] [约束]
```

`案例`:

将emp表的nickname字段修改为username，类型为varchar(30)

```SQL
ALTER TABLE emp CHANGE nickname username varchar(30) COMMENT '昵称';
```

#### 1.2.6.4 **删除字段**

```SQL
ALTER TABLE 表名 DROP 字段名
```

`案例`:

将emp表的字段username删除

```SQL
ALTER TABLE emp DROP username;
```

#### 1.2.6.5 修改表名

```SQL
ALTER TABLE 表名 RENAME TO 新表名
```

`案例`:

将emp表的表名修改为 employee

```SQL
ALTER TABLE emp RENAME TO employee;
```

### 1.2.7 删除表
```SQL
DROP TABLE [ IF EXISTS ] 表名
```

**注意:** 在删除表的时候，表中的全部数据也都会被删除

## 1.3 DML
正式开始这部分前，请在电脑上安装Navicat，具体流程可以参考PPT

还记得什么是DML吗？

DML英文全称是Data Manipulation Language(数据操作语言)，用来对数据库中表的数据记录进
行增、删、改操作。

- 添加数据（INSERT）
- 修改数据（UPDATE）
- 删除数据（DELETE）

### 1.3.1 添加数据
#### 1.3.1.1 指定字段添加数据
```SQL
INSERT INTO 表名 (字段名1,字段名2, ...) VALUES (值1,值2, ...);
```

**注意:**

- 插入数据时，指定的字段顺序需要与值的顺序是一一对应的。

- 字符串和日期型数据应该包含在引号中。

`案例` 

给employee_info表添加数据

```SQL
INSERT INTO
    employee_info(employee_id,employee_workno,employee_name,employee_gender,
    employee_age,employee_idcard,employee_entrydate) 
    VALUES(1,'1','Itcast','男',10,'123456789012345678','2000-01-01');
```

**添加完查看方式**

**方式一**Navicat

![alt text](img/SQL-1.3.1(1).png)

**方式二** 使用查询语句 一会介绍

`案例` 

给employee表所有的字段添加数据 执行如下SQL，添加的年龄字段值为-1。

```SQL
INSERT INTO
    employee_info(employee_id,employee_workno,employee_name,employee_gender,
    employee_age,employee_idcard,employee_entrydate) 
    VALUES(2,'2','Itcast2','男',-1,'123456789012345679','2000-01-01');
```

![alt text](img/SQL-1.3.1(2).png)

报错:WHY?

employee_age字段unsigned，范围是0-255

#### 1.3.1.2 给全体字段添加数据
```SQL
INSERT INTO 表名 VALUES (值1,值2, ...);
```

`案例` 

给employee表所有的字段添加数据。

```SQL
INSERT INTO employee_info 
    VALUES(2,'2','Itcast2','男',20,'123456789012345679','2000-01-01');
```

#### 1.3.1.3 批量添加数据
```SQL
INSERT INTO 表名 (字段名1,字段名2, ...) 
    VALUES (值1,值2, ...), (值1,值2, ...), ...., (值1,值2, ...);
```

```SQL
INSERT INTO 表名
    VALUES (值1,值2, ...), (值1,值2, ...), ...., (值1,值2, ...);
```

### 1.3.2 修改数据
```SQL
UPDATE 表名 SET 字段名1 = 值1 ,字段名2 = 值2 , .... [ WHERE 条件 ] ;
```

WHERE条件:可以筛选出符合条件的行 后面会详细介绍

`案例`

1. 修改id为1的数据，将name修改为itheima

```SQL
UPDATE employee_info SET employee_name = 'itheima' WHERE employee_id = 1;
```

2. 修改id为1的数据,将name修改为小昭,gender修改为 女

```SQL
UPDATE 
    employee_info 
SET 
    employee_name = '小昭' , 
    employee_gender = '女' 
WHERE 
    employee_id = 1;
```

3 .将所有的员工入职日期修改为 2008-01-01

```SQL
UPDATE employee_info SET employee_entrydate = '2008-01-01';
```

### 1.3.3 删除数据
```SQL
DELETE FROM 表名 [ WHERE 条件 ] ;
```

`案例`

1. 删除gender为女的员工

```SQL
DELETE FROM employee_info WHERE employee_gender = '女';
```

2. 删除所有员工
```SQL
DELETE FROM employee_info;
```

## 1.4 DQL
DQL英文全称是Data Query Language(数据查询语言)，数据查询语言，用来查询数据库中表的记录。

查询关键字: SELECT

在一个正常的业务系统中，查询操作的频次是要远高于增删改的，当我们去访问企业官网、电商网站， 
在这些网站中我们所看到的数据，实际都是需要从数据库中查询并展示的。而且在查询的过程中，可能 
还会涉及到条件、排序、分页等操作。

在正式讲解之前，完成如下数据准备工作
```SQL
-- 创建员工表
CREATE TABLE emp(
    id INT COMMENT '编号',
    workno VARCHAR(10) COMMENT '工号',
    name VARCHAR(10) COMMENT '姓名',
    gender CHAR(1) COMMENT '性别', 
    age TINYINT UNSIGNED COMMENT '年龄', 
    idcard CHAR(18) COMMENT '身份证号', 
    workaddress VARCHAR(50) COMMENT '工作地址',
    entrydate DATE COMMENT '入职时间'
) COMMENT '员工表';

-- 插入数据
INSERT INTO emp (id, workno, name, gender, age, idcard, workaddress, entrydate) VALUES 
(1, '00001', '柳岩666', '女', 20, '123456789012345678', '北京', '2000-01-01'),
(2, '00002', '张无忌', '男', 18, '123456789012345670', '北京', '2005-09-01'),
(3, '00003', '韦一笑', '男', 38, '123456789712345670', '上海', '2005-08-01'),
(4, '00004', '赵敏', '女', 18, '123456757123845670', '北京', '2009-12-01'),
(5, '00005', '小昭', '女', 16, '123456769012345678', '上海', '2007-07-01'),
(6, '00006', '杨逍', '男', 28, '12345678931234567X', '北京', '2006-01-01'),
(7, '00007', '范瑶', '男', 40, '123456789212345670', '北京', '2005-05-01'),
(8, '00008', '黛绮丝', '女', 38, '123456157123645670', '天津', '2015-05-01'),
(9, '00009', '范凉凉', '女', 45, '123156789012345678', '北京', '2010-04-01'),
(10, '00010', '陈友谅', '男', 53, '123456789012345670', '上海', '2011-01-01'),
(11, '00011', '张士诚', '男', 55, '123567897123465670', '江苏', '2015-05-01'),
(12, '00012', '常遇春', '男', 32, '123446757152345670', '北京', '2004-02-01'),
(13, '00013', '张三丰', '男', 88, '123656789012345678', '江苏', '2020-11-01'),
(14, '00014', '灭绝', '女', 65, '123456719012345670', '西安', '2019-05-01'),
(15, '00015', '胡青牛', '男', 70, '12345674971234567X', '西安', '2018-04-01'),
(16, '00016', '周芷若', '女', 18, NULL, '北京', '2012-06-01');

```

准备完毕后，我们就可以看到emp表中准备的16条数据。接下来，我们再来完成DQL语法的学习。

### 1.4.1 基本语法
```SQL
SELECT
    字段列表
FROM
    表名列表
WHERE
    条件列表
GROUP BY
    分组字段列表
HAVING
    分组后条件列表
ORDER BY
    排序字段列表
LIMIT
    分页参数;
```


我们在讲解这部分内容的时候，会将上面的完整语法进行拆分，分为以下几个部分：

- 基本查询（不带任何条件）
- 条件查询（WHERE）
- 聚合函数（count、max、min、avg、sum）
- 分组查询（group by）
- 排序查询（order by）
- 分页查询（limit）

### 1.4.2 基础查询
#### 1.4.2.1 查询多个字段
```SQL
SELECT 字段1, 字段2, 字段3 ... FROM 表名;
```

```SQL
SELECT * FROM 表名
```

**注意**:
*号代表查询所有字段，在实际开发中尽量少用（不直观、影响效率）

`案例`

查看epm表中所有的数据

![alt text](img/SQL-1.4.2.png)

#### 1.4.2.2 字段设置别名
```SQL
SELECT 字段1 [ AS 别名1 ], 字段2 [ AS 别名2 ], 字段3 [ AS 别名3 ] ... FROM 表名;
```
```SQL
SELECT 字段1 [ 别名1 ], 字段2 [ 别名2 ], 字段3 [ 别名3 ] ... FROM 表名;
```

`案例`

查询epm中的workno和name，输出为‘工号’和‘姓名’

```SQL
SELECT
    workno AS 工号, name AS 姓名
FROM
    emp;
```

![alt text](img/SQL-1.4.2(2).png)

#### 1.4.2.3 去除重复记录
```SQL
SELECT DISTINCT 字段列表 FROM 表名;
```

`案例`

查询epm中出现过的地址

```SQL
SELECT DISTINCT
    workaddress
FROM
    emp;
```

![alt text](img/SQL-1.4.2(3).png)

### 1.4.3 查询条件
#### 1.4.3.1 语法
```SQL
SELECT 字段列表 FROM 表名 WHERE 条件
```

#### 1.4.3.2 常用条件
比较运算符:

![alt text](img/SQL-1.4.3(1).png)

逻辑运算符:

![alt text](img/SQL-1.4.3(2).png)

`案例`

1. 查询年龄小于20且工作地在北京的员工工号和姓名

```SQL
SELECT
    workno, name
FROM
    emp
WHERE
    age < 20
    AND
    workaddress = '北京';
```

![alt text](img/SQL-1.4.3(3).png)

2. 查询姓名为两个字的员工信息

```SQL
SELECT 
    * 
FROM 
    emp 
WHERE 
    name like '__'; #两个下划线
```

![alt text](img/SQL-1.4.3(4).png)

### 1.4.4 聚合函数
将一列数据作为一个整体，进行纵向计算。

常见的聚合函数:

![alt text](img/SQL-1.4.4(1).png)

`案例`

1. 统计该企业员工数量

```SQL
SELECT 
    COUNT(*)
FROM 
    emp; -- 统计的是总记录数
```
```SQL	
SELECT	
    COUNT(idcard)
FROM 
    emp; --	统计的是idcard字段不为null的记录数
```

对于count聚合函数，统计符合条件的总记录数，还可以通过 COUNT(数字/字符串)的形式进行统计查询，比如：

```SQL
SELECT COUNT(1) FROM emp;
```

对于COUNT(*)、COUNT(字段)、 COUNT(1) 的具体原理，我们在进阶篇中SQL优化部分会详
细讲解，此处大家只需要知道如何使用即可。


2. 统计该企业员工的平均年龄

```SQL
SELECT AVG(age) FROM emp;
```

3. 统计该企业员工的最大年龄

```SQL
SELECT MAX(age) FROM emp;
```

4. 统计该企业员工的最小年龄

```SQL
SELECT MIN(age) FROM emp;
```

5. 统计西安地区员工的年龄之和

```SQL
SELECT SUM(age) FROM emp WHERE workaddress = '西安';
```

### 1.4.5 分组查询
```SQL
SELECT 字段列表 FROM 表名 
[ WHERE 条件 ] 
GROUP BY 分组字段名
[ HAVING 分组 后过滤条件 ];
```

where与having区别

- 执行时机不同：where是分组之前进行过滤，不满足where条件，不参与分组；而having是分组 之后对结果进行过滤。
- 判断条件不同：where不能对聚合函数进行判断，而having可以。

`案例`

查询年龄小于45的员工,并根据工作地址分组,获取员工数量大于等于3的工作地址

```SQL
SELECT 
    workaddress, COUNT(*) AS address_count 
FROM 
    emp
WHERE 
    age < 45 
GROUP BY
    workaddress
HAVING 
    address_count >= 3;
```

### 1.4.6 排序查询
```SQL
SELECT 字段列表 FROM 表名 ORDER BY 字段1 排序方式1, 字段2 排序方式2 ...;  
```

排序方式:

- ASC : 升序(默认值)
- DESC: 降序


注意事项：

- 如果是升序,可以不写ASC
- 如果是多字段排序，当第一个字段值相同时，才会根据第二个字段进行排序 ;

`案例`

根据年龄对公司的员工进行升序排序
```SQL
SELECT 
    *
FROM
    emp
ORDER BY
    age;
```
```SQL
SELECT 
    *
FROM
    emp
ORDER BY
    age ASC;
```

![alt text](img/SQL-1.4.6(1).png)

### 1.4.7 分页查询
分页操作在业务系统开发时，也是非常常见的一个功能，我们在网站中看到的各种各样的分页条，后台都需要借助于数据库的分页操作。

语法

```SQL
SELECT 字段列表 FROM 表名 LIMIT 起始索引, 查询记录数 ;
```

注意事项:

- 起始索引从0开始，起始索引= （查询页码 - 1）* 每页显示记录数。

- 分页查询是数据库的方言，不同的数据库有不同的实现，MySQL中是LIMIT。

- 如果查询的是第一页数据，起始索引可以省略，直接简写为 limit 10。

案例:

1. 查询第1页员工数据,

```SQL
SELECT	
    *
FROM
    emp
LIMIT
    0,10;
```
```SQL
SELECT	
    *	
FROM	
    emp	
LIMIT	
    10;
```

2. 查询第2页员工数据,

每页展示10条记录 --------> (页码-1)*页展示记录数

```SQL
SELECT 
    * 
FROM 
    emp 
LIMIT 
    10,10;
```

![alt text](img/SQL-1.4.7(1).png)

### 1.4.8 执行顺序
我们已经讲解了DQL语句的完整语法，及编写顺序，接下来，我们要 来说明的是DQL语句在执行时的执行顺序，也就是先执行那一部分，后执行那一部分。

![alt text](img/SQL-1.4.8(1).png)

`验证`

查询年龄大于15的员工姓名、年龄，并根据年龄进行升序排序。

```SQL
SELECT
    name , age 
FROM 
    emp 
WHERE
    age > 15 
ORDER BY
    age ASC;
```

在查询时，我们给emp表起一个别名e，然后在select及where中使用该别名。

```SQL
SELECT 
    e.name , e.age
FROM 
    emp AS e 
WHERE 
    e.age > 15 
ORDER BY 
    age ASC;
```

执行上述SQL语句后，我们看到依然可以正常的查询到结果，此时就说明：from 先执行,然后where 和 select 执行。

**那 where 和 select到底哪个先执行呢?**

此时，此时我们可以给select后面的字段起别名，然后在 where 中使用这个别名，然后看看是否可 以执行成功。

```SQL
SELECT
    e.name AS ename , e.age AS eage 
FROM 
    emp AS e 
WHERE
    eage > 15
ORDER BY 
    age ASC;
```

执行上述SQL报错了:

![alt text](img/SQL-1.4.8(2).png)

由此我们可以得出结论: from 先执行，然后执行 where ， 再执行select。

接下来，我们再执行如下SQL语句，查看执行效果：

```SQL
SELECT 
    e.name AS ename , e.age AS eage 
FROM
    emp AS e 
WHERE 
    e.age > 15 
ORDER BY 
    eage ASC;
```

结果执行成功。 那么也就验证了: order by 是在select 语句之后执行的。

综上所述，我们可以看到DQL语句的执行顺序为： from ... where ... group by ... having ... select ... order by ... limit ...

## 1.5 DCL
能登陆MySQL的用户的管理

### 1.5.1 用户管理
1. 查询用户

```SQL
SELECT * FROM mysql.user;
```

查询的结果如下:

![ alt text ](img/SQL-1.5.1(1).png)

其中 Host代表当前用户访问的主机,如果为localhost,

仅代表只能够在当前本机访问，是不可以远程访问的。 

User代表的是访问该数据库的用户名。在MySQL中需要通过Host和User来唯一标识一个用户。

2. 创建用户

```SQL
CREATE USER '用户名'@'主机名' IDENTIFIED
```

3. 修改用户密码

```SQL
ALTER USER '用户名'@'主机名' IDENTIFIED WITH mysql native password BY '新密码' ;
```

4. 删除用户

```SQL
DROP USER '用户名'@'主机名' ;
```

注意事项:
- 在MySQL中需要通过用户名@主机名的方式，来唯一标识一个用户。
- 主机名可以使用 % 通配。
- 这类SQL开发人员操作的比较少，主要是DBA（ Database Administrator 数据库 管理员）使用。

`案例`

1. 创建用户heima,可以在任意主机访问该数据库,密码123456;

```SQL
create user 'heima'@'%' identified by '123456';
```

2. 修改用户heima的访问密码为1234;

```SQL
alter user 'heima'@'%' identified with mysql native password by '1234';
```

3. 删除 itcast@localhost 用户

```SQL
drop user 'itcast'@'localhost';
```

### 1.5.2 权限控制
MySQL中定义了很多种权限，但是常用的就以下几种：

![alt text](img/SQL-1.5.2(1).png)

1. 查询权限

```SQL
SHOW GRANTS FOR '用户名'@'主机名' ;
```

2. 授予权限

```SQL
GRANT 权限列表 ON 数据库名.表名 TO '用户名'@'主机名';
```

3. 撤销权限

```SQL
REVOKE 权限列表 ON 数据库名.表名 FROM '用户名'@'主机名';
```

注意事项：
- 多个权限之间，使用逗号分隔
- 授权时， 数据库名和表名可以使用*进行通配，代表所有。

`案例`
1. 查询 'heima'@'%'

```SQL
show grants for 'heima'@'%';
```


2. 授予 'heima'@'%'用户itcast数据库所有表的所有操作权限

```SQL
grant all on itcast.* to 'heima'@'%';
```


3. 撤销 'heima'@'%'用户的itcast数据库的所有权限

```SQL
revoke all on itcast.* from 'heima'@'%';
```