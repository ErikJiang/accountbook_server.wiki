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