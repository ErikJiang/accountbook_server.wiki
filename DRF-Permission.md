## DRF权限设置

### 1. DRF权限配置 permission
* 配置视图：`apps/bills/views`
```
from rest_framework.permissions import IsAuthenticated
class BillsViewSet(viewsets.ModelViewSet):
    ...
    permission_classes = (IsAuthenticated,)
```
* 配置视图：`apps/categorys/views`
```
from rest_framework.permissions import IsAuthenticated
class CategorysViewSet(viewsets.ModelViewSet):
    ...
    permission_classes = (IsAuthenticated,)
```
* 配置项目路由：`accountbook/urls.py`
``` py
urlpatterns = [
    ...
    path('api-auth/', include('rest_framework.urls'))
]
```

### 2. 创建超级用户
设置权限后，需要通过超级用户登录后才能访问相关接口，所以这里需要创建超级用户；
``` bash
python manage.py createsuperuser
```


