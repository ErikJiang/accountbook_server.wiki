1. 创建工程
``` bash
django-admin startproject accountbook accountbook_server/
```

2. `pipenv`构建虚拟环境
``` bash
pipenv install --three # 创建Python3虚拟环境
pipenv shell # 运行并进入虚拟环境
```

3. `autoenv`配置虚拟环境自启动
``` bash
echo "source /home/ink/.local/share/virtualenvs/accountbook_server/bin/activate" > accountbook_server/.env
```

4. 安装`Django`并启动服务
``` bash
pipenv install django # 安装django包
python manage.py runserver # 启动项目服务
```
