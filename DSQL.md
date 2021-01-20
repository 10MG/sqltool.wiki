# 添加依赖
如果采用Maven构建项目，可以通过在pom.xml中添加如下配置引入Sqltool。其他项目可以下载已编译的jar，或者下载指定版本的源码自己手动编译。

```
<!-- https://mvnrepository.com/artifact/cn.tenmg/sqltool -->
<dependency>
    <groupId>cn.tenmg</groupId>
    <artifactId>sqltool</artifactId>
    <version>1.2.2</version>
</dependency>
```
添加好依赖后，我们需要配置一些参数让Sqltool可以通过工厂创建数据库访问对象（Dao）
## sqltool.properties

```
# Packages to scan DSQL configuration file
sqltool.basePackages=cn.tenmg.sqltool
# Suffix of DSQL configuration file
sqltool.suffix=.dsql.xml
# Show SQL when execute them
sqltool.showSql=true
# Type of Dao, default cn.tenmg.sqltool.dao.BasicDao
sqltool.dao=cn.tenmg.sqltool.dao.DistributedDao
# Use driud database connection pool(It's also default)
sqltool.datasource.type=com.alibaba.druid.pool.DruidDataSource
sqltool.datasource.driverClassName=com.mysql.cj.jdbc.Driver
sqltool.datasource.url=jdbc:mysql://127.0.0.1:3306/sqltool?useSSL=false&serverTimezone=Asia/Shanghai
sqltool.datasource.username=root
sqltool.datasource.password=
sqltool.datasource.maxWait=60000
sqltool.datasource.minIdle=5
sqltool.datasource.maxActive=10
sqltool.datasource.initialSize=5
sqltool.datasource.testOnBorrow=true
sqltool.datasource.testOnReturn=false
sqltool.datasource.testWhileIdle=true
sqltool.datasource.validationQuery=select 1
sqltool.datasource.validationQueryTimeout=30000
sqltool.datasource.timeBetweenEvictionRunsMillis=600000
sqltool.datasource.minEvictableIdleTimeMillis=300000
sqltool.datasource.maxEvictableIdleTimeMillis=3600000
sqltool.datasource.poolPreparedStatements=true
sqltool.datasource.maxOpenPreparedStatements=20
```


## staff-info.dsql.xml

```
<?xml version="1.0" encoding="utf-8"?>
<sqltool xmlns="http://www.10mg.cn/schema/sqltool"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.10mg.cn/schema/sqltool http://www.10mg.cn/schema/sqltool.xsd">
	<dsql id="find_staff_by_id">
		<script>
			<![CDATA[
				SELECT * FROM STAFF_INFO WHERE STAFF_ID = :staffId
			]]>
		</script>
	</dsql>
</sqltool>
```

## Java

```
/**
 * 加载DSQL配置文件的基本包名
 * 
 * Base packages for where the configuration file is located
 */
Dao dao = SqltoolFactory.createDao("sqltool.properties");

StaffInfo june = new StaffInfo("000001");
june.setStaffName("June");

/**
 * 
 * 插入实体对象
 * 
 * Insert entity object/objects
 */
dao.insert(june);

/**
 * 使用员工编号加载员工信息
 * 
 * Load employee information with staffId
 */
StaffInfo params = new StaffInfo("000001");
june = dao.get(params);

/**
 * 使用DSQL查询。可以使用参数名值对来指定参数
 * 
 * Query with DSQL. We could use parameter name value pairs to specify parameters
 */
june = dao.get(StaffInfo.class, "SELECT * FROM STAFF_INFO S WHERE 1=1 #[AND S.STAFF_ID = :staffId]", "staffId","000001");

/**
 * 使用DSQL编号查询。同时，你还可以使用Map对象来更自由地组织查询参数
 * 
 * Query with DSQL's id. You can also use map object to organize query parameters  at the same time
 */
Map<String, Object> paramaters = new HashMap<String, Object>();
paramaters.put("staffId", "000001");
june = dao.get(StaffInfo.class, "find_staff_by_id", paramaters);

/**
 * 
 * 保存（插入或更新）实体对象
 * 
 * Save(insert or update) entity object/objects
 */
june.setStaffName("Happy June");
dao.save(june);
```




