# 一、Object->SQL
<p style="text-indent:2em">
使用Java对象（列表）插入、更新、删除数据库中的数据，需要将象映射为SQL，因而需要对实体类做一些和数据库相关的配置。以员工信息表为例，我们通常需要这样配置：
</p>

```
package cn.tenmg.sqltool.vo;

import java.io.Serializable;
import java.sql.Timestamp;

import cn.tenmg.sqltool.config.annotion.Column;
import cn.tenmg.sqltool.config.annotion.Id;
import cn.tenmg.sqltool.config.annotion.Table;

public class StaffInfo implements Serializable {

	private static final long serialVersionUID = 6026748368660078974L;

	@Id
	@Column(name = "STAFF_ID")
	private String staffId;
	
	@Column(name = "STAFF_NAME")
	private String staffName;
	
	@Column(name = "DEPARTMENT_ID")
	private String departmentId;
	
	@Column(name = "POSITION")
	private String position;

	public String getStaffId() {
		return staffId;
	}

	public void setStaffId(String staffId) {
		this.staffId = staffId;
	}

	public String getStaffName() {
		return staffName;
	}

	public void setStaffName(String staffName) {
		this.staffName = staffName;
	}

	public String getDepartmentId() {
		return departmentId;
	}

	public void setDepartmentId(String departmentId) {
		this.departmentId = departmentId;
	}

	public String getPosition() {
		return position;
	}

	public void setPosition(String position) {
		this.position = position;
	}

}
```

## @Table
<p style="text-indent:2em">
数据表注解，作用于Java类上，用于配置实体类所对应的数据表。
</p>

## @Id
<p style="text-indent:2em">
主键注解，作用于Java类的属性上，用于配置属性所对应的列，复合主键需要配置每个主键属性分别对应复核主键的一个列。以下给一个符合主键的例子（以员工授权部门为例）：
</p>

```
package cn.tenmg.sqltool.vo;

import java.io.Serializable;
import java.sql.Timestamp;

import cn.tenmg.sqltool.config.annotion.Column;
import cn.tenmg.sqltool.config.annotion.Id;
import cn.tenmg.sqltool.config.annotion.Table;

public class StaffDepartmentAuthorized implements Serializable {

	private static final long serialVersionUID = 6026748368660078974L;

	@Id
	@Column(name = "STAFF_ID")
	private String staffId;
	
	@Id
	@Column(name = "DEPARTMENT_ID")
	private String departmentId;
	
	@Column(name = "STATUS")
	private String status;

	public String getStaffId() {
		return staffId;
	}

	public void setStaffId(String staffId) {
		this.staffId = staffId;
	}

	public String getDepartmentId() {
		return departmentId;
	}

	public void setDepartmentId(String departmentId) {
		this.departmentId = departmentId;
	}

	public String getStatus() {
		return position;
	}

	public void setStatus(String status) {
		this.status = status;
	}

}
```

## @Column
<p style="text-indent:2em">
列注解，作用于Java类的属性上，用于配置属性所对应的列，主键属性也需要配置列。
</p>

# 二、SQL->Object
<p style="text-indent:2em">
SQL查询结果映射为Java对象采用业界常用的将使用下划线分隔不同单词的列名（如：STAFF_ID）转换为驼峰表示的属性名（如：staffId），再按照属性名匹配类的属性。请注意，这里的映射关系和@Column配置的name属性没有关系。如果超类和子类同时存在属性名相同的属性优先匹配子类的属性。这样做是不推荐的，而且会产生很多意想不到的其他问题。下面给出一个SQL->Object的例子，有如下SQL/DSQL：
</p>

```
SELECT
  STAFF_ID,                 /*员工编号*/
  STAFF_NAME,               /*员工姓名*/
  POSITION AS DEPARTMENT_ID /*所任职位会被映射为Java对象的部门编号*/
  POSITION AS POSITION_NAME /*由于StaffInfo没有positionName属性因此将会被忽略*/
FROM STAFF_INFO
```
并将查询结果指定映射为上述的StaffInfo类对象列表，那么其中的：
1. STAFF_ID将被映射为staffId;
2. STAFF_NAME将被映射为staffName;
3. 而DEPARTMENT_ID列实际数据是POSITION但是其列名为DEPARTMENT_ID因此被映射为departmentId属性;
4. 但POSITION_NAME列由于StaffInfo没有positionName属性因此将会被忽略。