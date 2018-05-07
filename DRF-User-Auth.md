> 先前，我们使用`Django`自带的认证系统组件`jango.contrib.auth`中的模型`User`来完成用户的相关功能
> 1. 这样做的好处是省时省力，但坏处是，当有自定义需求时无法满足
> 2. 而且作为swagger文档，如何定义`User`相关接口，如`login`、`logout`、`register`等等，这也是需要我们了解的

> 在外网中发现了这篇文章，解答了如上疑惑：
> * [Django Rest Framework User Authentication Tutorial](https://wsvincent.com/django-rest-framework-user-authentication-tutorial/)

---

#### 涉及到的包 `django-rest-auth` & `django-allauth`
提供用户注册、登录、注销、密码更改、密码重置、账户管理、社交认证等接口功能

#### 代码改动
* [1. custom user app & rest-auth](https://github.com/JiangInk/accountbook_server/commit/f2be410591063305a05fe7bbb30aa5afc56cb3ee)
* [2. add rest-auth registration](https://github.com/JiangInk/accountbook_server/commit/bbef9c757f4a41ad60c2061664707ad5341ddcda)

