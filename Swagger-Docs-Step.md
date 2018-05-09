## Swagger文档化

### 1. 安装`rest swagger`包
``` bash
pipenv install django-rest-swagger==2.2.0
```

### 2. 添加已安装应用
在`accountbook/settings.py`文件中添加如下：
``` py
INSTALLED_APPS = (
    ...
    'rest_framework_swagger',
)
```

### 3. 添加路由
``` py
from django.urls import path
from rest_framework_swagger.views import get_swagger_view

schema_view = get_swagger_view(title='Accountbook API')

urlpatterns = [
    path('docs/', schema_view)
]
``` 
访问`http://127.0.0.1:8000/docs/`查看`swagger`文档;

### 4. 登录登出
默认不设置，点击登录会调转到错误的登录URL上，故这里复用RDF中的登录登出，
设置`accountbook/settings.py`文件，添加如下：
``` py
LOGIN_URL = 'rest_framework:login'
LOGOUT_URL = 'rest_framework:logout'
```
即可正常登录登出，并获得发送请求的权限；