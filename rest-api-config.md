### 1. 安装 REST 框架包
``` bash
$ pipenv install djangorestframework==3.7
```

### 2. 创建应用
``` bash
$ mkdir -p apps/utils
$ mkdir -p apps/users
$ mkdir -p apps/bills
$ mkdir -p apps/categorys
$ mkdir -p apps/summaries
$ python manage.py startapp utils apps/utils # 工具相关
$ python manage.py startapp users apps/users # 用户相关
$ python manage.py startapp bills apps/bills # 账目相关
$ python manage.py startapp categorys apps/categorys # 分类相关
$ python manage.py startapp summaries apps/summaries # 统计相关
```

### 3. 创建账目`bills`及分类`categorys`数据模型
``` py

```