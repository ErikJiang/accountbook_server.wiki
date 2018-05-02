### 1. 安装 REST 框架包
``` bash
$ pipenv install djangorestframework==3.7
```
### 2. 创建 `bills`及`categorys` 应用
``` bash
$ mkdir -p apps/bills
$ python manage.py startapp bills apps/bills
$ mkdir -p apps/categorys
$ python manage.py startapp categorys apps/categorys
```