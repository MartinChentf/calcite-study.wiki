# Grammar

## 创建数据源(DataSource)

### 创建 Postgres 数据源

- 语法

  > **`postgres`**(_host_, _port_, _database_, _user_, _passwd_)
  > 
  > - host: 数据库主机地址
  > - port: 数据库端口
  > - database: 数据库名称
  > - user: 登录用户名
  > - passwd: 登录用户密码

- 用例

```groovy
// 创建 Postgres 数据源
def postgresDs = postgres("192.168.0.1", 5432, "postgres", "postgres");
```

### 创建 MySQL 数据源

- 语法

  > **`mysql`**(_host_, _port_, _database_, _user_, _passwd_)
  >
  > - host: 数据库主机地址
  > - port: 数据库端口
  > - database: 数据库名称
  > - user: 登录用户名
  > - passwd: 登录用户密码

- 用例

```groovy
// 创建 MySQL 数据源
def mysqlDs = msyql("192.168.0.1", 3306, "root", "123456");
```

### 创建 Oracle 数据源

- 语法

  > **`oracle`**(_host_, _port_, _database_, _user_, _passwd_)
  >
  > - host: 数据库主机地址
  > - port: 数据库端口
  > - database: 数据库名称
  > - user: 登录用户名
  > - passwd: 登录用户密码

- 用例

```groovy
// 创建 Oracle 数据源
def oracleDs = oracle("192.168.0.1", 1521, "root", "123456");
```

## 数据集(DataSet)操作

### 创建数据集

#### 由数据源创建数据集

数据集是后续一切数据操作入口。

- 语法

  > **`from`**(_dataSource_, _tableName_)
  > 
  > - dataSource: 数据源对象
  > - tableName: 表名

- 用例

```groovy
// 创建 MySQL 数据源
def mysqlDs = msyql("192.168.0.1", 3306, "root", "123456");
// 通过 from 命令创建数据集
def dataSet = from(mysqlDs, "t_table");
```

#### 由数据集创建新数据集

可以使用原有的数据集创建新的数据集。

- 语法

  > **`from`**(_dataSet_)
  >
  > - dataSet: 数据源对象
  > - tableName: 表名

- 用例

```groovy
// 创建 MySQL 数据源
def mysqlDs = msyql("192.168.0.1", 3306, "root", "123456");
// 通过 from 命令创建数据集
def dataSet = from(mysqlDs, "t_table");
// 通过原有数据集创建一个新的数据集，原有的数据集保持不变
def newDataSet = from(dataSet);
```

#### 由查询语句创建数据集

通过使用数据源原生的 SQL 查询语句创建数据集

- 语法

  > DataSource.**`query`**(_sql_)
  > 
  > - sql: 数据源对应的原生查询语句

- 用例

```groovy
// 创建 MySQL 数据源
def mysqlDs = msyql("192.168.0.1", 3306, "root", "123456");
// 通过使用数据源原生的 SQL 查询语句创建数据集
def dataSet = mysqlDs.query("select * from t_table");
```

### 重命名数据集

对数据集进行重命名，后续针对数据集中字段的操作均使用重命名后的新名称

- 语法

  > DataSet.**`alias`**(_newName_)
  >
  > - newName: 新名称

- 用例

```groovy
// 创建 MySQL 数据源
def mysqlDs = msyql("192.168.0.1", 3306, "root", "123456");
// 创建数据集
def dataSet = from(mysqlDs, "t_table")
             // 重命名数据集
             .alias("t_new_table");
```

### 数据集过滤

- 语法

  > DataSet.**`where`**(_condition_)
  > 
  > - condition: 过滤条件，遵循 SQL99 Where 子句的条件规范

- 用例

```groovy
// 创建 MySQL 数据源
def mysqlDs = msyql("192.168.0.1", 3306, "root", "123456");
// 创建数据集
def dataSet = from(mysqlDs, "t_table")
             // 指定数据集过滤条件
             .where("col1 > 10 and col1 < 100");
```

### 数据集关联

- 语法

  > DataSet.[**`join`**|**`leftJoin`**|**`rightJoin`**|**`fullJoin`**|**`innerJoin`**](_dataSet_, _condition_)
  > 
  > - dataSet: 另一个数据集
  > - condition: 关联条件，，遵循 SQL99 Join on 子句的关联条件规范

- 用例

```groovy
// 创建 MySQL 数据源
def mysqlDs = msyql("192.168.0.1", 3306, "root", "123456");
// 创建数据集
def dataSet1 = from(mysqlDs, "t_table1");
def dataSet2 = from(mysqlDs, "t_table2")
               // 左外关联
              .leftJoin(dataSet1, "t_table1.id = t_table2.id");
```

### 数据集集合运算

集合运算需要保证两个运算的数据集的对应字段的数据类型相同

#### 交集运算

- 语法

  > DataSet.**`intersect`**(_dataSet_ [, _relFields_])
  > 
  > - dataSet: 另一个数据集
  > - relFields: 取交关联字段，只要关联字段相等，则认为两个集合中的记录相等，如果不填，则以整条记录作为比较条件

- 用例

```groovy
// 创建 MySQL 数据源
def mysqlDs = msyql("192.168.0.1", 3306, "root", "123456");
// 创建数据集
def dataSet1 = from(mysqlDs, "t_table1");
def dataSet2 = from(mysqlDs, "t_table2");
// 交集运算，不指定关联字段
def result1 = dataSet1.intersect(dataSet2);
// 交集运算，指定关联字段
def result2 = dataSet1.intersect(dataSet2, "id, name");
```

#### 并集运算

- 语法

  > DataSet.**`union`**(_dataSet_)
  >
  > - dataSet: 另一个数据集

- 用例

```groovy
// 创建 MySQL 数据源
def mysqlDs = msyql("192.168.0.1", 3306, "root", "123456");
// 创建数据集
def dataSet1 = from(mysqlDs, "t_table1");
def dataSet2 = from(mysqlDs, "t_table2");
// 并集运算
def result = dataSet1.union(dataSet2);
```
