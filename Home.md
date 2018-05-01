Welcome to the accountbook_server wiki!


### 用户资源（Users）
* 登录：/users/signin
* 注销：/users/signout
* 编辑：/users/edit
* 明细：/users/detail

### 账单资源（Statistics）

#### 统计筛选条件：
1. 时间条件：按年/按月
2. 类别条件：支出类别/收入类别

* 概要信息：/statistics/summary [注：统计概要：统计时间、收入、支出、结余]
* 折线图表：/statistics/linechart[注：按{年月日|金额}统计折线图]
* 环状图表：/statistics/ringchart[注：按{类别|金额|百分比}统计环状图]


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

### 数据资源（DataIO）
* 导入：/dataio/import
* 导出：/dataio/export
