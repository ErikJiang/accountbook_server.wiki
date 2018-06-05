## 处理客户端请求跨域问题

需要用到中间件[`django-cors-headers`](https://github.com/ottoyiu/django-cors-headers/):

### 1. 安装
``` bash
pipenv install django-cors-headers
```

### 2. 添加应用
``` py
INSTALLED_APPS  =（
     ... 
    ' corsheaders '，
     ... 
）
```

### 3. 设置中间件
``` py
MIDDLEWARE = [  # Or MIDDLEWARE_CLASSES on Django < 1.10
    ...
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.common.CommonMiddleware',
    ...
]
```
中间件尽量设置在其他中间件之前，特别是要设置在一些可能会产生响应的中间件之前，
如`CommonMiddleware`、`WhiteNoiseMiddleware`,如果没有在这些中间件之前设置，那么很有可能一些响应无法添加上CORS头信息；