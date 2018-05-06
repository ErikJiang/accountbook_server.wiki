Welcome to the accountbook_server wiki!

这个wiki主要记录了开发该项目的大体流程步骤，记录的目的：
* 方便自己查阅总结理解
* 方便广大`Django`初学者学习（当然如果有人看的话...^▽^）

本项目及相关依赖版本信息请查阅[`Pipfile`](https://github.com/JiangInk/accountbook_server/blob/master/Pipfile)

---

## 一、目录
1. [接口文档草稿](https://github.com/JiangInk/accountbook_server/wiki/API-docs)
2. [项目环境初始化](https://github.com/JiangInk/accountbook_server/wiki/Init-Project)
3. [DRF项目结构搭建](https://github.com/JiangInk/accountbook_server/wiki/DRF-sample-step)
4. [DRF权限设置](https://github.com/JiangInk/accountbook_server/wiki/DRF-permission)
5. [Swagger文档化](https://github.com/JiangInk/accountbook_server/wiki/swagger-docs-step)

## 二、接口

### 用户资源（Users）
* 登录：/users/signin
* 注销：/users/signout
* 编辑：/users/edit
* 明细：/users/detail

### 账单资源（Summaries）

#### 统计筛选条件：
1. 时间条件：按年/按月
2. 类别条件：支出类别/收入类别

* 概要信息：/summaries [注：统计概要：统计时间、收入、支出、结余]
* 折线图表：/summaries/linechart[注：按{年月日|金额}统计折线图]
* 环状图表：/summaries/ringchart[注：按{类别|金额|百分比}统计环状图]


### 账单资源（Bills）
* 列表：/bills/list[注：支持类别、日期范围搜索，按时间、金额排序以及分页等]
* 明细：/bills/detail
* 编辑：/bills/edit
* 删除：/bills/remove[注：支持批量删除]

### 类别资源（Categorys）
* 列表：/categorys/list
* 明细：/categorys/detail
* 编辑：/categorys/edit
* 删除：/categorys/remove

### 数据资源（Utils）
* 导入：/utils/import
* 导出：/utils/export
