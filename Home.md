
## 介绍
此`WIKI`主要记录开发该项目的大体流程步骤，记录的目的：
* 方便自己查阅总结理解
* 方便广大`Django`初学者学习（当然如果有人看的话...^▽^）

本项目及相关依赖版本信息如下，详情请查阅[`Pipfile`](https://github.com/JiangInk/accountbook_server/blob/master/Pipfile):
* `django v2.0.5`
* `mysqlclient v1.3.12`
* `djangorestframework v3.8.2`
* `django-rest-swagger v2.2.0`
* `django-rest-auth v0.9.3`
* `django-allauth v0.35.0`


## 目录
1. [接口清单概要](https://github.com/JiangInk/accountbook_server/wiki/API-Docs)
2. [项目环境初始化](https://github.com/JiangInk/accountbook_server/wiki/Init-Project)
3. [DRF项目结构搭建](https://github.com/JiangInk/accountbook_server/wiki/DRF-Sample-Step)
4. [DRF权限设置](https://github.com/JiangInk/accountbook_server/wiki/DRF-Permission)
5. [Swagger文档化](https://github.com/JiangInk/accountbook_server/wiki/Swagger-Docs-Step)
6. [DRF用户自定义及认证](https://github.com/JiangInk/accountbook_server/wiki/DRF-User-Auth)
7. [Django中的Enum类型](https://github.com/JiangInk/accountbook_server/wiki/Django-Enum-Type)
8. [DRF过滤与分页](https://github.com/JiangInk/accountbook_server/wiki/DRF-Filter)
9. [有关程序调试]()

## 待处理清单
1. 列表的多条件筛选
2. 添加账目批量删除接口
3. 认证机制及对应接口调用方式（注销、注册、注册验证...）
4. 统计概要相关接口实现
5. 导入导出接口实现