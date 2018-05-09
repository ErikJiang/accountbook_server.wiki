## 项目环境初始化

### 1. 创建工程
`django-admin`tool version>=2.0; 
``` bash
django-admin startproject accountbook accountbook_server/
```

### 2. `pipenv`构建虚拟环境
``` bash
pipenv install --three # 创建Python3虚拟环境
pipenv shell # 运行并进入虚拟环境
```

### 3. `autoenv`配置虚拟环境自启动
``` bash
echo "source /home/ink/.local/share/virtualenvs/accountbook_server/bin/activate" > accountbook_server/.env
```

### 4. 启用`mysql`数据库
``` bash
pipenv install mysqlclient # 安装mysql依赖包
```
修改`accountbook/settings.py`的`DATABASES.default`设置项：
``` py
{
  'ENGINE': 'django.db.backends.mysql',
  'NAME': 'accountbook',
  'USER': 'test',
  'PASSWORD': 'jiangink',
  'HOST': '127.0.0.1'
}
```
进入mysql命令行，创建`accountbook`数据库:
``` sql
-- 必须指定字符集，否则之后执行migrate生成的表会存在中文字符编码问题
CREATE DATABASE accountbook DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
```

### 5. 安装`Django`并启动服务
``` bash
pipenv install Django==2.0.5 # 安装django包
python manage.py runserver # 启动项目服务
```

---
> 注： 需要注意实际项目中，应该事先搭建好`pipenv shell`的Django2.0版本环境后，再使用`django-admin`脚手架工具生成初始代码，否则若本地环境`django-admin`的版本与虚拟环境中的版本不一致，会造成一定的冲突问题，这里没时间调整，备注下望知晓；